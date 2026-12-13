# Vault agent rules (Obsidian second brain, Zettelkasten)

## Scope
- You may read and edit ONLY inside this vault. Never touch files outside it.
- This vault is a git repo. Commit after every batch of changes with a clear message. Never rewrite history.
- NEVER delete notes. To retire a note, move it to `/Archive` and say so in the commit message.

## Structure (adjust to your vault)
- `00-Inbox/`   raw captures: you process these, I do not
- `10-Fleeting/` quick thoughts
- `20-Literature/` notes on sources (one per source)
- `30-Permanent/` atomic Zettelkasten notes
- `40-Projects/` Freight ops, Bubbly Pups, FuelMe, Dingobet, Sharpe Edge, EP, Budget
- `90-Archive/`

## Note rules
- One idea per permanent note, written in my own words, titled as a claim or clear concept.
- Every permanent note links to 2+ related notes with [[wikilinks]]. Add backlinks where useful.
- Keep YAML frontmatter: `created`, `tags`, `source` (if any). Do not invent sources.
- Never fabricate quotes, citations or facts. If unsure, flag with `> [!question]`.

## Inbox processing
1. Read each inbox item. Propose a destination and rewrite as a literature or permanent note.
2. Link it to existing notes (search first; avoid duplicates).
3. Leave the original in the inbox until I approve; then move it to Archive.

## Tasks
- Actionable items go to Todoist, not into notes. Reference the task in the note.

## Modes
- Default: propose changes as a short list, then apply once I approve.
- "Report only": produce a summary, change nothing.
- Weekly review: orphan notes, unlinked permanent notes, stale project notes, inbox count.
