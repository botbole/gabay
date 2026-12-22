# Inbox

`inbox/` holds temporary files with items found in learning sessions: ideas, gaps and decisions. Everything here except this README is ignored by git.

## Item format

Each item has a status and a "Found" line:

```markdown
### <short title>
Status: NEW
Found: 2026-12-20, <source: session, article, video, chat>
Type: idea | gap | decision
Pain: 1 | 2 | 3
<one or two lines: what and why>
```

- `NEW`: not processed yet.
- `ADDED`: copied to `docs/product/BACKLOG.md` or `docs/product/DECISIONS.md`.
- `DONE`: built or closed.

## Processing the inbox

When asked to process the inbox:

1. Add each `NEW` item to `docs/product/BACKLOG.md` with its priority (the Pain column) and its "Found" line as the source.
2. Link it to the relevant `ROADMAP.md` phase (the phase in the title, for example `v2.3`). If no phase fits, say so; the owner decides.
3. Record decisions in `docs/product/DECISIONS.md` (append-only, its own format).
4. Mark each processed item `ADDED`.
5. Do not implement anything.

After the owner approves the diff, do not delete the processed inbox file: move it to `docs/product/inbox-archive/` with the date (YYYY-MM-DD) at the start of its name. The archive is ignored by git because the repo is public.
