# Changelog

## 0.3.5 (2026-12-29)

Safer reading of Git repositories, Excel files and JSON, tighter secret redaction, and checks that stay bound to what was allowed. Still a free beta:

- **Read-only Git tools do not run programs from repository settings (#18):** filters, text conversion, external diffs, the file monitor and hooks named by a repository are not started. Submodules are not entered for changed files, and `compare-branches` refuses a worktree snapshot when a checked-out submodule is not named in `.gitmodules` with its path. A file that uses its own merge driver is listed as not checked, instead of as a conflict. A filter whose name is not UTF-8 is switched off on macOS too, and so is a filter that is only in an included file, a conditional include, or the worktree config. An empty filter or merge subsection, such as `[filter ""]`, is refused instead of being used. Two sides are the same when their content is the same, even if the snapshot names differ. Two worktrees are not called the same when they have untracked files, unless both sides are the same worktree.
- **Secret redaction (#19):** short names such as `DB_PASS`, `PASS` and `MYSQL_PWD` lose their values, and so do more token kinds and the password in `curl -u` or `--user`. Training data and shared records keep no answer about a file that holds secrets, such as `.env`, a key file or `*.tfvars`.
- **Temporary files and pictures outside the project (#20, #22):** temporary files of `edit-many` and of setup get a name that cannot be guessed, and an existing file or link at that place is never opened or followed. `export-document` gives a picture outside the project the same refusal whether the picture is there or not.
- **Excel size limits (#21):** `read-table` refuses a workbook that unpacks too far: one part over 100 MB, all parts over 200 MB together, or a deflated part whose unpacked size is over 1 MB and that expands to more than 200 times its packed size. The 200 times guard catches a repetitive workbook that is small on disk and huge when unpacked. Small parts that pack very well, such as styles, are still read.
- **`compare-json` depth (#25):** a file nested more than 127 levels deep is refused, including each line of JSON Lines, instead of being compared.
- **`run-checks` stays bound to the allowed definitions (#23):** `checks on` keeps a hash of the check definitions. If those definitions change, or checks were allowed before the hash was kept, `run-checks` runs nothing and asks for `checks on` again. It also runs nothing when `only` leads deeper than 256 folders, or while a folder link in the project leads outside it. `only` inside `node_modules`, `.git` or `.gradle` is refused. `pnpm` and `yarn` get `--` before `only`, as `npm` does. The tool `dev_deck` is no longer marked read-only or idempotent, because `run_checks` can change files.
- **Release workflows (#24):** publishing checks that the built programs come from the commit being published, and the build writes `SHA256SUMS` of the five programs. The build records where the programs were built when the repository is public. Rust and npm are pinned to the versions used for 0.3.3.

## 0.3.3 (2026-12-28)

Clearer answers about data, safer tool choice, and cleaner training data. Still a free beta:

- **`query_data` & `read_table` group and sum from the question:** "sum of crates by harbour, in file order" now gives one sum per harbour, in the order the harbours first appear in the file. New `figures` input (`count`, `sum`, `average`, `lowest`, `highest`) shows only the figures asked for, and `sort: "file"` keeps the order of the file. Words of the question that cannot be read, such as a word of the file name that is also a value in the file, are named instead of quietly giving a total of every row.
- **`find_code` with missing folders:** when some folders given in `in` do not exist, the folders that do exist are still searched, and the answer is marked `(partial)` and names the missing ones.
- **Tool choice follows the inputs:** when an agent passes inputs such as `find` or `show`, the tool that takes them answers. `compare_json` refuses files that are not JSON, such as images and other binary files, instead of comparing them.
- **Training data hygiene:** with training on, runs in temporary folders and runs of agents named as tests are no longer kept by default. Answers about code keep ordinary names such as `refreshToken` or `/api/auth/reset-password` and remove only secret values.
- **Publishing:** the npm README check reads the top-level README, and the wait for npm is longer.

## 0.3.2 (2026-12-28)

Eight new tools, Markdown table support, updated documentation, and automated npm Trusted Publishing:

- **`compare_branches`:** compares two Git branches or worktrees for overlapping files, changed symbols, and likely merge conflicts without changing the working tree.
- **`env_map`:** maps environment variables across `.env*`, application code, Docker, Compose, and CI configs, reporting missing, unused, and drifting keys without printing any secret values.
- **`dead_code`:** finds unreferenced declarations in Kotlin and TypeScript/JavaScript, separating provably unused symbols from framework/DI entry points.
- **`route_map`:** maps server HTTP routes (Spring, Express, Fastify, Hono, Koa, NestJS, Next.js) against client calls (Fetch, Axios, ky, API wrappers) and flags mismatches and uncalled endpoints.
- **`db_relations`:** maps Prisma and SQL table schemas, foreign keys, delete cascades, and dependency cycles.
- **Markdown tables & `check_links`:** `read_table` (behind `query_data`) now parses GFM Markdown pipe tables with `--table <N|heading>`, filtering, sorting, grouping, and sums; `check_links` checks relative links and same-file or cross-file heading anchors.
- **`compare_translations`:** compares JSON and TypeScript/JavaScript locale files for missing keys, plural forms, placeholder mismatches (ICU, printf, interpolation), and unused or test-only keys.
- **`terraform_map`:** reads `.tf` and `.tf.json` files directly (no `terraform` binary or cloud access) for resource/module/variable inventory, dependency tracing, unused variables, and semantic environment diffs with strict `.tfvars`, sensitive-value, and URL secret redaction.
- **Documentation & packaging:** updated README and 37 npm keywords covering all 31 tools; all six packages publish directly to `latest` with top-level README verification on npmjs.com.

## 0.2.3 (2026-12-27)

- Dev Deck no longer gives an answer to a question that it cannot answer. A question about two branches, or about which tables a delete reaches, now gets "No tool for this". Questions about the changes of your branch and the map of a project are answered as before, and the answer ends with the words of the question that were not used, and with a branch that was not looked at.
- Markdown files (`.md`, `.markdown`, `.mdown`) are no longer read as tables. Dev Deck says so clearly. CSV, TSV and Excel work as before.
- The preview of an edit in many files, or of a new name everywhere, leaves out media and binary files over 4 MB. Large text files are named in one line at the end.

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
