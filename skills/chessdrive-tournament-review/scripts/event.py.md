# event.py

The whole text of `event.py`, a script of the `chessdrive-tournament-review` Skill. Claude's plugin directory takes no script files, so it's held here as text. Don't run or copy it from here: `unpack.md`, in `chessdrive-vectors/references`, writes it out as the file it is.

```python
#!/usr/bin/env python3
"""A Tournament review: one player's games of an event, reviewed at once. Python 3.11 or later, nothing to install;
the `chessdrive` CLI makes the engine's and the chess models' calls, and the page's Study key.

    python3 event.py pick games.pgn --player "Silva, Ana" --out tournament
    chessdrive engine --games tournament/games.pgn --out tournament/engine.jsonl
    python3 event.py notes tournament
    python3 ask.py tournament/questions.jsonl --out tournament/answers.jsonl
    python3 event.py study tournament

`pick` keeps the player's games of the file, in round order, at most --max, and writes them to games.pgn, with what it
knows of each to event.json. It prints the games, the score and what it left out. A name not in the file stops it,
naming the ones that are.

`notes` reads the engine's answer for each game and writes questions.jsonl for ask.py: in each game, a note on every
move Game review's Step 3 heads an answer with, the player's worst three and the turning points, Queen's for a mistake
or blunder and Knight's for an inaccuracy, and one line from Knight on each other inaccuracy, mistake and blunder of the
player's. The other side's other marked moves get no note.

`study` builds the Study, a page with every game on the Board, in the chessdrive-study Skill's frame, checks it with
that Skill's check.py, and prints what the answer needs as one JSON object.

None of them calls ChessDrive but `study`, for the Study key, which is free; `--no-key` makes none.
"""

import argparse
import html
import importlib.util
import json
import re
import subprocess
import sys
from pathlib import Path

sys.dont_write_bytecode = True  # keeps the Plugin's folder as it was installed

SKILLS = Path(__file__).resolve().parent.parent.parent
sys.path.insert(0, str(SKILLS / "chessdrive-vectors" / "scripts"))
from pgn import TAG, names_in, read_pgn, split_games  # noqa: E402  (the vectors Skill's PGN reader)


def _review():
    """Game review's study.py, whose picking, notes and page parts this Skill shares."""
    path = SKILLS / "chessdrive-game-review" / "scripts" / "study.py"
    if not path.exists():
        sys.exit("event.py: the chessdrive-game-review Skill isn't beside this one. Add the whole Plugin from https://chessdrive.io/skills.")
    spec = importlib.util.spec_from_file_location("chessdrive_game_review_study", path)
    module = importlib.util.module_from_spec(spec)
    spec.loader.exec_module(module)
    return module


R = _review()
STUDY = SKILLS / "chessdrive-study"
REFERENCES = STUDY / "references"

MARKED = ("inaccuracy", "mistake", "blunder")
MARK = {"inaccuracy": "?!", "mistake": "?", "blunder": "??"}
ARTICLE = {"inaccuracy": "an inaccuracy", "mistake": "a mistake", "blunder": "a blunder"}
MAX_GAMES = 12
PHASES = ("opening", "middlegame", "endgame")
PHASE_WORDS = {"opening": "in the opening (moves 1 to 12)", "middlegame": "in the middlegame", "endgame": "in the endgame"}

SYSTEM = """You review a chess game for {player}, who had {colour}. The move they ask about was {article}.
{length}, say what the move allowed and why the engine's best move is better.
Use the engine's Line you are given, and name only moves from that Line or from the game.
Judge positions in words, such as "Black is losing", never in numbers."""

MESSAGE = ("{mover} played {move}, {article}. Instead of it, the engine's best Line was {line}. "
           "Before the move {before}; after it {after}. What went wrong?")

# ---- the games ----

def tags_of(text):
    return {name: re.sub(r"\\(.)", r"\1", value).strip() for name, value in TAG.findall(text)}


def round_key(tags):
    """A game's place in the event: its round, then its board, then when it was played."""
    numbers = [int(n) for n in re.findall(r"\d+", tags.get("Round", ""))] or [10**6]
    return numbers, tags.get("UTCDate") or tags.get("Date") or "", tags.get("UTCTime") or tags.get("Time") or ""


def score_of(result, colour):
    won = {"1-0": "white", "0-1": "black"}.get(result)
    if result == "1/2-1/2":
        return 0.5
    return None if won is None else 1.0 if won == colour else 0.0


def outcome(score):
    return {1.0: "won", 0.5: "drew", 0.0: "lost"}.get(score, "unfinished")


def points(total):
    return f"{total:g}".replace(".5", "½") if total != 0.5 else "½"


def rating(text):
    return int(text) if str(text or "").isdigit() and int(text) > 0 else None


def round_of(g):
    """The round's number, "2" for the tag "2.4" (round 2, board 4), or None when the file gives no round."""
    found = re.match(r"\s*(\d+)", g.get("round") or "")
    return found[1] if found else None


def turned(m):
    """Whether, by the bands, a different side stood better after the mistake or blunder, or a level game stopped being level."""
    mover = 1 if m["color"] == "white" else -1
    after = R.side(m["eval_after"], mover)
    return m["verdict"] in ("mistake", "blunder") and bool(after) and after != R.side(m["eval_before"], mover)


def pick(args):
    games = split_games(read_pgn(args.pgn))
    wanted = args.player.casefold()
    theirs, left = [], {"other_players": 0, "other_events": 0, "no_moves": 0, "older_than_max": 0}
    for game in games:
        tags = tags_of(game.text)
        if wanted not in (tags.get("White", "").casefold(), tags.get("Black", "").casefold()):
            left["other_players"] += 1
        elif args.event and args.event.casefold() not in tags.get("Event", "").casefold():
            left["other_events"] += 1
        elif game.plies == 0:
            left["no_moves"] += 1
        else:
            theirs.append((game, tags))
    if not theirs:
        names = ", ".join(names_in(games)) or "none"
        sys.exit(f'event.py: no game in {args.pgn} with moves has "{args.player}" as White or Black'
                 + (f' in an event named like "{args.event}"' if args.event else "") + f". The names there: {names}.")
    if len(theirs) > args.max:
        newest = sorted(theirs, key=lambda g: round_key(g[1])[1:])[-args.max:]
        left["older_than_max"] = len(theirs) - args.max
        theirs = newest
    theirs.sort(key=lambda g: round_key(g[1]))

    out = Path(args.out)
    out.mkdir(parents=True, exist_ok=True)
    (out / "games.pgn").write_bytes("".join(g.text + "\n\n" for g, _ in theirs).encode("utf-8", "surrogateescape"))
    listed = []
    for n, (game, tags) in enumerate(theirs, 1):
        colour = "white" if tags.get("White", "").casefold() == wanted else "black"
        other = "Black" if colour == "white" else "White"
        score = score_of(tags.get("Result", "*"), colour)
        listed.append({"game": n, "round": tags.get("Round") if tags.get("Round", "?") not in ("?", "-", "") else None,
                       "date": tags.get("UTCDate") or tags.get("Date"), "event": tags.get("Event"), "colour": colour,
                       "opponent": tags.get(other), "opponent_rating": rating(tags.get(other + "Elo")),
                       "rating": rating(tags.get(colour.title() + "Elo")), "result": tags.get("Result", "*"),
                       "score": score, "outcome": outcome(score)})
    player = next((tags.get("White") if tags.get("White", "").casefold() == wanted else tags.get("Black")) for _, tags in theirs)
    ratings = [g["rating"] for g in listed if g["rating"]]
    event = {"player": player, "rating": ratings[-1] if ratings else None, "games": listed}
    (out / "event.json").write_text(json.dumps(event, ensure_ascii=False, indent=1), encoding="utf-8")
    scored = [g["score"] for g in listed if g["score"] is not None]
    print(json.dumps({"player": player, "rating": event["rating"], "games": len(listed),
                      "score": f"{points(sum(scored))} of {len(scored)}",
                      "rounds": [{k: g[k] for k in ("game", "colour", "opponent", "opponent_rating", "result")} | {"round": round_of(g)} for g in listed],
                      "left_out": {k: v for k, v in left.items() if v}, "file": str(out / "games.pgn")}, ensure_ascii=False))


# ---- the engine's answers ----

def load_event(folder):
    path = folder / "event.json"
    if not path.exists():
        sys.exit(f"event.py: {path} isn't there. Run `event.py pick` first.")
    return json.loads(path.read_text(encoding="utf-8"))


def load_engine(folder, event):
    """Each game's moves by its number, and the games the engine refused, from `chessdrive engine --games`."""
    path = folder / "engine.jsonl"
    if not path.exists():
        sys.exit(f"event.py: {path} isn't there. Run `chessdrive engine --games {folder / 'games.pgn'} --out {path}` first.")
    moves, refused, cost = {}, [], 0.0
    for row in R.lines_of(path):
        cost += float(row.get("cost_usd") or 0)
        if row.get("status") == "ok" and row.get("moves"):
            moves[row["game"]] = row["moves"]
        else:
            refused.append({"game": row.get("game"), "error": (row.get("error") or {}).get("code") if isinstance(row.get("error"), dict) else row.get("error")})
    missing = [g["game"] for g in event["games"] if g["game"] not in moves and g["game"] not in [r["game"] for r in refused]]
    if missing:
        sys.exit(f"event.py: the engine hasn't answered for games {missing} yet. Run the same `chessdrive engine --games` command again: it bills no game twice.")
    return moves, refused, cost


def band(e):
    """An evaluation in words, from White's side, by the Skills' bands."""
    if e.get("mate") is not None:
        return "checkmate" if e["mate"] == 0 else ("White" if e["mate"] > 0 else "Black") + f" mates in {abs(e['mate'])}"
    cp = e.get("cp") or 0
    side = "White" if cp > 0 else "Black"
    return "about equal" if abs(cp) < 50 else side + (" a little better" if abs(cp) < 150 else " clearly better" if abs(cp) < 300 else " winning")


def said(e, before):
    """The same words, as the message to the chess models puts them: "Black was a little better", "White is winning"."""
    words = band(e)
    if words == "checkmate" or " mates in " in words:
        return "it is checkmate" if words == "checkmate" else words
    if words == "about equal":
        return f"the game {'was' if before else 'is'} about equal"
    side, rest = words.split(" ", 1)
    return f"{side} {'was' if before else 'is'} {rest}"


def numbered(m, sans):
    """A Line's moves numbered on from the move m, as "14...Nf6 15.Qe2 O-O"."""
    n, black, out = m["move_number"], m["color"] == "black", []
    for k, s in enumerate(sans):
        out.append((f"{n}..." if k == 0 else "") + s if black else f"{n}.{s}")
        n += black
        black = not black
    return " ".join(out)


def phase(m):
    board = m["fen"].split()[0]
    if sum(p in "QRBNqrbn" for p in board) <= 4:
        return "endgame"
    return "opening" if m["move_number"] <= 12 else "middlegame"


def stood(moves, colour, sign):
    """Whether, after some move, the player's side (sign 1) or the other (sign -1) stood winning by the bands."""
    me = 1 if colour == "white" else -1
    for m in moves:
        e = m["eval_after"]
        if e.get("mate"):
            if (1 if e["mate"] > 0 else -1) == me * sign:
                return True
        elif (e.get("cp") or 0) * me * sign >= 300:
            return True
    return False


# ---- notes ----

def who(event, rating_arg):
    r = rating_arg or event.get("rating")
    return f"a player rated about {r}" if r else "a club player"


def notes(args):
    folder = Path(args.folder)
    event = load_event(folder)
    moves, refused, _ = load_engine(folder, event)
    player = who(event, args.rating)
    questions, queen, knight = [], 0, 0
    for g in event["games"]:
        if g["game"] not in moves:
            continue
        ms, pgn = moves[g["game"]], game_pgn(folder, g["game"])
        listed = set(R.turning_points(ms, g["colour"]))
        for i, m in enumerate(ms):
            if m["verdict"] not in MARKED:
                continue
            heads, own = i in listed, m["color"] == g["colour"]
            if not (heads or own):
                continue
            model = "queen" if heads and m["verdict"] != "inaccuracy" else "knight"
            length = "In at most three sentences, in plain words" if model == "queen" else "In one plain sentence of at most 20 words"
            system = SYSTEM.format(player=player, colour=g["colour"].title(), article=ARTICLE[m["verdict"]], length=length)
            message = MESSAGE.format(mover=m["color"].title(), move=R.label(m), article=ARTICLE[m["verdict"]],
                                     line=numbered(m, [R.san(x) for x in m["best_line"][:6]]),
                                     before=said(m["eval_before"], True), after=said(m["eval_after"], False))
            questions.append({"id": f"G{g['game']} {R.label(m)}", "model": model, "system": system, "message": message, "pgn": pgn, "ply": m["ply"]})
            queen += model == "queen"
            knight += model == "knight"
    path = folder / "questions.jsonl"
    path.write_text("".join(json.dumps(q, ensure_ascii=False) + "\n" for q in questions), encoding="utf-8")
    print(json.dumps({"games": len(moves), "refused": refused, "queen": queen, "knight": knight, "questions": str(path)}))


def game_pgn(folder, number, _read={}):
    """Game `number` of games.pgn, as the engine read it."""
    if folder not in _read:
        _read[folder] = split_games(read_pgn(folder / "games.pgn"))
    return _read[folder][number - 1].text


# ---- the Study ----

GAMES = """<section class="cd-card"><h2>Games</h2><ul class="cd-list" id="games"></ul></section>"""

LISTS = """<section class="cd-card"><h2>This game’s turning points</h2><ul class="cd-list" id="turning"></ul></section>
    <section class="cd-card"><h2>White’s chance to win</h2>
      <svg class="cd-graph" id="graph" viewBox="0 0 300 80" preserveAspectRatio="none" role="img" aria-label="White’s chance to win, move by move"></svg>
    </section>"""

MORE = """<section class="cd-more">
    <section class="cd-card"><h2>Across the event</h2><ul class="cd-facts" id="facts"></ul></section>
  </section>
"""

STYLE = """
.cd-facts { margin: 0; padding-left: 18px; color: var(--ink-2); font-size: 14px; }
.cd-result { min-width: 3.2em; justify-content: center; }
"""

PAGE_CODE = """
const board = document.getElementById('board');
const back = document.getElementById('back');
const el = (id) => document.getElementById(id);
const GLYPH = { inaccuracy: '?!', mistake: '?', blunder: '??' };
const WORD = { inaccuracy: 'Inaccuracy', mistake: 'Mistake', blunder: 'Blunder' };
const RESULT = { won: 'Won', drew: 'Drew', lost: 'Lost', unfinished: 'Unfinished' };
const NO_NOTE = 'No explanation: the chess model didn’t answer.';
const NOT_ASKED = 'Not explained here: this review explains ' + DATA.player + '’s own moves and each game’s turning points.';
// A move's note, word for word as the chess model wrote it, or the label where none did or none was asked.
const noteOf = (m) => m.note ?? (m.asked ? NO_NOTE : NOT_ASKED);
const numbered = (m, sans) => {
  let n = parseInt(m.move, 10), black = m.color === 'black';
  return sans.map((s, k) => {
    const text = (black ? (k === 0 ? n + '...' : '') : n + '.') + s;
    if (black) n++;
    black = !black;
    return text;
  }).join(' ');
};
const words = (e) => {
  if (e.mate != null) return e.mate === 0 ? 'checkmate' : (e.mate > 0 ? 'White' : 'Black') + ' mates in ' + Math.abs(e.mate);
  const side = e.cp > 0 ? 'White' : 'Black', a = Math.abs(e.cp);
  return a < 50 ? 'about equal' : side + (a < 150 ? ' a little better' : a < 300 ? ' clearly better' : ' winning');
};
let G = DATA.games[0], M = G.moves;
const evalAt = (ply) => (ply === 0 ? M[0].eval_before : M[ply - 1].eval_after);
const bar = (e) => (e.mate === 0 ? null : e);
const chance = (ply) => {
  const e = evalAt(ply);
  if (e.mate == null) return 1 / (1 + Math.exp(-0.00368208 * e.cp));
  return (e.mate === 0 ? M[ply - 1].color === 'white' : e.mate > 0) ? 1 : 0;
};
const annotationsOf = (g) => {
  const out = {};
  g.moves.forEach((m, i) => { if (GLYPH[m.verdict]) out[i + 1] = { glyph: GLYPH[m.verdict], comment: WORD[m.verdict] + '. ' + noteOf(m) }; });
  return out;
};
const shown = { pgn: G.pgn, annotations: annotationsOf(G) };

const graph = el('graph'), W = 300, H = 80;
const x = (ply) => 6 + (ply / M.length) * (W - 12), y = (ply) => 6 + (1 - chance(ply)) * (H - 12);
const draw = (name, cls, attrs) => {
  const node = document.createElementNS(graph.namespaceURI, name);
  node.setAttribute('class', cls);
  for (const k in attrs) node.setAttribute(k, attrs[k]);
  graph.append(node);
  return node;
};
const dot = (cls, ply) => draw('line', cls, { x1: x(ply), y1: y(ply), x2: x(ply) + 0.01, y2: y(ply) });
let here = null;
const drawGraph = () => {
  graph.replaceChildren();
  draw('line', 'cd-level', { x1: 0, x2: W, y1: H / 2, y2: H / 2 });
  draw('polyline', 'cd-curve', { points: [...M.keys(), M.length].map((ply) => x(ply) + ',' + y(ply)).join(' ') });
  for (const i of G.turning) dot('cd-dot cd-' + M[i].verdict, i + 1);
  here = dot('cd-on', 0);
};

const tagOf = (m, tag = document.createElement('span')) => {
  tag.className = 'cd-tag' + (GLYPH[m.verdict] ? ' cd-' + m.verdict : '');
  tag.textContent = WORD[m.verdict] || 'Costliest move';
  return tag;
};
const span = (className, textContent) => Object.assign(document.createElement('span'), { className, textContent });

const gameButtons = DATA.games.map((g, k) => {
  const item = document.createElement('li'), button = document.createElement('button');
  button.append(span('cd-tag cd-result', RESULT[g.outcome]), span('cd-num', g.label), span('', g.title));
  button.onclick = () => { if (trying()) back.click(); load(k); };
  item.append(button);
  el('games').append(item);
  return button;
});

let turning = [];
const listTurning = () => {
  el('turning').replaceChildren();
  turning = G.turning.map((i) => {
    const item = document.createElement('li'), button = document.createElement('button');
    button.append(tagOf(M[i]), span('cd-num', M[i].move + (GLYPH[M[i].verdict] || '')), span('', words(M[i].eval_before) + ' → ' + words(M[i].eval_after)));
    button.onclick = () => { if (trying()) back.click(); show(i + 1); };
    item.append(button);
    el('turning').append(item);
    return [i + 1, button];
  });
  el('turning').closest('section').hidden = !turning.length;
};

let on = 0, best = false;
function show(ply, showBest = false) {
  const m = M[ply - 1];
  const marked = !!(m && GLYPH[m.verdict]);
  on = ply;
  best = showBest && marked;
  if (best) {
    const good = squares(m.fen, m.best_line[0]), played = squares(m.fen, m.san);
    board.set({ ply: ply - 1, eval: bar(m.eval_before),
      marks: [good && { arrow: good, color: 'green' }, played && { arrow: played, color: 'red' }].filter(Boolean) });
  } else {
    board.set({ ply, eval: bar(evalAt(ply)), marks: [] });
  }
  el('now-move').textContent = m ? m.move + (GLYPH[m.verdict] || '') : G.title + ': the start of the game';
  el('now-move').className = m ? 'cd-num' : '';
  el('now-verdict').hidden = el('now-note').hidden = el('now-best').hidden = !marked;
  el('now-line').hidden = !best;
  if (marked) {
    tagOf(m, el('now-verdict'));
    el('now-note').textContent = noteOf(m);
    el('now-line').textContent = 'The engine’s Line: ' + numbered(m, m.best_line.slice(0, 6)) + '. Green is its move, red the move played.';
    el('now-best').textContent = best ? 'Back to the move played' : 'Show the best move';
  }
  const before = m ? words(m.eval_before) : '', after = words(evalAt(ply));
  el('now-eval').textContent = m ? 'Before: ' + before + '. After: ' + after + '.' : after[0].toUpperCase() + after.slice(1) + '.';
  for (const at of ['x1', 'x2']) here.setAttribute(at, x(ply) + (at === 'x2' ? 0.01 : 0));
  for (const at of ['y1', 'y2']) here.setAttribute(at, y(ply));
  for (const [at, button] of turning) button.setAttribute('aria-current', String(at === ply));
}

// Puts game k on the Board, at `ply` half-moves played.
function load(k, ply = 0) {
  G = DATA.games[k];
  M = G.moves;
  Object.assign(shown, { pgn: G.pgn, annotations: annotationsOf(G) });
  board.set({ pgn: G.pgn, ply: 0, orientation: G.orientation, moves: true, mode: 'play-both', players: G.players,
    annotations: shown.annotations, eval: bar(M[0].eval_before), marks: [] });
  drawGraph();
  listTurning();
  gameButtons.forEach((button, j) => button.setAttribute('aria-current', String(j === k)));
  show(ply);
}

for (const line of DATA.facts) el('facts').append(Object.assign(document.createElement('li'), { textContent: line }));

load(0);
live(board);
const trying = tryMoves(board, back, shown, (ply) => show(ply));
board.on('ply', ({ ply }) => { if (!trying()) show(ply); });
el('now-best').onclick = () => { if (trying()) back.click(); show(on, !best); };
graph.addEventListener('click', (e) => {
  const box = graph.getBoundingClientRect();
  const ply = Math.round((((e.clientX - box.left) / box.width) * W - 6) / (W - 12) * M.length);
  if (trying()) back.click();
  show(Math.max(0, Math.min(M.length, ply)));
});
document.addEventListener('keydown', (e) => {
  if (e.target === board || e.target.closest?.('input, textarea') || trying()) return;
  if (e.key === 'ArrowLeft' && on > 0) show(on - 1);
  else if (e.key === 'ArrowRight' && (best || on < M.length)) show(best ? on : on + 1);
  else return;
  e.preventDefault();
});
"""


def page(data, title, api=None, key=None):
    """The Study: frame.md's page, style and keeping script as they stand, board.md's tryMoves and squares, and
    live.md's card, as Game review's page is built, with a list of the games above the card On the board."""
    frame = R.code_blocks(REFERENCES / "frame.md")
    live = R.code_blocks(REFERENCES / "live.md")
    card = [body for lang, body in live if lang == "html"][1]
    live_style = next(body for lang, body in live if lang == "css")
    live_code = next(body for lang, body in live if lang == "js")
    skeleton = next(body for lang, body in frame if lang == "html")
    style = next(body for lang, body in frame if lang == "css")
    keeping = next(body for lang, body in frame if lang == "js")
    board_code = [body for lang, body in R.code_blocks(REFERENCES / "board.md") if lang == "js"]
    try_moves = next(body for body in board_code if "function tryMoves" in body)
    squares = next(body for body in board_code if "const squares" in body)

    data_js = json.dumps(data, ensure_ascii=False)
    for unsafe in "<\x85\u2028\u2029":
        data_js = data_js.replace(unsafe, f"\\u{ord(unsafe):04x}")
    script = "\n".join([keeping, live_code, try_moves, squares, f"const DATA = {data_js};", PAGE_CODE])

    put = R.put
    out = skeleton
    out = put(out, "<title>Your game against Ana</title>", f"<title>{html.escape(title)}</title>")
    out = put(out, "<h1>Your game against Ana</h1>", f"<h1>{html.escape(title)}</h1>")
    out = put(out, "<p>Step through with ← → or the moves, and play your own to try an idea.</p>",
              "<p>Pick a game, then step through with ← → or the moves, and play your own to try an idea.</p>")
    out = put(out, '<section class="cd-card"><h2>Turning points</h2>…</section>',
              GAMES + "\n    " + R.ON_THE_BOARD + "\n    " + card.strip() + "\n    " + LISTS)
    if api:
        metas = f'<meta name="chessdrive-api" content="{html.escape(api)}">' + (f'\n<meta name="chessdrive-key" content="{html.escape(key)}">' if key else "")
        out = put(out, '<meta name="chessdrive-api" content="https://api.chessdrive.io">', metas)
    out = put(out, '  <section class="cd-more">…</section>\n', "  " + MORE)
    out = put(out, "utm_campaign=KIND", "utm_campaign=review")
    out = put(out, "<style>/* The style, below */</style>", "<style>\n" + style + live_style + R.STYLE + STYLE + "</style>")
    out = put(out, "  /* The keeping script, below, first; then the kind's page code. */",
              "\n".join("  " + line if line else line for line in script.strip().split("\n")))
    return out


def title_of(event):
    names = {g["event"] for g in event["games"] if g.get("event")}
    name = names.pop() if len(names) == 1 else None
    return f"{event['player']} at {name}" if name and len(name) <= 60 else f"{event['player']}’s tournament"


def facts(event, moves, found_all, let_go, came_back):
    played = [g for g in event["games"] if g["game"] in moves]
    scored = [g["score"] for g in played if g["score"] is not None]
    out = [f"{event['player']} scored {points(sum(scored))} of {len(scored)}: "
           + ", ".join(f"{sum(g['outcome'] == o for g in played)} {w}" for o, w in (("won", "won"), ("drew", "drawn"), ("lost", "lost"))) + "."]
    counts = {v: sum(f["verdict"] == v for f in found_all) for v in MARKED}
    many = lambda n, one, more: f"{n} {one if n == 1 else more}"
    out.append(f"The engine marked {many(counts['blunder'], 'blunder', 'blunders')}, {many(counts['mistake'], 'mistake', 'mistakes')} and "
               f"{many(counts['inaccuracy'], 'inaccuracy', 'inaccuracies')} of {event['player']}’s.")
    bad = [f for f in found_all if f["verdict"] != "inaccuracy"]
    if bad:
        out.append("Their mistakes and blunders came " + ", ".join(f"{n} {PHASE_WORDS[p]}" for p in PHASES if (n := sum(f["phase"] == p for f in bad))) + ".")
    if let_go:
        out.append(f"They stood winning, by the engine, in {len(let_go)} game{'s' if len(let_go) > 1 else ''} they didn’t win.")
    if came_back:
        out.append(f"They stood losing in {len(came_back)} game{'s' if len(came_back) > 1 else ''} they didn’t lose.")
    return out


def study(args):
    folder = Path(args.folder)
    event = load_event(folder)
    moves, refused, engine_cost = load_engine(folder, event)
    answers = {a.get("id"): a for a in R.lines_of(folder / "answers.jsonl")}
    asked = {q.get("id"): q.get("model") for q in R.lines_of(folder / "questions.jsonl")}

    games, summary, found_all, let_go, came_back, costliest = [], [], [], [], [], None
    evaluation = lambda e: {"cp": e.get("cp"), "mate": e.get("mate")}
    for g in event["games"]:
        if g["game"] not in moves:
            continue
        ms = moves[g["game"]]
        listed = R.turning_points(ms, g["colour"])
        pgn = game_pgn(folder, g["game"])
        tags = tags_of(pgn)
        label = f"R{round_of(g)}" if round_of(g) else f"G{g['game']}"
        title = f"{g['colour'].title()} against {g['opponent'] or 'an unnamed opponent'}" + (f" ({g['opponent_rating']})" if g["opponent_rating"] else "")
        note = lambda m: (answers.get(f"G{g['game']} {R.label(m)}") or {}).get("text") or None
        data_moves = [{"ply": m["ply"], "move": R.label(m), "san": R.san(m["move"]), "color": m["color"], "verdict": m["verdict"],
                       "fen": m["fen"], "eval_before": evaluation(m["eval_before"]), "eval_after": evaluation(m["eval_after"]),
                       "best_line": [R.san(x) for x in m["best_line"]], "note": note(m) if m["verdict"] in MARKED else None,
                       "asked": f"G{g['game']} {R.label(m)}" in asked} for m in ms]
        games.append({"label": label, "title": title, "outcome": g["outcome"], "pgn": pgn, "orientation": g["colour"],
                      "players": R.players(tags), "turning": listed, "moves": data_moves})
        own = [m for m in ms if m["color"] == g["colour"] and m["verdict"] in MARKED]
        found_all += [{"verdict": m["verdict"], "phase": phase(m)} for m in own]
        if stood(ms, g["colour"], 1) and g["outcome"] in ("drew", "lost"):
            let_go.append(g["game"])
        if stood(ms, g["colour"], -1) and g["outcome"] in ("won", "drew"):
            came_back.append(g["game"])
        theirs = [i for i in listed if ms[i]["color"] == g["colour"]]
        worst = max(theirs, key=lambda i: ms[i]["win_chance_lost"], default=None)
        if worst is not None and (costliest is None or ms[worst]["win_chance_lost"] > costliest[0]):
            costliest = (ms[worst]["win_chance_lost"], {"game": g["game"], "round": round_of(g), "move": R.label(ms[worst]) + MARK.get(ms[worst]["verdict"], ""),
                                                        "verdict": ms[worst]["verdict"], "note": note(ms[worst]) if ms[worst]["verdict"] in MARKED else None})
        summary.append({"game": g["game"], "round": round_of(g), "colour": g["colour"], "opponent": g["opponent"],
                        "opponent_rating": g["opponent_rating"], "result": g["result"], "outcome": g["outcome"],
                        "marked": {v: sum(m["verdict"] == v for m in own) for v in MARKED},
                        "listed": [{"move": R.label(ms[i]) + MARK.get(ms[i]["verdict"], ""), "verdict": ms[i]["verdict"],
                                    "by": "player" if ms[i]["color"] == g["colour"] else "opponent",
                                    "turning_point": turned(ms[i]), "costliest": i == worst,
                                    "before": band(ms[i]["eval_before"]), "after": band(ms[i]["eval_after"]),
                                    "best": numbered(ms[i], [R.san(x) for x in ms[i]["best_line"][:6]]),
                                    "note": note(ms[i]) if ms[i]["verdict"] in MARKED else None} for i in listed],
                        "missing": [R.label(m) for m in ms if f"G{g['game']} {R.label(m)}" in asked and not note(m)]})
    if not games:
        sys.exit("event.py: the engine refused every game, so there's nothing to build. Its errors: " + json.dumps(refused))
    data = {"player": event["player"], "games": games, "facts": facts(event, moves, found_all, let_go, came_back)}

    title = args.title or title_of(event)
    page_path, check = None, None
    if (REFERENCES / "frame.md").exists() and (REFERENCES / "board.md").exists() and (REFERENCES / "live.md").exists():
        page_path = Path(args.out) if args.out else folder.resolve().parent / R.file_name(title)
        api, key = (None, None) if args.no_key else R.study_key(args.cli, page_path, title)
        page_path.write_text(page(data, title, api, key), encoding="utf-8")
        done = subprocess.run([sys.executable, "-B", str(STUDY / "scripts" / "check.py"), str(page_path)], capture_output=True, text=True, encoding="utf-8")
        check = "ok" if done.returncode == 0 else done.stdout.strip() or done.stderr.strip()

    cost = engine_cost + sum(float(a.get("cost_usd") or 0) for a in answers.values())
    print(json.dumps({
        "study": str(page_path.resolve()) if page_path else None, "check": check, "title": title, "player": event["player"],
        "facts": data["facts"], "games": summary, "refused": refused,
        "costliest": costliest[1] if costliest else None,
        "missing": sum(len(s["missing"]) for s in summary),
        "knight_for_queen": any(a.get("model") == "knight" and asked.get(i) == "queen" for i, a in answers.items()),
        "cost_usd": round(cost, 4),
    }, ensure_ascii=False))


def main():
    parser = argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)
    steps = parser.add_subparsers(dest="step", required=True)
    p = steps.add_parser("pick", help="keep the player's games, in round order")
    p.add_argument("pgn", help="a PGN file holding the event's games")
    p.add_argument("--player", required=True, help="the player's name as the PGN's White and Black tags write it")
    p.add_argument("--event", help="keep only games whose Event tag holds this, for a file with several events")
    p.add_argument("--max", type=int, default=MAX_GAMES, help=f"at most this many games, the newest (default {MAX_GAMES})")
    p.add_argument("--out", required=True, help="the folder for the review's files")
    s = steps.add_parser("notes", help="write the questions for each game's notes")
    s.add_argument("folder")
    s.add_argument("--rating", type=int, help="the player's rating, if the PGN doesn't give it or the person said another")
    s = steps.add_parser("study", help="build the Study and print what the answer needs")
    s.add_argument("folder")
    s.add_argument("--title", help="the page's title (default: the player and the event)")
    s.add_argument("--out", help="where the Study goes (default: named after the title, in the folder that holds `folder`)")
    s.add_argument("--no-key", action="store_true", help="make no Study key")
    s.add_argument("--cli", default="chessdrive", help="the CLI to call")
    args = parser.parse_args()
    {"pick": pick, "notes": notes, "study": study}[args.step](args)


if __name__ == "__main__":
    main()
```
