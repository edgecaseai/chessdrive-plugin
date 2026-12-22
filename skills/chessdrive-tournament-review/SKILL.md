---
name: chessdrive-tournament-review
description: Review every game one player played in a tournament at once with ChessDrive, for a coach after a student's event or a player after their own. Use when someone says "review all my student's games from the weekend", "go through my tournament games" or "how did I play in this event", and gives a PGN file of the event or of the player's games. The engine checks every move of every game, the chess models explain each game's turning points and worst moves at the player's level, with one lesson. Then it builds a Study, a page to step through every game. Runs in an agent that runs code, such as Claude Code, Codex or Cursor. Calls ChessDrive's engine and chess models through the `chessdrive` CLI. Not for what to work on across the games, or preparing a lesson from a student's recent games; that's `chessdrive-diagnosis`, which can follow this review on the same engine answers.
---

# Tournament review

**Unpack the scripts first.** This plugin holds its Python scripts as text, one `.py.md` file each. Wherever you can run code, before anything else read `chessdrive-vectors/references/unpack.md`, in the folder beside the one this file is in, and run its one command, which prints a folder. From then on `<this Skill's folder>` is this Skill's folder inside the printed one, `<the printed folder>/chessdrive-tournament-review`: read every file and run every script from there. Where you can't run code, skip this, and `<this Skill's folder>` is the folder this file is in.

You review one player's games from one event, all at once. The engine judges every move and the chess models explain the moves that mattered, so nothing rests on your own reading of the board. Read `<this Skill's folder>/../chessdrive-vectors/references/calls.md` before your first call: it has who judges what, how to make calls at once and what to do when one is refused. Your app gave you the folder this file is in, so don't search for it.

Two limits hold in everything you write:

- **Judge positions and moves in words.** Never write centipawns, a score such as `+1.3`, a win percentage or a move's `win_chance_lost`. The scripts give every position in words: copy them. A player's score in the event, such as "2½ of 5", is a count and is fine.
- **Name only moves the tools gave you:** a move of a game, a `best` Line, or a move in a note. Copy them exactly.

## If they ask what this does, or give too little

Say this, and wait: "Give me a PGN file of the tournament, or of the player's games from it, and the player's name as the file writes it. I'll check every move of every game with the engine, explain each game's turning points and worst moves at their level, and build a page to step through every game. It takes a few minutes."

## What you need

- **In a chat app, Claude's or ChatGPT, or anywhere you can't run code,** this Skill can't run: the event's games go through the CLI. Say so in a line, and offer to review the games one at a time with the `chessdrive-game-review` Skill, starting with the game they care about most. Stop here.
- **Somewhere to run code,** on the person's machine: Claude Code, Codex, Cursor or another coding agent, with Python 3.11 or later. The scripts need nothing else.
- **The `chessdrive` CLI at 0.6.0 or later, signed in.** Read `<this Skill's folder>/../chessdrive-vectors/references/set-up.md` and do what it says: it checks each of these and walks the person through whatever is missing, one step at a time.

The scripts are in `<this Skill's folder>/scripts` and in the `chessdrive-vectors` and `chessdrive-game-review` Skills beside this one. If either isn't there, only part of the Plugin was installed: ask them to add the whole Plugin from https://chessdrive.io/skills, and stop. Run every command from the person's own folder, by the scripts' full paths, so `tournament/` and the page land there and never in a Skill's folder.

## Step 1: Get the games

You need a PGN file and the player's name as its `White` and `Black` tags write it. The file can hold the whole event, every player's games, as an organiser, a chess-results page or a Lichess broadcast gives it: the script keeps the player's own. Ask only for what's missing, once, in one message:

- **The file.** Use the path they gave. With no file but a Lichess or chess.com username, for an online event, read `<this Skill's folder>/../chessdrive-vectors/references/get-games.md` and fetch the event's games with its script, with `--since` and `--until` set to the event's first and last day. Otherwise give its steps for their site as they're written. Never call `search`, and don't bring it up: it can't find a player's games.
- **The player's name,** as the file writes it, such as "Silva, Ana". If you have a name and the script says it isn't in the file, it lists the names that are: ask which is theirs.
- **Their rating,** only if the file gives none and they didn't say: "roughly their rating" is enough. A coach gives the student's.

```bash
python3 <this Skill's folder>/scripts/event.py pick <file> --player "<their name>" --out tournament
```

