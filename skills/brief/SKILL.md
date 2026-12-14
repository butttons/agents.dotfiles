---
name: brief
description: Generate daily, weekly, or monthly work recaps in the Obsidian `Brief` vault directly from `tape` session history and local git commits. Use when the user asks for a daily/weekly/monthly brief, work recap, or timeline entry in Obsidian.
---

# Brief (tape -> Obsidian `Brief` vault)

Generates `daily/YYYY-MM-DD.md`, `weekly/YYYY-Www.md`, or `monthly/YYYY-MM.md` notes in the Obsidian `Brief` vault (`/Users/yash/Library/Mobile Documents/iCloud~md~obsidian/Documents/Brief/`) from `tape` across all harnesses (`pi`, `codex`, `kimi-code`, `opencode`, `antigravity`).

## Step 1: Gather structured session + commit data

Run the bundled script (runs `tape sync --local` automatically via `tape sql` unless `--no-sync` is passed):

```bash
# Daily (defaults to today in local timezone)
python3 ~/.agents/skills/brief/scripts/gather.py --daily 2026-12-09

# Weekly (ISO week)
python3 ~/.agents/skills/brief/scripts/gather.py --weekly 2026-W50

# Monthly
python3 ~/.agents/skills/brief/scripts/gather.py --monthly 2026-12
```

For any session whose summary needs more detail than `first_user` / `last_assistant`, drill in with:

```bash
tape get <short-id> --around 4 --no-sync
```

## Step 2: Match the `Brief` vault template exactly

Always check the existing note first (`obi read "daily/YYYY-MM-DD.md" --vault Brief` or check `output_path`) so you don't overwrite manual edits without confirming.

### Daily (`daily/YYYY-MM-DD.md`)

```markdown
---
type: daily
date: YYYY-MM-DD
projects:
  - project-a
  - project-b
sessions: 5
commits: 3
---

# Brief -- YYYY-MM-DD

| Project | Time | Summary |
| ------- | ---- | ------- |
| project-a | 1h 30m (75%) | Short one-line outcome |

## Summary

2-4 concise sentences covering what shipped, what was investigated, and any pivots.

## Projects

**project-a**: Concise paragraph of work done, key commits, and outcomes.

## Timeline

```timeline-labeled
[line-3, body-2]
date: HH:MM
title: project-a
content:
What happened in this block of work.
```

## Open Threads

Unfinished work, unpushed branches, or next actions left open.
```

### Weekly (`weekly/YYYY-Www.md`) and Monthly (`monthly/YYYY-MM.md`)

Same structure, except:
- Frontmatter uses `start: YYYY-MM-DD` and `end: YYYY-MM-DD` instead of `date`.
- Top table columns are `| Date | Project | Summary |`.
- Timeline block `date:` uses `Monday, 7 Dec, 2026` (`date_label` from `gather.py`).

## Conventions

- Merge adjacent micro-sessions on the same project into coherent timeline entries rather than emitting noisy 1-minute blocks.
- Keep summaries factual and grounded in `tape` transcripts + git commits — never invent work.
- Do not include raw secrets or tokens in Obsidian notes.
