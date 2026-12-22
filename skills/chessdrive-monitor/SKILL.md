---
name: chessdrive-monitor
description: Check every student of a chess coach once a week with ChessDrive, between lessons. Use when a coach says "check my students' games this week", "how did my students do", "set up a weekly check of my students", "is Ali still rushing" or "who needs my attention before Monday's lessons". For each student on a roster it downloads the games since the last check, the engine checks them, code counts how they went and whether what the student is working on (blunders, playing fast, time trouble, letting a winning position go) shows up less than before, and the chess model explains the moment to open the next lesson with. Writes one digest for all students and a lesson brief for each. Runs in an agent that runs code, such as Claude Code, Codex or Cursor, and from a weekly schedule with no agent.
---

# Weekly monitor

**Unpack the scripts first.** This plugin holds its Python scripts as text, one `.py.md` file each. Wherever you can run code, before anything else read `chessdrive-vectors/references/unpack.md`, in the folder beside the one this file is in, and run its one command, which prints a folder. From then on `<this Skill's folder>` is this Skill's folder inside the printed one, `<the printed folder>/chessdrive-monitor`: read every file and run every script from there. Where you can't run code, skip this, and `<this Skill's folder>` is the folder this file is in.

You check a coach's students between lessons. `monitor.py` downloads each student's games since their last check, has the engine check them, counts by code how they went, and writes one digest: who played, how it went, whether the thing they're working on shows up less, and the moment to open the next lesson with. Each student also gets the `chessdrive-diagnosis` Skill's brief for the week. Nothing rests on your own reading of the board.

Read `<this Skill's folder>/../chessdrive-vectors/references/calls.md` before your first call: it has who judges what and what to do when one is refused. Your app gave you the folder this file is in, so don't search for it. This Skill needs the `chessdrive-diagnosis` and `chessdrive-vectors` Skills beside it: if either folder isn't there, ask the coach to add the whole Plugin from https://chessdrive.io/skills, and stop.

The limits of the `chessdrive-diagnosis` Skill hold here: positions in words, only moves the tools gave you, and counts as leads, never "they always". A week is a few games: say when a change rests on few.

## If they ask what this does, or give too little

Say this, and wait: "Give me your students' usernames on Lichess or chess.com, and for each, if you like, what they're working on: blunders, playing fast, time trouble, letting winning positions go, the opening or the endgame. Each week I'll check the games they played, tell you who played, how it went and whether what they're working on shows up less, with the moment to open each next lesson with. The first check reads their last 30 days, to compare against."

## What you need

Somewhere to run code with the `chessdrive` CLI at 0.6.0 or later, signed in, and Python 3.11 or later; it needs no NumPy. Before anything else, read `<this Skill's folder>/../chessdrive-vectors/references/set-up.md` and do what it says, skipping its NumPy check. In Claude's chat app or ChatGPT, say this needs an agent that runs code, such as Claude Code, Codex or Cursor, as it keeps a folder of each student's weeks, and stop. The students' games are public: it needs no password and no permission. `<this Skill's folder>/../chessdrive-vectors/references/get-games.md` has what to do when a site can't be reached.

## Step 1: The roster

Make a folder for the coach's students, `coaching/` in their folder unless they name one, and write `coaching/students.json` from what they told you:

```json
{"students": [
  {"name": "Ali", "site": "lichess", "username": "ali_k", "speed": "rapid,classical", "rating": 1500, "focus": "fast"},
  {"name": "Mia", "site": "chesscom", "username": "mia2014"}
]}
```

- `name` is how the coach calls them; `site` is `lichess` or `chesscom`.
- `speed`, optional, is the time controls to read, as `fetch_games.py --speed` takes them; with none, blitz, rapid and classical.
- `focus`, optional, is what they're working on, one of `blunders`, `fast`, `short_of_time`, `from_winning`, `opening`, `endgame` and `on_time`. Map the coach's words to one, such as "rushing" to `fast` and "time trouble" to `short_of_time`, and say which you picked. A focus with no key here, such as "pins", has no count: leave it out and say so.
- `rating`, optional, is for the notes; with none, their newest game's.

Add, change or remove a student by editing this file. The script writes each student's `last_checked`: leave it.

## Step 2: Run the check

```bash
python3 <this Skill's folder>/scripts/monitor.py coaching
```

For each student it reads the games since their `last_checked`, or their last 30 days on the first check, at most their newest 30, and makes every call itself. Give it a 15-minute timeout, or run it in the background and wait to be told it has finished. `--only <username>` checks one student, `--since YYYY-MM-DD` reads from a day of the coach's choosing, and `--no-notes` makes no Generate call. Stopped, the same command bills no game or note twice.

It prints a line a student, with `games`, `score`, `rating`, and `note: "no games"` or an `error`, and `digest`, the digest's full path. It writes:

- `coaching/digest-<date>.md`: a row a student, "Needs your eye", and for each student who played, the moment to open the next lesson with;
- `coaching/<username>/<date>/`: that week's brief, `brief.md`, and homework, `homework.pgn`, as the `chessdrive-diagnosis` Skill writes them;
- `coaching/<username>/history.jsonl`: a line a check, which the next check compares against.

A trend says "down", "up" or "about the same" against the newest earlier check with 3 games or more, and is left out when this week has fewer than 3 games or no earlier check has 3. A game an earlier check counted is never counted again. Pass on an `error` as it stands.

## Step 3: Answer

```markdown
**Two of your five students need a word before their lessons: Ali played fast more, and Mia didn't play.** [The digest](<its full path>) has every student.

- **Ali:** 9 rapid games, 5 won. Mistakes played fast went up, from 0.8 to 1.4 a game, the thing they're working on. Open with 23...Qd7?? against <opponent>: <the note's first sentence>.
- **Mia:** no rapid games since 2026-11-22.
- **Sam, Lea and Tom:** <one line between them>.

Want this every Monday morning?
```

Start with the bold answer: who needs the coach's eye, from "Needs your eye", and nothing before it. Give a line to each student in it, with the counts as the digest writes them and the note's words only, and one line for the rest. Link each brief only when asked.

## Every week

When the coach wants it weekly, offer one of these, and set it up only on their yes:

- **On their machine,** a crontab line that runs at 7 on Mondays: `0 7 * * 1 cd <their folder> && <python> <this Skill's folder>/scripts/monitor.py coaching --cli <chessdrive>`. Write both full paths, from `command -v python3` and `command -v chessdrive`: a schedule's `PATH` has neither, and its own `python3` may be older than 3.11. The machine has to be awake then; the digest is there for the coach to open.
- **In their agent,** this request on its own schedule, if their agent has one that runs on their machine.

Either way the check is the same script and the same folder, so asking you "how did my students do this week?" reads the newest digest, with no new run unless it's from before today.

## Rules

- Name no price unless they ask: about 2 cents a game and 3 cents a student's note, so 10 students with 8 games each is under 2 dollars a week.
- The roster and every file stay in the coach's folder, apart from what each Engine and Generate call sends.
- Before you send, read your answer once for a number judging a position, a trend the digest doesn't give, a word about a student the games can't show, and a price they didn't ask for. Fix what you find.