It keeps their games with moves, in round order, at most 12, and writes them to `tournament/games.pgn`. Add `--event "<a word of the event's name>"` when the file holds games from several events. It prints the `player`, their `rating` from the newest game, `games`, `score`, `rounds`, each with its `round` number, `colour`, `opponent`, `opponent_rating` and `result`, and `left_out`, counting the games it didn't keep. Over 12 games, it keeps the newest 12 and says so as `older_than_max`: tell the person, and ask whether that's the event. Say which games you found, with each round's opponent, so they can stop you if they're the wrong ones, and go on without waiting.

Tell them 5 games take about 2 minutes. Name the cost only if they ask: about 6 cents a game.

## Step 2: Check every game

```bash
chessdrive engine --games tournament/games.pgn --out tournament/engine.jsonl
```

It reviews each game whole, as many at once as the Plan allows, so never run the games one by one yourself. Give it a 10-minute timeout, or run it in the background and wait to be told it has finished, rather than checking on it. Stopped, the same command carries on and bills no game twice. It ends with how many games it analysed and refused: name any refused game in your answer.

## Step 3: Explain each game

Run these in order, joined with `&&` as one command, in the background with a 10-minute timeout, and wait to be told they've finished. Add `--rating <their rating>` to `notes` when the file gives none or the person gave another.

```bash
python3 <this Skill's folder>/scripts/event.py notes tournament
python3 <this Skill's folder>/../chessdrive-vectors/scripts/ask.py tournament/questions.jsonl --out tournament/answers.jsonl
python3 <this Skill's folder>/scripts/event.py study tournament
```

- **`notes`** picks, in each game, the moves Game review's Step 3 heads an answer with: the player's worst three mistakes and blunders and the turning points by either side, five at most. Queen explains each of those that's a mistake or blunder, in at most three sentences, at the player's level, and Knight gives an inaccuracy among them, and every other inaccuracy, mistake and blunder of the player's, one line. The other side's other marked moves get no note. Each message carries the move, the engine's best Line and the position before and after it in words, as Game review's Step 4 sends them. It prints `queen` and `knight`, the calls it wrote.
- **`ask.py`** asks them, 6 at once, as `calls.md` says, and labels a note no model gave rather than fill it in.
- **`study`** builds the Study, as Step 4 says.

## Step 4: The Study

`study` builds the person a Study, a page of every game to step through, in the `chessdrive-study` Skill's frame, beside the `tournament` folder: the list of games, the Board, the card On the board with the verdict and note of the move on view, word for word, or its label where none was asked or no model gave one, the "Ask about this position" card, each game's turning points and a graph of White's chance to win, and under them the event's counts. It makes the page's Study key, which is free, and checks the page with that Skill's `check.py`.

It prints one JSON object:

- `study`, the page's full path, and `check`, which is `ok`.
- `facts`: the score, how many of each mark the engine gave the player, where their mistakes and blunders came, and in how many games they stood winning and didn't win, or losing and didn't lose. Each is a sentence of counts you can copy.
- `games`, in round order, each with its `round` number, or null when the file gives none, `colour`, `opponent`, `opponent_rating`, `result`, `outcome`, `marked`, the player's count of each mark, `listed`, the moves the game heads, in game order, and `missing`, the notes no model gave. Each `listed` move has `move` with its mark, `verdict`, `by`, `player` or `opponent`, `turning_point`, true when a different side stood better after it, `costliest`, true on the player's costliest move of the game, `before` and `after` in words, `best`, the engine's Line, and `note`.
- `costliest`: the player's costliest move of the event, with its `game`, `round`, `move`, `verdict` and `note`.
- `refused`, `missing`, `knight_for_queen`, true when Queen's calls ran out on Free and Knight answered, and `cost_usd`.

**Build on the page** where it helps this person, asked or not, as Game review's Step 5 says: its moves, verdicts and notes are in `DATA`, and `frame.md`, `board.md` and `review.md` in `<this Skill's folder>/../chessdrive-study/references/` say how the page works. A note stays word for word: it can move or be hidden, never be reworded. After a change, run `python3 <this Skill's folder>/../chessdrive-study/scripts/check.py <the page>` and fix each line it prints until it prints `ok`. A run again rebuilds the page from the saved answers, bills nothing, and keeps its Study key.

Open the page for the person first, as that Skill's Step 6 says, with `open`, `xdg-open` or `start`.

## Step 5: Answer

This answer is the Study's hand-over, so write no other. Write the player's name, or "you" when it's their own event, never he or she.

