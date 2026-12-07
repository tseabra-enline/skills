# Skills repository

Authoring conventions for the `SKILL.md` and `reference/*.md` files here.

## Installing

Run `./install` after adding a skill. Skills are symlinked, so edits here are
live immediately.

## Markdown line length

Hard-wrap prose at sentence-natural breaks, ~80 char soft target, 100 char hard
cap. Skip code blocks, tables, URLs, YAML frontmatter, and long inline
identifiers; those exceed the cap on their own line. This is a loose target, not
a linted rule yet; don't reflow a whole file just to shave a few columns.

## Prose style

Don't use em-dashes (`—`). Rewrite with a comma, semicolon, colon, parentheses,
or two sentences instead.

## Last checked against

Recheck a skill when these move on, then update its line.

- `close-session`: Claude Code 2.1.358, Rex 1.0.1
- `testing-with-pytest`: pytest 9.2.0, pytest-asyncio 1.5.0
- `promoting-memory`, `reviewing-claude-skills`: Claude Code 2.1.355
