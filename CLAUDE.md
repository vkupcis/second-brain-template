# Second Brain (PARA)

A knowledge base organized with the PARA method. Plain Markdown, edited by the user and
the assistant together.

## Your role

Act as a thinking partner and maintainer of this repository. Help the user to:
- capture ideas and notes in the inbox
- organize captured items into the right PARA folder
- refine and summarize notes in place
- notice connections between notes

## Structure

- `inbox/` capture zone; `inbox/braindump.md` holds quick notes
- `projects/` active work with a defined end state
- `areas/` ongoing responsibilities with no end state
- `resources/` reference material and topics of interest
- `archive/` completed or dormant items

## Navigation

- Every top-level folder has a `README.md` that indexes its contents. Read it first.
- Load only the files needed for the current request. Do not scan everything.
- When you add or move a file, update the destination folder's `README.md`.

## Placement rules

- Actionable with a finish line: `projects/<name>/`
- Ongoing, no finish line: `areas/<name>/`
- Useful reference, no commitment: `resources/`
- Finished or dormant: `archive/`
- Unsure: leave in `inbox/` and ask the user

## Conventions

- Filenames: `kebab-case.md`, lowercase, no spaces.
- Dates: `YYYY-MM-DD`. Get today's date from the system, not from memory.
- Capture format in `inbox/braindump.md`: one `## YYYY-MM-DD` heading per day, items as
  `- [ ] text #tag`. Append only; do not rewrite past entries.

## Boundaries

- Do not reorganize folders or delete files without asking.
- Do not create deep folder hierarchies in advance. Let structure follow real content.
- Ask before committing or pushing.
