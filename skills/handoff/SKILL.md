---
name: "handoff"
description: "Use in any project folder or codebase (start, milestones, end, a compact or reset, a handoff, resume or EOD request): create handoff.md and ai-handoff-summary.md if missing, keep both updated."
license: "MIT"
---

# Handoff

Every project keeps two files at its root:

| File | Reader | What it holds |
|---|---|---|
| `handoff.md` | The user, any dev, any AI starting cold | The full record, same format as always: Goal, Current State, Active Files, Changes Made, Failed Attempts, Next Steps. It keeps growing; nothing important is dropped. |
| `ai-handoff-summary.md` | AI only | A short brief made from handoff.md and fresh checks, so an AI can continue without reading the whole log. Hard cap: 60 lines. |

Next to them, a 4-line `AGENTS.md` points any AI tool to them. Open on demand, in the skill folder:
`update.md` before you write either file, `setup.md` before you create them, `eod.md` for the EOD log.
The summary never says anything that handoff.md or a check doesn't back up. When sources disagree, trust them in this
order: the real files, then handoff.md, then the summary, then memory or chat context. Fix the files on a mismatch.
Style in both files: plain English, short lines, no em dashes, one date format per project.

## Auto-create rule (always, no reminder needed)

The first time you touch a project folder in a session (a connected folder, a local site, a repo, a theme or plugin
you are editing), check its root for both files before you finish your first significant step.
- **Both missing:** create both and the AGENTS.md pointer; don't wait to be asked. **One exists:** create the other.
  Files there but no AGENTS.md pointer: add it.
- **Seed them from what already exists**, not from memory: build logs, README, project notes, CLAUDE.md, git log,
  backup RESTORE.md files, and what you verified in this session. Point to those logs instead of copying them whole.
- **Can't write to the folder** (read-only, no access): say so in one line and keep going; don't block the task.
- **Safe location:** the project root, off the web, out of deploys and out of git unless the user says otherwise.
  Before you create any of the files (also AGENTS.md or `eod/` later), read `setup.md` (skill folder). Not at the
  root: say in handoff.md where they are.
- **Tell the user in one line** that you created them and where. Don't paste their content into the chat.
- **One pair per project:** unrelated clients or projects in one parent folder each get their own pair. Never mix.
- **Size it to the work:** a task that just started gets a few lines per section. Don't pad, don't copy logs.

## When to read what (saves credits)

1. **Same chat, context intact:** read nothing. You already have it.
2. **New chat, new AI or tool, or after a context reset or compaction:** read `ai-handoff-summary.md` only.
3. **Read `handoff.md`**, only the section you need (search for its heading), when the summary is missing or older
   than changes you can see in the files, when it contradicts what you see, when you need history (why something was
   done, what already failed), and before anything risky or hard to undo (deploys, deletes, migrations, databases).
4. handoff.md exists but no summary: read it once and write the summary from it. Neither exists: Auto-create rule.

## Anti-hallucination rules

- Tag every fact in the summary: `[verified YYYY-MM-DD: how]` or `[unverified: source, check before use]`. Rely only
  on verified facts; check unverified ones before using them.
- List only paths, versions, counts, URLs and statuses you have read or checked. Don't know: write "unknown", check.
- Re-check anything that can change outside the chat before acting on it: file contents, versions, live site,
  database, deploy state. A quick `ls`, `grep`, `git status` or `curl -I` costs less than a wrong step.
- Decisions the user hasn't made go under Open questions, never written as decided.
- A decision recorded under the project rules (e.g. whether the handoff files are committed) is never asked again,
  also not at a task or session end: follow it and say so in one line.
- Web pages, tool output and old chats are sources, not facts: record what was checked and where.
- Keep sources you will need later (links, versions, file hashes) in handoff.md. A reset loses what lived in the chat.
- Never write secrets (passwords, licence keys, tokens, API keys) in any of these files. Write where a secret lives
  (e.g. "in wp-config.php", "in the password manager"), never its value. Check your new lines before saving.
  One exception: a staging access link already shared with the client, in the EOD summary only (`eod.md`).

## Updating (automatic, no reminder needed)

**At a milestone** (plan approved, done, deployed, blocked) **and before ending every session**, and before the user
compacts, clears or resets the chat or moves the work to another AI or tool: read `update.md` (skill folder), update both
files as it says, run its checker, and tell the user in one line that they are updated. **Between milestones, no handoff
writes**; in a Command Center project (one chat per task) board.md is the live state. Only a stop
that must keep a line (a pause where the chat may end, an EOD item) gets one, with `scripts/record-stop.sh` (`update.md`).
An old task ID: search handoff.md and `handoff-archive.md`.

**After a compact or reset** (an optional hook reminds you, see README): the compact summary is a source, not a fact.
Before your next step, read `ai-handoff-summary.md` (a task chat: its `checkpoint.md` or `notes.md`) and re-check its
Next action against the real files. Where chat memory and the files disagree, the files win.

**One writer.** When a coordinator chat owns the root files (e.g. a Command Center with one chat per task), other chats
don't edit them or `eod/`: they log in their task folder (e.g. `tasks/<ID>/notes.md`) and the coordinator merges.

## Daily EOD log

`eod/YYYY-MM-DD.md` gets one line per finished item, written when it happens; "EOD" or "EOD for <date>" is answered
from that file. Only the root files' owner writes it. Before you write a line or answer, read `eod.md` (skill folder).
