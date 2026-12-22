# diagnose.py

The whole text of `diagnose.py`, a script of the `chessdrive-diagnosis` Skill. Claude's plugin directory takes no script files, so it's held here as text. Don't run or copy it from here: `unpack.md`, in `chessdrive-vectors/references`, writes it out as the file it is.

```python
#!/usr/bin/env python3
"""A coach's brief on one student, from the engine's answers on their games: how the games were decided, the moments
to go through in the lesson, and a homework PGN for a Lichess study. Python 3.11 or later, the standard library only,
with the `chessdrive` CLI signed in for the notes.

    python3 diagnose.py diagnosis --player xacaso64 --rating 1600

Reads, from the folder: answers.jsonl, which `chessdrive engine --games` wrote, and fetched.pgn, the games as they were
downloaded, for each move's clock where the file has it (`fetch_games.py --clocks`; chess.com's games always have it).
It counts, by code, every mistake and blunder the student made and how each game they didn't win was decided: by a
blunder or a mistake, in the opening, middlegame or endgame, short of time, played fast, from a winning position, or
on time. It picks the MOMENTS costliest of those moves, one a game, the games they didn't win first, and asks Queen,
through ask.py, what each allowed and what the student needed to notice, at once. A note that judges in numbers loses
that sentence. Then it writes brief.json, everything it found; brief.md, the coach's brief; and homework.pgn, one
chapter a moment, with the engine's better Line as the answer. Run again, it bills no note twice. `--no-notes` makes
no call. It prints one JSON object: the totals, the focus candidates and the files.
"""

import argparse
import hashlib
import json
import re
import subprocess
import sys
import urllib.parse
from pathlib import Path

sys.dont_write_bytecode = True  # keeps the Plugin's folder as it was installed

HERE = Path(__file__).resolve().parent
ASK = HERE.parent.parent / "chessdrive-vectors" / "scripts" / "ask.py"
BOARD = "https://chessdrive.io/board#"
MARK = {"blunder": "??", "mistake": "?", "inaccuracy": "?!"}
ARTICLE = {"blunder": "a blunder", "mistake": "a mistake", "inaccuracy": "an inaccuracy"}
TAG = re.compile(r'^\[(\w+) "((?:[^"\\]|\\.)*)"\]', re.M)
CLOCK = re.compile(r"\[%clk (\d+):(\d+):(\d+(?:\.\d+)?)\]")
NUMBER = re.compile(r"[+−-]\s?\d|\d\s?(?:%|centipawn|pawns? up)|\bcp\b", re.I)
SENTENCE = re.compile(r"(?<=[.!?])\s+")
OPENING_PLIES = 20  # the first ten moves
ENDGAME_PIECES = 6  # queens, rooks, bishops and knights left on the board, both sides together

# What a moment can be, as code tells it, in the order a brief names them. Each is a rate per game for the monitor.
LABELS = {
    "blunder": "a blunder",
    "opening": "in the first ten moves",
    "middlegame": "in the middlegame",
    "endgame": "in the endgame",
    "short_of_time": "short of time",
    "fast": "played fast, with time on the clock",
    "from_winning": "from a winning position",
}


class Stopped(Exception):
    """A run that can't go on, with the reason to tell the person."""

SYSTEM = (
    "You help a chess coach prepare a lesson for a student rated about {rating}, who had {colour}. The move the coach "
    "will go through with them was {verdict}.\n"
    "In at most three sentences, in plain words, say what the move allowed and what the student needed to notice to "
    "find the engine's better move.\n"
    "Use the engine's Lines you are given, and name only moves from those Lines or from the game.\n"
    'Judge positions in words, such as "Black is losing", never in numbers.'
)


def words(e):
    """An evaluation from White's side, in words, by the bands every Skill uses."""
    if e.get("mate") is not None:
        return "the game is over" if e["mate"] == 0 else ("White" if e["mate"] > 0 else "Black") + " is mating"
    cp = e.get("cp") or 0
    side = "White" if cp > 0 else "Black"
    return "about equal" if abs(cp) < 50 else side + " is " + ("a little better" if abs(cp) < 150 else "clearly better" if abs(cp) < 300 else "winning")


def winning(e, colour):
    """Whether the side `colour` is winning, 300 or more from its side, or mating."""
    sign = 1 if colour == "White" else -1
    if e.get("mate") is not None:
        return e["mate"] * sign > 0
    return (e.get("cp") or 0) * sign >= 300


def numbered(ply, sans, count):
    """Moves of a Line from the position `ply` half-moves in, as an answer writes them: 18...Rxd3 19.Qe2 Rxe2."""
    out = []
    for i, san in enumerate(sans[:count]):
        at = ply + i
        out.append(f"{at // 2 + 1}.{san}" if at % 2 == 0 else (f"{at // 2 + 1}...{san}" if i == 0 else san))
    return " ".join(out)


def key_of(tags):
    return tuple(tags.get(k, "") for k in ("White", "Black", "UTCDate", "UTCTime", "Date", "Time", "Site", "Link"))


def clocks_of(path):
    """Each downloaded game's clock after every move, in seconds, by its tags. Empty where the file has no clocks."""
    found = {}
    if not path.exists():
        return found
    text = path.read_bytes().decode("utf-8", "surrogateescape")
    for chunk in re.split(r"(?m)^(?=\[Event )", text):
        tags = dict(TAG.findall(chunk))
        times = [int(h) * 3600 + int(m) * 60 + float(s) for h, m, s in CLOCK.findall(chunk)]
        if tags and times:
            found[key_of(tags)] = times
    return found


def time_control(tags):
    """(base, increment) in seconds, or None for a daily game or no TimeControl."""
    tc = tags.get("TimeControl", "")
    m = re.fullmatch(r"(\d+)(?:\+(\d+))?", tc)
    return (int(m.group(1)), int(m.group(2) or 0)) if m else None


def phase(m):
    if m["ply"] < OPENING_PLIES:
        return "opening"
    pieces = sum(p in "QRBNqrbn" for p in m["fen"].split()[0])
    return "endgame" if pieces <= ENDGAME_PIECES else "middlegame"


def result_for(tags, colour):
    r = tags.get("Result", "*")
    if r == "1/2-1/2":
        return "draw"
    if r in ("1-0", "0-1"):
        return "win" if (r == "1-0") == (colour == "White") else "loss"
    return "unfinished"


def read_games(folder, player):
    """The student's analysed games, oldest first, each with its colour, result and clock."""
    wanted = player.casefold()
    rows = [json.loads(line) for line in (folder / "answers.jsonl").open(encoding="utf-8")]
    clocks = clocks_of(folder / "fetched.pgn")
    games, refused = [], [r.get("game") for r in rows if r.get("status") != "ok"]
    for r in rows:
        if r.get("status") != "ok":
            continue
        tags = r["tags"]
        colour = next((c for c in ("White", "Black") if tags.get(c, "").casefold() == wanted), None)
        if not colour:
            continue
        games.append({"tags": tags, "colour": colour, "pgn": r["pgn"], "moves": r["moves"], "clock": clocks.get(key_of(tags), []),
                      "result": result_for(tags, colour), "tc": time_control(tags)})
    played = lambda g: (g["tags"].get("UTCDate") or g["tags"].get("Date") or "", g["tags"].get("UTCTime") or g["tags"].get("Time") or "")
    return sorted(games, key=played), refused


def site_link(tags, ply, colour):
    """The game on its site, from the student's side at the position the move was played from, where the site takes a
    move in its link: Lichess does, chess.com doesn't."""
    site = tags.get("Site", "")
    game = tags.get("GameId") or (site.rstrip("/").rsplit("/", 1)[-1] if site.startswith("https://lichess.org/") else "")
    if game:
        return f"https://lichess.org/{game}{'/black' if colour == 'Black' else ''}#{ply}"
    return tags.get("Link") or (site if site.startswith("https://") else "")


def mistakes_of(g, n):
    """The student's mistakes and blunders in one game, each with what code can tell about it."""
    out, colour, tc, clock = [], g["colour"], g["tc"], g["clock"]
    tags, moves = g["tags"], g["moves"]
    for at, m in enumerate(moves):
        if m["color"] != colour.lower() or m["verdict"] not in ("mistake", "blunder"):
            continue
        after = moves[at + 1] if at + 1 < len(moves) else {}
        left = spent = None
        if tc and len(clock) > m["ply"]:
            base, inc = tc
            before = clock[m["ply"] - 2] if m["ply"] >= 2 else base
            left, spent = before, max(0.0, before - clock[m["ply"]] + inc)
        labels = [phase(m)]
        if m["verdict"] == "blunder":
            labels.append("blunder")
        if left is not None and tc:
            base = tc[0]
            if left < max(30, base * 0.1):
                labels.append("short_of_time")
            elif spent <= max(3, base / 120):
                labels.append("fast")
        if winning(m["eval_before"], colour) and not winning(m["eval_after"], colour):
            labels.append("from_winning")
        out.append({
            "game": n, "ply": m["ply"], "verdict": m["verdict"], "colour": colour, "labels": labels,
            "move": f"{m['move_number']}{'.' if colour == 'White' else '...'}{m['move']['san']}{MARK[m['verdict']]}",
            "opponent": tags.get("Black" if colour == "White" else "White", ""), "date": (tags.get("UTCDate") or tags.get("Date") or "").replace(".", "-"),
            "result": g["result"], "lost": m["win_chance_lost"], "before": words(m["eval_before"]), "after": words(m["eval_after"]),
            "best": [x["san"] for x in m.get("best_line") or []], "allowed": [x["san"] for x in after.get("best_line") or []],
            "clock_left": None if left is None else round(left), "seconds_spent": None if spent is None else round(spent),
            "fen": m["fen"], "pgn": g["pgn"], "site": site_link(tags, m["ply"], colour),
            "board": BOARD + "pgn=" + urllib.parse.quote_plus(g["pgn"]) + f"&ply={m['ply']}",
        })
    return out


def game_and_move_id(pgn, ply):
    return hashlib.sha1(pgn.encode("utf-8", "surrogateescape")).hexdigest()[:12] + f"-{ply}"


def diagnose(folder, player, moments=3):
    games, refused = read_games(folder, player)
    found = [x for n, g in enumerate(games) for x in mistakes_of(g, n)]
    by_game = {}
    for x in found:
        by_game.setdefault(x["game"], []).append(x)
    decided = []  # how each game they didn't win turned: its costliest mistake, or none
    for n, g in enumerate(games):
        if g["result"] == "win":
            continue
        worst = max(by_game.get(n, []), key=lambda x: x["lost"], default=None)
        on_time = g["result"] == "loss" and "time" in g["tags"].get("Termination", "").casefold()
        decided.append({"game": n, "result": g["result"], "opponent": worst["opponent"] if worst else "", "on_time": on_time,
                        "move": worst["move"] if worst else None, "labels": worst["labels"] if worst else []})
    played = len(games)
    score = {k: sum(g["result"] == k for g in games) for k in ("win", "draw", "loss")}
    elo = [g["tags"].get(f"{g['colour']}Elo") for g in games]
    elo = [int(e) for e in elo if e and e.isdigit()]
    rates = {"mistakes": len(found), "blunders": sum(x["verdict"] == "blunder" for x in found)}
    for label in LABELS:
        if label != "blunder":
            rates[label] = sum(label in x["labels"] for x in found)
    rates["on_time"] = sum(d["on_time"] for d in decided)
    per_game = {k: round(v / played, 2) if played else 0 for k, v in rates.items()}
    turned = [d for d in decided if d["move"]]
    # Blunders decide nearly every game below 1800, so they head the brief on their own line, and the focus is what
    # else those moments share.
    candidates = sorted(((label, sum(label in d["labels"] for d in turned)) for label in LABELS if label not in ("blunder", "middlegame")), key=lambda c: -c[1])
    focus = [{"label": label, "words": LABELS[label], "games": count, "of": len(decided)} for label, count in candidates if count >= 2]
    if rates["on_time"] >= 2:
        focus.append({"label": "on_time", "words": "lost on time", "games": rates["on_time"], "of": len(decided)})
        focus.sort(key=lambda f: -f["games"])
    picked, seen = [], set()
    for x in sorted(found, key=lambda x: (x["result"] == "win", -x["lost"])):
        if x["game"] not in seen and len(picked) < moments:
            x["id"] = game_and_move_id(x["pgn"], x["ply"])
            picked.append(x)
            seen.add(x["game"])
    clocks = sum(bool(g["clock"]) for g in games)
    dates = [x for x in ((g["tags"].get("UTCDate") or g["tags"].get("Date") or "").replace(".", "-") for g in games) if x]
    return {
        "player": player, "games": played, "refused": refused, "score": score, "from": dates[0] if dates else None, "to": dates[-1] if dates else None,
        "rating": {"first": elo[0], "last": elo[-1]} if elo else None, "with_clocks": clocks,
        "speeds": sorted({g["tags"].get("Event", "").removeprefix("rated ").removeprefix("casual ").removesuffix(" game") for g in games} - {""}),
        "counts": rates, "per_game": per_game, "decided": decided, "focus": focus, "moments": picked,
    }


def questions(brief, rating):
    out = []
    for x in brief["moments"]:
        best = numbered(x["ply"], x["best"], 6)
        allowed = numbered(x["ply"] + 1, x["allowed"], 4)
        message = f"{x['colour']} played {x['move'].rstrip('?!')}, {ARTICLE[x['verdict']]}."
        if best:
            message += f" Instead of it, the engine's best Line was {best}."
        if allowed:
            message += f" After it, the engine's best Line for the other side was {allowed}."
        message += f" Before the move {x['before']}; after it {x['after']}. What went wrong, and what should the student have noticed?"
        out.append({"id": x["id"], "model": "queen", "pgn": x["pgn"], "ply": x["ply"], "message": message,
                    "system": SYSTEM.format(rating=rating, colour=x["colour"], verdict=ARTICLE[x["verdict"]])})
    return out


MOVE_NUMBER = re.compile(r"\b(\d+)\.(\.\.)?\s+(?=[KQRBNa-hO])")
SAN = re.compile(r"\b\d+\.(?:\.\.)?[KQRBNa-hO][^\s,;:)]*|\b(?:[KQRBN][a-h]?[1-8]?x?[a-h][1-8]|[a-h]x[a-h][1-8]|[a-h][1-8])(?:=[QRBN])?[+#]?|O-O(?:-O)?[+#]?")


def clean(text):
    """The note with its moves written as 13.Qxd4, without a sentence that judges the position in numbers."""
    if not text:
        return text
    text = MOVE_NUMBER.sub(lambda m: f"{m.group(1)}.{m.group(2) or ''}", text)
    kept = [s for s in SENTENCE.split(text) if not NUMBER.search(SAN.sub("", s))]
    return " ".join(kept) or None


def notes(folder, brief, rating):
    qs = questions(brief, rating)
    if not qs:
        return {}
    (folder / "questions.jsonl").write_text("".join(json.dumps(q, ensure_ascii=False) + "\n" for q in qs), encoding="utf-8")
    run = subprocess.run([sys.executable, str(ASK), str(folder / "questions.jsonl"), "--out", str(folder / "notes.jsonl")], capture_output=True, text=True)
    if run.returncode:
        raise Stopped(run.stderr.strip() or "ask.py stopped.")
    answers = {}
    for line in (folder / "notes.jsonl").open(encoding="utf-8"):
        a = json.loads(line)
        answers[a["id"]] = a
    return answers


def clock_words(x):
    if x["clock_left"] is None:
        return ""
    m, s = divmod(int(x["clock_left"]), 60)
    return f"{m}:{s:02d} on the clock, played in {x['seconds_spent']} seconds"


def summary_line(brief):
    s, n = brief["score"], brief["games"]
    line = f"{n} games: {s['win']} won, {s['draw']} drawn, {s['loss']} lost"
    if brief["rating"]:
        line += f", rated {brief['rating']['first']} to {brief['rating']['last']}"
    return line + "."


def write_brief(folder, brief, title):
    lines = [f"# {title}", "", summary_line(brief), ""]
    d, pg = brief["decided"], brief["per_game"]
    lines += ["## How the games were decided", ""]
    if not d:
        lines.append("They won every game here.")
    else:
        turned = [x for x in d if x["move"]]
        blunders = sum("blunder" in x["labels"] for x in turned)
        lines.append(f"Of the {len(d)} games they didn't win, {len(turned)} turned on a mistake or blunder of theirs the engine marked, "
                     f"{blunders} of them on a blunder." + (" Those moves were:" if brief["focus"] else ""))
        for f in brief["focus"]:
            lines.append(f"- {f['games']} of {f['of']}: {f['words']}.")
        if not brief["with_clocks"]:
            lines.append("- The file has no clocks, so time trouble and fast moves aren't counted.")
    lines += ["", f"Across all {brief['games']} games: {pg['blunders']:g} blunders and {round(pg['mistakes'] - pg['blunders'], 2):g} mistakes a game.", ""]
    lines += ["## Moments to go through", "", "Ask first, before showing the engine: \"What did you see here, and what did you expect your opponent to play?\"", ""]
    for i, x in enumerate(brief["moments"], 1):
        lines.append(f"### {i}. {x['move']} against {x['opponent']}, {x['date']} ({x['result']})")
        facts = [f"Before: {x['before']}. After: {x['after']}."]
        if cw := clock_words(x):
            facts.append(cw[0].upper() + cw[1:] + ".")
        lines.append(" ".join(facts))
        if x["best"]:
            lines.append(f"Better: {numbered(x['ply'], x['best'], 6)}.")
        if x["allowed"]:
            lines.append(f"It allowed: {numbered(x['ply'] + 1, x['allowed'], 4)}.")
        note = x.get("note")
        lines.append(note if note else "No explanation: the chess model didn't answer.")
        links = [f"[On the Board]({x['board']})"] + ([f"[The game]({x['site']})"] if x["site"] else [])
        lines += [" · ".join(links), ""]
    lines += ["## Homework", "", "`homework.pgn`: each moment as a chapter, to import into a Lichess study (New chapter, PGN). The answer is the engine's Line.", ""]
    (folder / "brief.md").write_text("\n".join(lines), encoding="utf-8")


def write_homework(folder, brief):
    chapters = []
    for i, x in enumerate(brief["moments"], 1):
        if not x["best"]:
            continue
        fen = x["fen"].split()
        number, black = int(fen[5]), fen[1] == "b"
        body = [f"{{ You played {x['move'].rstrip('?!')} here against {x['opponent']}. Find better. }}"]
        for j, san in enumerate(x["best"][:6]):
            ply = j + black
            n = number + ply // 2
            body.append(f"{n}.{san}" if ply % 2 == 0 else (f"{n}...{san}" if j == 0 else san))
        chapters.append(
            f'[Event "Homework {i}: {x["move"]}"]\n[Site "{x["site"]}"]\n[Date "{x["date"].replace("-", ".")}"]\n[White "?"]\n[Black "?"]\n'
            f'[Result "*"]\n[SetUp "1"]\n[FEN "{x["fen"]}"]\n[Orientation "{x["colour"].lower()}"]\n\n' + " ".join(body) + " *\n")
    (folder / "homework.pgn").write_text("\n".join(chapters), encoding="utf-8")
    return len(chapters)


def run(folder, player, rating, moments=3, with_notes=True, title=None):
    brief = diagnose(folder, player, moments)
    if not brief["games"]:
        raise Stopped(f'No analysed game in {folder / "answers.jsonl"} has "{player}" as White or Black.')
    rating = rating or (brief["rating"] or {}).get("last") or "unknown"
    answers = notes(folder, brief, rating) if with_notes else {}
    missing = 0
    for x in brief["moments"]:
        a = answers.get(x["id"]) or {}
        x["note"] = clean(a.get("text"))
        x["note_model"] = a.get("model")
        missing += with_notes and not x["note"]
    when = f", {brief['from']} to {brief['to']}" if brief["from"] else ""
    write_brief(folder, brief, title or f"Lesson brief: {player}{when}")
    chapters = write_homework(folder, brief)
    (folder / "brief.json").write_text(json.dumps(brief, ensure_ascii=False, indent=1), encoding="utf-8")
    cost = sum(float(a.get("cost_usd") or 0) for a in answers.values())
    return brief, {"games": brief["games"], "refused": brief["refused"], "score": brief["score"], "rating": brief["rating"], "with_clocks": brief["with_clocks"],
                   "per_game": brief["per_game"], "focus": brief["focus"], "moments": [x["move"] for x in brief["moments"]], "missing_notes": missing,
                   "notes_cost_usd": round(cost, 4), "brief": str((folder / "brief.md").resolve()), "homework": str((folder / "homework.pgn").resolve()) if chapters else None}


def main():
    parser = argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)
    parser.add_argument("folder", type=Path, help="the folder holding answers.jsonl, and fetched.pgn for clocks")
    parser.add_argument("--player", required=True, help="the student's name as the PGN's White and Black tags write it")
    parser.add_argument("--rating", help="roughly their rating, for the notes (default: their newest game's)")
    parser.add_argument("--moments", type=int, default=3, help="how many moments to go through (default 3)")
    parser.add_argument("--title", help="the brief's heading")
    parser.add_argument("--no-notes", action="store_true", help="make no call: the brief without the chess model's notes")
    args = parser.parse_args()
    try:
        _, totals = run(args.folder, args.player, args.rating, args.moments, not args.no_notes, args.title)
    except Stopped as stop:
        sys.exit(str(stop))
    print(json.dumps(totals, ensure_ascii=False))


if __name__ == "__main__":
    main()
```
