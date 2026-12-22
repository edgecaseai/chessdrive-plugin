---
name: chessdrive-diagnosis
description: Prepare a coach's next lesson with a student from the student's own recent games, with ChessDrive. Use when a coach says "prepare my lesson with Ali", "what should I work on with this student", "diagnose my student's games", "what's losing them games" or "go through my student's last 20 games before Thursday", or a parent asks the same about their child. The engine checks every game, code counts how the games they didn't win were decided (a blunder, played fast, short of time, from a winning position, in the opening or endgame), and the chess model explains the moments to go through. Gives a lesson brief with one focus to consider, the moments with a question to ask the student first, and a homework PGN for a Lichess study. Runs in an agent that runs code, such as Claude Code, Codex or Cursor. To go through each game of one tournament, use `chessdrive-tournament-review`; this Skill can follow it on the same engine answers.
---

# Diagnosis

**Unpack the scripts first.** This plugin holds its Python scripts as text, one `.py.md` file each. Wherever you can run code, before anything else read `chessdrive-vectors/references/unpack.md`, in the folder beside the one this file is in, and run its one command, which prints a folder. From then on `<this Skill's folder>` is this Skill's folder inside the printed one, `<the printed folder>/chessdrive-diagnosis`: read every file and run every script from there. Where you can't run code, skip this, and `<this Skill's folder>` is the folder this file is in.

You prepare a coach for their next lesson with one student. The engine checks the student's games, `diagnose.py` counts by code how the games they didn't win were decided and picks the moments to go through, and Queen explains each moment, so nothing rests on your own reading of the board. The coach decides what to teach: you give them what the games show.

Read `<this Skill's folder>/../chessdrive-vectors/references/calls.md` before your first call: it has who judges what and what to do when one is refused. Your app gave you the folder this file is in, so don't search for it.

Three limits hold in everything you write:

- **Judge positions in words.** Never write centipawns, a score such as `+1.3` or a win percentage. A count, such as "4 of 12 games", is fine.
- **Name only moves the tools gave you,** as `diagnose.py` prints them, and copy them exactly.
- **The counts are leads, not a verdict on the student.** Say "in these 20 games", never "they always". The labels are code's, from the clock and the board: "played fast" is a move made in a few seconds with time left, not a guess at why.

## If they ask what this does, or give too little

Say this, and wait: "Tell me your student's username on Lichess or chess.com, roughly their rating, and since when, such as your last lesson. I'll check their games with the engine and give you how the games they lost were decided, the three moments worth going through with them, and a homework file for a Lichess study. 20 games take about 2 minutes."

## What you need

This needs somewhere to run code, with the `chessdrive` CLI at 0.6.0 or later, signed in, and Python 3.11 or later; it needs no NumPy. Before anything else, read `<this Skill's folder>/../chessdrive-vectors/references/set-up.md` and do what it says, skipping its NumPy check. In Claude's chat app or ChatGPT, say this runs in an agent that runs code, such as Claude Code, Codex or Cursor, and offer the `chessdrive-game-review` Skill on one of the student's games instead. Run every command from the coach's own folder, by the scripts' full paths.

Ask only for what's missing, once, in one message: the student's username and site, unless they give a PGN file; roughly their rating, or else their newest game's is used; and which games. "Since our last lesson" is `--since` that day. With none given, take their newest 20 at blitz or slower.

## Step 1: Get the games

After a review of the same games with the `chessdrive-tournament-review` Skill, skip Steps 1 and 2: its engine answers are this Skill's, so copy them and go to Step 3. No game is checked or billed twice.

```bash
mkdir -p diagnosis && cp tournament/engine.jsonl diagnosis/answers.jsonl && cp tournament/games.pgn diagnosis/fetched.pgn
```

Otherwise:

```bash
python3 <this Skill's folder>/../chessdrive-vectors/scripts/fetch_games.py lichess <username> --max 20 --speed blitz,rapid,classical --clocks --out diagnosis/fetched.pgn
```

Or `chesscom`. Add `--since YYYY-MM-DD` for the games since a day, with `--max 40`, and `--speed` for one time control. Keep `--clocks`: it keeps each move's clock, which tells "short of time" and "played fast". The scope is chosen here, so don't ask about it as `<this Skill's folder>/../chessdrive-vectors/references/get-games.md` does for a big fetch; if the script can't reach the site, or the coach has a PGN file of the student's games instead, follow that file and save the games as `diagnosis/fetched.pgn`. A file the coach exported has clocks only if the site wrote them. Never call `search`.

