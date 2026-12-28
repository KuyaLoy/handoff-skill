# Updating the handoff files

Read before you write `handoff.md` or `ai-handoff-summary.md` (SKILL.md says when). SKILL.md's anti-hallucination rules
apply to every line.

## Updating

**At a milestone** (plan approved, done, deployed, blocked) **and before ending every session:**
1. Update `handoff.md`: all six sections true to the current state; new Changes Made and Failed Attempts entries dated.
2. Rewrite `ai-handoff-summary.md` from it with the template below. Exactly one Next action.
3. Run `scripts/record-stop.sh` (below; each `.sh` in `scripts/` has a `.py` twin, same options and output, for
   Python without sh) with the same Last change and Next action: it adds the EOD line and board row and runs
   the checker. Or only the checker: `sh <skill folder>/scripts/check-summary.sh ai-handoff-summary.md` from the
   project root. Fix every FAIL line; look at each WARN. Check that the status matches handoff.md.

**Between milestones, no handoff writes**: a step finished, a short pause or a message left for the user needs no
entry. In a Command Center project (one chat per task), board.md is the live state, so a task's progress goes on
its board row, not into the handoff files. Run `record-stop.sh` only when a stop must keep a line: a finished item
for the day's EOD log, a coordinator's board row, or a pause where the chat may end before the next milestone. It adds
the dated handoff.md entry, refreshes only the summary's Updated, Last change and Next action lines (the Now line,
Waiting on and Status when they change), and runs the checker:
```
sh <skill folder>/scripts/record-stop.sh --last "<one line>" --next "<one step>" [--now "<phase>"] [--waiting "<who>"]
  [--status PAUSED] [--eod "<task> <title>: <what> [verified: how]"] [--task <ID> --set "Phase=<value>"]
```
It prints one line. On a FAIL it writes nothing: fix the cause (a summary that fails the checker needs the full
rewrite above), then run it again. `--task <ID> --row "| ... |"` replaces the task's board row or adds it.

**No shell** (e.g. a chat without code execution): make the same edits by hand, then check the summary by hand: at
most 60 lines, 12 facts and 10 paths; exactly one Next action; no line over 160 characters; every fact tagged; every
path exists; the template headings.

Then tell the user in one line that the files are updated. Don't paste their content into the chat.

**One writer.** When a coordinator chat owns the root files, other chats don't edit them (SKILL.md > Updating). Same
files and template everywhere, also when another skill creates them; extra sections are fine, the six sections stay.

## Very large handoff.md

When handoff.md passes 100 KB (the checker warns), move into `handoff-archive.md` next to it, word for word and newest
first: Changes Made entries older than 14 days, Failed Attempts that no longer apply, and the board rows of finished
tasks (DONE or ARCHIVED) into a `## Task chats (archived)` table. Leave one line in each of those sections: "Older
entries: handoff-archive.md (moved YYYY-MM-DD)". The archive gets the same protection as the other files. Read it only
for old history; looking for a task ID, search both files.

## Before a compact, reset or switch to another AI

Before the user compacts, clears or resets the chat, or moves the work to another AI or tool: update both files
(full rewrite), then give a short resume prompt in one code block, for any AI tool, with no secrets and nothing the
files don't back up:
```
Continue <project> in <path>. Read ai-handoff-summary.md first; open handoff.md only for history.
Next action: <one step>. Rules: <the hard rules, e.g. no live changes before my go>.
```

## ai-handoff-summary.md template

```markdown
# AI handoff summary: <project>
Updated: <YYYY-MM-DD HH:MM timezone> | By: <AI or tool, and chat or task name if known>
Last change: <one line>
Status: ACTIVE | PAUSED (by user) | BLOCKED | DONE

## Now
- <phase or sprint, and what is in progress>
- Waiting on: <user decisions or actions, or "nothing">

## Next action
- <one step, and the file or command it starts from>

## Verified facts
- <fact> [verified YYYY-MM-DD: how]
- <fact> [unverified: source, check before use]

## Key paths
- <path>: <what it is>

## Rules for this project
- <the user's rules and hard lessons, e.g. "no code changes in this phase", "never type credentials">

## Open questions
- <question> (who decides, by when)

## Where to look in handoff.md
- <topic>: handoff.md > <section>
```

Limits: 60 lines, 12 facts, 10 paths, one Next action, lines of at most 160 characters (the checker tests them all).
Drop anything resolved; history belongs in handoff.md.