```markdown
**Ana scored 2½ of 4, and 4 of Ana's 7 mistakes and blunders came in the middlegame.** One more sentence from `facts`.

How to use the Study, in one line, with the page's full path as a link, and that Skill's line on keeping it and its key.

### Round 1: lost with Black against Kim (2104)
The game turned at 23...Rd8?, when … (from its note). Ana's costliest move was 31...Kf8??: … (from its note).

### Round 2: drew with White against …
…

**The lesson:** one or two sentences, from the note of the event's costliest move.

Want me to find what to work on across these games, and prepare your next lesson with Ana from them?
```

- **Start with the bold answer,** from `facts` and the games' results, with nothing before it.
- **One heading a game,** in round order: "Round" and its number, or "Game" and its place when the file gives no round, the outcome, the colour and the opponent with their rating. Under it, at most two of its `listed` moves, the first with `turning_point` and the one with `costliest`, or one move when they're the same, each in one or two sentences drawn from its note, at the player's level, with the move written as `listed` gives it, mark and all. Leave the rest to the page. A game with no mistake or blunder of the player's says so: "The engine found no mistakes or blunders by Ana in this game."
- **The lesson** comes from the note of the event's `costliest` move, and adds no tactic of your own. When `costliest` is null or has no `note`, leave the lesson out. Name no habit across the games: this review reads each game on its own, and what came back across them is Diagnosis's job, on the same engine answers.
- **Notes.** A note loses a sentence for two reasons and no other, as Game review's Step 4 says: it links a move to a Line the reply doesn't have, which `ask.py` has already dropped, or it says the opposite of the engine, such as calling a marked move good. Leave such a sentence out of your answer. If any note is missing, say how many, and name every refused game.
- **End** with one short line offering one follow-up: what to work on and the next lesson, from these games, as Follow-ups says, or a drill PGN of the event's mistakes.

## Follow-ups

- **A question about a position** they saw: as `calls.md` says. Each game's answer is a line of `tournament/engine.jsonl`, whose `moves` hold the engine's answer for every position of the game, so a question about one needs no `engine` call.
- **"What should they work on?" or "Prepare my next lesson from these games":** the `chessdrive-diagnosis` Skill, on this event's engine answers, so no game is checked or billed twice. Copy them where it reads them, then follow its Step 3 and Step 4 and skip its Steps 1 and 2:

  ```bash
  mkdir -p diagnosis && cp tournament/engine.jsonl diagnosis/answers.jsonl && cp tournament/games.pgn diagnosis/fetched.pgn
  ```

  For the student's games over more weeks than one event, start Diagnosis at its Step 1 instead.
- **"Go through round 3 in more depth":** answer as Game review's Step 6 does, from that game's line of `tournament/engine.jsonl` and its notes in `tournament/answers.jsonl`, with no new call but a Queen note on a marked move that has only Knight's line, made as Game review's Step 4 says.
- **"Turn it into homework for my student":** build a Worksheet with the `chessdrive-study` Skill, from the player's mistakes and blunders and their notes, so the student has a page of boards to find the better move.
- **"Make a drill PGN of the mistakes":** one game per mistake, in one PGN block, each with `[SetUp "1"]`, `[FEN "<the move's fen>"]` and `[Result "*"]`. Its moves are the `best_line`, after a first comment such as `{ You played 14...Qd7 here. Find better. }`. Lichess makes each game a chapter of a study.

## Rules

- Name moves in algebraic notation (`Nf3`, `O-O`), never UCI, with their number (`14...Qd7`). Marks come only from `verdict`: `?!`, `?` or `??`, and none on a `best` or `good` move.
- Name no price unless they ask, and then give `cost_usd`, never a guess.
- Every call is billed to the person's ChessDrive Account: one engine pass a game, a Queen note on each mistake and blunder a game heads, five at most, and a Knight line on each other marked move of the player's. Reuse `tournament/` for follow-ups: running the same commands again bills nothing already answered. A fresh run over the same games can mark a few different mistakes, as the engine's search varies; reusing the folder keeps them.
- The PGN file and `tournament/` stay on the person's machine, apart from what each `engine` and `generate` call sends.
- Before you send, read your answer once for a number judging a position, a mark that isn't the move's `verdict`, a word for a position that isn't one the scripts gave, a habit across the games, a game left without its heading, a he or she for the player, a price they didn't ask for, and anything the tools didn't say. Fix what you find.
