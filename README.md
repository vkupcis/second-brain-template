# Second Brain Template

A clean, minimal starter for a personal or team knowledge base using the **PARA method**
(Projects, Areas, Resources, Archive). Plain Markdown files in a Git repo. Works with any
editor, and with an AI assistant such as Claude Code if you want one.

## Use it

1. Click **Use this template** on GitHub (or clone the repo and delete `.git`).
2. Open the folder in your editor.
3. Capture things into `inbox/braindump.md`. Organize them when you have a few minutes.

## Structure

```
inbox/        Capture zone. Unsorted notes and files.
  braindump.md
projects/     Active work with a defined end state.
areas/        Ongoing responsibilities with no end date.
resources/    Reference material and topics of interest.
archive/      Finished or dormant items.
```

Each folder has a `README.md` that acts as its index. Keep those indexes up to date and
you can always find things by starting at the top.

## Where does a note go?

| It is... | Put it in |
|---|---|
| Actionable, with a finish line | `projects/<name>/` |
| An ongoing responsibility (health, finance, a team, a client base) | `areas/<name>/` |
| Useful to know, no commitment | `resources/` |
| Done or no longer active | `archive/` |
| Not sure yet | leave it in `inbox/` |

## Conventions

- Filenames: `kebab-case.md`, lowercase, no spaces.
- Dates: `YYYY-MM-DD`.
- Optional frontmatter on new notes:

```yaml
---
created: YYYY-MM-DD
status: active | paused | complete | archived
tags: []
---
```

## Works with

It is just a folder of Markdown files, so use whatever you like:

- **Just starting, solo:** [Obsidian](https://obsidian.md) (free for personal use). Open the folder as a vault. Keep it in iCloud or Google Drive if you do not want Git.
- **Developers:** VS Code, Cursor, Zed or any editor, plus Git.
- **Teams and organizations:** GitHub or GitLab with pull requests. Everyone picks their own editor. A shared drive works too, but has no change history or review.
- **With an AI assistant:** Claude Code reads `CLAUDE.md` automatically. For other tools, paste its contents into the project instructions or rename it to `AGENTS.md`.

## Using an AI assistant (optional)

`CLAUDE.md` describes the structure and rules so an assistant can maintain the brain with
you. It has no custom commands or integrations. Edit it freely to fit how you work. Other
tools can read it as a plain instructions file.

## For teams

Treat the repo like any other: one person or group per area, review changes through pull
requests, and keep private material in a private repo.
