# monitor.py

The whole text of `monitor.py`, a script of the `chessdrive-monitor` Skill. Claude's plugin directory takes no script files, so it's held here as text. Don't run or copy it from here: `unpack.md`, in `chessdrive-vectors/references`, writes it out as the file it is.

```python
#!/usr/bin/env python3
"""A coach's weekly check on every student: the games each played since the last check, how they went, whether the
thing they're working on shows up less, and the moment to open the next lesson with. Python 3.11 or later, the
standard library only, with the `chessdrive` CLI signed in. It makes every call itself, so it runs from a schedule
with no agent.

    python3 monitor.py coaching
    python3 monitor.py coaching --only xacaso64 --since 2026-11-01

Reads coaching/students.json, the roster:

    {"students": [{"name": "Ali", "site": "lichess", "username": "xacaso64", "speed": "blitz,rapid,classical",
                   "rating": 1600, "focus": "fast"}]}

`focus`, optional, is what the student is working on, one of FOCUS below. For each student it downloads their games
since their last check (on the first, the last FIRST_DAYS days), at most --max of the newest, with clocks; drops any an
earlier check already counted; has the engine check them, `chessdrive engine --games`; and writes the Diagnosis Skill's brief for them, with MOMENTS moments,
in coaching/<username>/<date>/. It adds the week's numbers to coaching/<username>/history.jsonl, sets the student's
`last_checked`, and writes coaching/digest-<date>.md, one row a student and what needs the coach's eye. A rate is
compared with the newest earlier check that had at least FEW games. A student
who played nothing gets a row that says so, and costs nothing. Stopped, the same command bills no game or note twice.
It prints one JSON object: a line a student and the digest's path.
"""

import argparse
import datetime
import json
import os
import re
import shutil
import subprocess
import sys
from pathlib import Path

sys.dont_write_bytecode = True  # keeps the Plugin's folder as it was installed

HERE = Path(__file__).resolve().parent
SKILLS = HERE.parent.parent
sys.path.insert(0, str(SKILLS / "chessdrive-diagnosis" / "scripts"))
import diagnose  # noqa: E402

VECTORS = SKILLS / "chessdrive-vectors" / "scripts"
FIRST_DAYS = 30  # the first check sets the baseline, so it reads further back than a week
MOMENTS = 2
SPEED = "blitz,rapid,classical"
FOCUS = {  # a focus, and the rate per game that tells whether it shows up less
    "blunders": ("blunders", "blunders a game"),
    "fast": ("fast", "mistakes played fast a game"),
    "short_of_time": ("short_of_time", "mistakes short of time a game"),
    "from_winning": ("from_winning", "winning positions let go a game"),
    "opening": ("opening", "mistakes in the first ten moves a game"),
    "endgame": ("endgame", "mistakes in the endgame a game"),
    "on_time": ("on_time", "games lost on time a game"),
}
FEW = 3  # fewer games than this in a week are too few to compare a rate on


def run(args, **kw):
    return subprocess.run(args, capture_output=True, text=True, encoding="utf-8", **kw)


def fetch(student, since, most, folder):
    out = folder / "fetched.pgn"
    if out.exists():
        return True, ""
    done = run([sys.executable, str(VECTORS / "fetch_games.py"), student["site"], student["username"], "--since", since,
                "--speed", student.get("speed") or SPEED, "--max", str(most), "--clocks", "--out", str(out)])
    if done.returncode:
        message = (done.stderr or done.stdout).strip()
        return False, message
    return True, ""


def game_id(tags):
    return "|".join(diagnose.key_of(tags))


def new_games(folder, counted):
    """Writes new.pgn, the downloaded games no earlier check counted, and returns their ids. A check's day is read from
    00:00 UTC, so the games of the day before it ran come down again."""
    text = (folder / "fetched.pgn").read_bytes().decode("utf-8", "surrogateescape")
    kept, ids = [], []
    for chunk in re.split(r"(?m)^(?=\[Event )", text):
        tags = dict(diagnose.TAG.findall(chunk))
        if tags and game_id(tags) not in counted:
            kept.append(chunk.rstrip() + "\n\n")
            ids.append(game_id(tags))
    (folder / "new.pgn").write_bytes("".join(kept).encode("utf-8", "surrogateescape"))
    return ids


def analyse(student, folder, cli):
    picked = run([sys.executable, str(VECTORS / "pgn.py"), str(folder / "new.pgn"), "--player", student["username"], "--newest", "1000",
                  "--out", str(folder / "games.pgn")])
    if picked.returncode:
        return picked.stderr.strip()
    engine = run([cli, "engine", "--games", str(folder / "games.pgn"), "--out", str(folder / "answers.jsonl")])
    if engine.returncode:
        return (engine.stderr or engine.stdout).strip() or "the engine stopped"
    return ""


def history_of(path):
    return [json.loads(line) for line in path.open(encoding="utf-8")] if path.exists() else []


def baseline(history):
    """The newest earlier check with enough games to compare against, or None."""
    return next((h for h in reversed(history) if h.get("games", 0) >= FEW), None)


def trend(now, before, games_now):
    """A rate this week against an earlier check's, in words, or None when there's too little to compare."""
    if before is None or games_now < FEW:
        return None
    if abs(now - before) < max(0.25, 0.25 * before):  # a quarter either way, as a week of games moves a rate by chance
        return "about the same"
    return "down" if now < before else "up"


def check(student, root, today, since_arg, most, cli, with_notes):
    user = student["username"]
    home = root / user
    history = [h for h in history_of(home / "history.jsonl") if h["date"] != today]  # a second run today replaces its row
    if since_arg:
        since = since_arg
    elif student.get("last_checked"):
        since = student["last_checked"]
    else:
        since = (datetime.date.fromisoformat(today) - datetime.timedelta(days=FIRST_DAYS)).isoformat()
    folder = home / today
    folder.mkdir(parents=True, exist_ok=True)
    line = {"name": student.get("name") or user, "username": user, "since": since, "games": 0}
    ok, message = fetch(student, since, most, folder)
    if not ok:
        if "has no games" in message:
            line["note"] = "no games"
            return line, None, history
        line["error"] = message
        return line, None, history
    line["ids"] = new_games(folder, {i for h in history for i in h.get("ids", [])})
    if not line["ids"]:
        line["note"] = "no games"
        return line, None, history
    error = analyse(student, folder, cli)
    if error:
        line["error"] = error
        return line, None, history
    try:
        brief, totals = diagnose.run(folder, user, student.get("rating"), MOMENTS, with_notes,
                                     f"{student.get('name') or user}: games from {since} to {today}")
    except diagnose.Stopped as stop:
        line["error"] = str(stop)
        return line, None, history
    line.update({k: totals[k] for k in ("games", "score", "rating", "per_game", "focus", "moments", "missing_notes", "brief")})
    return line, brief, history


def rate_words(rate, label):
    return f"{rate:g} {label}"


def digest(root, today, rows, roster):
    by_user = {s["username"]: s for s in roster}
    lines = [f"# Your students, {today}", ""]
    attention, table = [], ["| Student | Games | Won, drawn, lost | Rating | Blunders a game | Focus |", "|---|---|---|---|---|---|"]
    for row, brief, history in rows:
        s = by_user[row["username"]]
        name = row["name"]
        if row.get("error"):
            table.append(f"| {name} | | | | | |")
            attention.append(f"- **{name}:** the check didn't finish: {row['error']}")
            continue
        if not row["games"]:
            table.append(f"| {name} | 0 | | | | |")
            attention.append(f"- **{name}** played no {s.get('speed') or SPEED} games since {row['since']}.")
            continue
        before = baseline(history)
        sc, r = row["score"], row["rating"]
        rating = f"{r['first']} to {r['last']}" if r else ""
        blunders = row["per_game"]["blunders"]
        t = trend(blunders, before["per_game"]["blunders"] if before else None, row["games"])
        blunder_cell = f"{blunders:g}" + (f", {t}" if t else "")
        focus_cell = ""
        if s.get("focus") in FOCUS:
            key, label = FOCUS[s["focus"]]
            now = row["per_game"][key]
            ft = trend(now, before["per_game"][key] if before else None, row["games"])
            focus_cell = rate_words(now, label) + (f", {ft} from {before['per_game'][key]:g}" if ft and before else "")
            if ft == "up":
                attention.append(f"- **{name}:** {label} went up, from {before['per_game'][key]:g} to {now:g}, the thing they're working on.")
            elif ft == "down":
                attention.append(f"- **{name}:** {label} went down, from {before['per_game'][key]:g} to {now:g}. Worth saying so.")
        elif row["focus"]:
            top = row["focus"][0]
            focus_cell = f"none set; {top['games']} of {top['of']} games they didn't win turned on a move {top['words']}"
        if row["games"] < FEW:
            attention.append(f"- **{name}** played {row['games']} game{'s' if row['games'] > 1 else ''} since {row['since']}, too few to compare.")
        if row["missing_notes"]:
            attention.append(f"- **{name}:** {row['missing_notes']} moment{'s' if row['missing_notes'] > 1 else ''} without a note: the chess model didn't answer.")
        table.append(f"| {name} | {row['games']} | {sc['win']}, {sc['draw']}, {sc['loss']} | {rating} | {blunder_cell} | {focus_cell} |")
    lines += table + [""]
    if attention:
        lines += ["## Needs your eye", ""] + attention + [""]
    for row, brief, _ in rows:
        if not brief or not brief["moments"]:
            continue
        x = brief["moments"][0]
        lines += [f"## {row['name']}", "", f"Open the next lesson with {x['move']} against {x['opponent']}, {x['date']}. Before: {x['before']}. After: {x['after']}.",
                  x.get("note") or "No explanation: the chess model didn't answer.", "",
                  f"[On the Board]({x['board']}) · [Their brief]({Path(row['brief']).relative_to(root.resolve())})", ""]
    path = root / f"digest-{today}.md"
    path.write_text("\n".join(lines), encoding="utf-8")
    return path


def put_cli_on_path(cli):
    if os.path.dirname(cli):
        os.environ["PATH"] = os.path.dirname(os.path.abspath(cli)) + os.pathsep + os.environ.get("PATH", "")


def main():
    parser = argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)
    parser.add_argument("root", type=Path, help="the coaching folder, holding students.json")
    parser.add_argument("--only", help="check only this username")
    parser.add_argument("--since", help="read games from this day, as YYYY-MM-DD, instead of each student's last check")
    parser.add_argument("--max", type=int, default=30, help="at most this many of a student's newest games a check (default 30)")
    parser.add_argument("--no-notes", action="store_true", help="make no Generate call: the numbers and moments without notes")
    parser.add_argument("--cli", default=shutil.which("chessdrive") or "chessdrive", help="the chessdrive CLI, for a schedule whose PATH lacks it")
    args = parser.parse_args()
    put_cli_on_path(args.cli)
    roster_path = args.root / "students.json"
    if not roster_path.exists():
        sys.exit(f"No {roster_path}. Write the roster first, as the Skill says.")
    roster = json.loads(roster_path.read_text(encoding="utf-8"))
    students = [s for s in roster.get("students", []) if not args.only or s["username"].casefold() == args.only.casefold()]
    if not students:
        sys.exit("No student to check" + (f" named {args.only}." if args.only else ": students.json lists none."))
    for s in students:
        if s.get("site") not in ("lichess", "chesscom") or not s.get("username"):
            sys.exit(f"Each student needs a site, lichess or chesscom, and a username: {json.dumps(s)}")
        if s.get("focus") and s["focus"] not in FOCUS:
            sys.exit(f"{s['username']}'s focus is {s['focus']}; it's one of {', '.join(FOCUS)}, or none.")
    today = datetime.date.today().isoformat()
    checked_utc = datetime.datetime.now(datetime.timezone.utc).date().isoformat()
    rows = []
    for s in students:
        row, brief, history = check(s, args.root, today, args.since, args.max, args.cli, not args.no_notes)
        rows.append((row, brief, history))
        if brief is not None or row.get("note") == "no games":
            if brief is not None:
                home = args.root / s["username"]
                kept = [h for h in history if h["date"] != today]
                kept.append({"date": today, "since": row["since"], "games": row["games"], "score": row["score"], "rating": row["rating"],
                             "per_game": row["per_game"], "ids": row["ids"]})
                (home / "history.jsonl").write_text("".join(json.dumps(h) + "\n" for h in kept), encoding="utf-8")
            s["last_checked"] = checked_utc
    roster_path.write_text(json.dumps(roster, ensure_ascii=False, indent=1) + "\n", encoding="utf-8")
    path = digest(args.root, today, rows, students)
    out = [{k: v for k, v in row.items() if k in ("name", "games", "score", "rating", "note", "error", "missing_notes")} for row, _, _ in rows]
    print(json.dumps({"students": out, "digest": str(path.resolve())}, ensure_ascii=False))


if __name__ == "__main__":
    main()
```