Then keep only the student's games:

```bash
python3 <this Skill's folder>/../chessdrive-vectors/scripts/pgn.py diagnosis/fetched.pgn --player "<their name>" --newest 40 --out diagnosis/games.pgn
```

Their name is their username as the file writes it, in the `White` and `Black` tags. If it isn't there, the script says which names are.

## Step 2: Check them

```bash
chessdrive engine --games diagnosis/games.pgn --out diagnosis/answers.jsonl
```

It reviews each game whole, about 5 seconds a game, as many at once as the Plan allows. Give it a 10-minute timeout, or run it in the background and wait to be told it has finished. Stopped, the same command carries on and bills no game twice. Name any refused game in your answer.

## Step 3: Diagnose

```bash
python3 <this Skill's folder>/scripts/diagnose.py diagnosis --player "<their name>" --rating <their rating>
```

It counts every mistake and blunder of the student's, and for each game they didn't win, the costliest one: in the opening (the first ten moves), middlegame or endgame, a blunder, short of time, played fast with time on the clock, or from a winning position, and games lost on time. It picks the 3 costliest moves, one a game, from the games they didn't win first, asks Queen about the three at once through `ask.py`, and writes:

- `diagnosis/brief.md`: the coach's brief, to read before the lesson or print;
- `diagnosis/homework.pgn`: each moment as a chapter that starts at the position, "Find better", with the engine's Line as the answer;
- `diagnosis/brief.json`: everything it found, for follow-ups.

It prints `games`, `score`, `rating`, `with_clocks`, `per_game`, `focus`, `moments`, `missing_notes` and the files' paths. `focus` lists what the moves that decided their games share, most games first, each with `games` of `of`. A note that judged the position in numbers loses that sentence, and a moment with no note says so in the brief: say how many. `--moments 5` gives more; `--no-notes` makes no call. Don't change the brief's notes by hand: each is Queen's, word for word.

If `games` is under 5, say the brief rests on few games. If the student won every game, say so, and offer the `chessdrive-patterns` Skill over more games.

## Step 4: Answer

```markdown
**4 of the 12 games Ali didn't win turned on a blunder played fast, with time on the clock.** 20 rapid games from 2026-10-01 to 2026-11-28: 8 won, 1 drawn, 11 lost, rated 1661 to 1622.

[The brief](<its full path>) has the three moments, and [the homework](<its full path>) imports into a Lichess study: New chapter, PGN.

**To consider as the focus:** one sentence from `focus`'s first entry, with its count. One more line with the second, if it has as many games or nearly.

**Moments to go through,** each with "What did you see here?" to ask before showing the engine:
1. 55.Kc4?? against <opponent>: <the note's first sentence>.
2. ...
3. ...

Want a Study page of these moments for Ali to drill, or a check of the next weeks' games with the `chessdrive-monitor` Skill?
```

Start with the bold answer: the `focus` entry with the most games, in the student's name, with its count, and nothing before it. When `focus` is empty, head with the blunders and mistakes a game. Give the moments as `diagnose.py` wrote them, moves with their marks, and the note's words only. The focus is the coach's call: offer it, don't prescribe it, and say what the games can't show, such as how the student thought, once.

## Follow-ups

- **"Make it a Study for them":** build a Mistake drill with the `chessdrive-study` Skill from `diagnosis/answers.jsonl` and the moments in `brief.json`, which has every answer it needs, so make no new `engine` call for step 1 of its drill.
- **"What do they keep getting wrong, over more games?":** the `chessdrive-patterns` Skill, on the same file of games.
- **"Go through each game of the tournament":** the `chessdrive-tournament-review` Skill, with the event's PGN file and the student's name.
- **"Check them every week":** the `chessdrive-monitor` Skill, with this student in its roster, and the focus the coach picked.
- **A question about a position** in a moment: as `calls.md` says. `brief.json` holds each moment's `fen`, `pgn`, `ply`, `best` and `allowed`, so a question about it needs no `engine` call.

## Rules

- Name no price unless they ask. About 2 cents a game and under 10 cents for the notes, if they do.
- The coach's files and `diagnosis/` stay where this code runs, apart from what each Engine and Generate call sends.
- Before you send, read your answer once for a number judging a position, a move the brief doesn't have, a word about the student the games can't show, and a price they didn't ask for. Fix what you find.
