# Changelog

## 0.2.2 (2026-12-25)

- New: `dev-deck-mcp log` shows which agent asked what, and when. `log --follow` shows new calls as they come, and `log cursor` only those of one agent. It also shows an agent that connected and never asked, and tools that a program ran as a command.
- It reads the training data, so it needs `train on`, and works only for a person at a terminal. For this, training mode now also keeps the time when an agent connects, and the name of a tool that a program runs as a command. Neither goes into an exported file.

## 0.2.1 (2026-12-25)

Free beta. Dev Deck is now one program in Rust, and shows the agent one tool instead of seven: the agent asks in plain words, and Dev Deck picks what answers it. The commands of 0.1.0 work as before.

- **Code:** find code by names or texts, who uses it and what a change reaches (`trace-code`), what a branch changed (`change-brief`), errors without a build (`find-errors`), a map of an unknown project (`project-map`).
- **Changes:** the same or different edits in many places, one declaration by its name, a new name in the whole project. Each is shown first, and new errors are named after it.
- **Failures:** long logs in short (`digest-log`), where a stack trace leads (`failure-brief`), why a line is as it is (`line-history`), what an installed library offers (`library-api`).
- **Work:** tests, build and lint of the project (`run-checks`, off until you allow it), notes for later sessions, five short guides.
- **Data:** `query-data` for JSON, JSON Lines, CSV and Excel.
- **Setup:** `setup agents` connects the coding agents of your computer after one yes, `doctor` says what is missing, `repair` puts it right.
- Training mode, off unless you switch it on: requests and ratings are kept on your computer, and never sent.
- Kotlin works without a language service. Node.js is needed only to install.

## 0.1.0 (2026-12-23)

First release: `check_document`, `compare_json`, `read_table`, `tidy_imports`, `format_queries`, `find_usages` and `export_document`, for agents and in a terminal.
