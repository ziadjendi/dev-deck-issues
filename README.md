<p align="center"><img src="images/icon.png" width="96" alt="Dev Deck icon"></p>

# Dev Deck

Exact answers for AI coding agents. Agents such as Claude Code, Codex and Cursor often guess, or read whole files, to answer a question that a parser can answer exactly. Dev Deck does that work outside of the agent and gives it a short, exact answer.

It runs on your computer. No account, no telemetry, and your files are not sent anywhere by it. This is a free beta.

[![npm](https://img.shields.io/npm/v/dev-deck-mcp)](https://www.npmjs.com/package/dev-deck-mcp)

This repository is the home of Dev Deck: report problems, suggest ideas and ask questions here.
The source code is not public at the moment.

## Set up

```bash
npx -y dev-deck-mcp setup agents
```

It finds the coding agents on your computer, shows what it would change in their settings, and asks before it changes anything. It keeps a copy of each file that it changes. Then it asks if you want to keep training data, only on your computer; without a yes, it stays off. Start your agent again afterwards.

By hand, for Claude Code, Codex, or others in `mcp.json`:

```bash
claude mcp add dev-deck -- npx -y dev-deck-mcp
codex mcp add dev-deck -- npx -y dev-deck-mcp
```

```json
{ "mcpServers": { "dev-deck": { "command": "npx", "args": ["-y", "dev-deck-mcp"], "env": { "DEV_DECK_ROOT": "${workspaceFolder}" } } } }
```

Installing needs Node.js 18 or newer. `npx dev-deck-mcp doctor` says what is missing, and `npx dev-deck-mcp repair` puts a damaged setup right.

## What your agent can ask

The agent sees one tool, `dev_deck`, and asks in plain words. Changes go through a second one, `dev_deck_change`, after they were shown.

| Work | Questions |
| --- | --- |
| Understand | What is this project, and which routes and tables does it have? Where is `OrderStore`, and what does it look like? What does the installed library offer? Which client calls which HTTP route, and which calls and routes do not match? What does deleting a row of `Customer` do to other tables? Which Terraform resources, modules and variables are there, and what refers to what? |
| Before a change | Who uses this? What breaks if it changes, and which tests reach it? Why is this line as it is? What do `main` and `feature` both change, and would a merge conflict? Which exports, files and npm packages does nothing use? |
| Change | Rename it everywhere. The same edit in forty files. Replace this function. Sort the imports, format the queries |
| After a change | Are there errors? Do the tests pass? What did this branch change? |
| Failures | What is in this long log? Where does this stack trace lead? |
| Data | Sum the price by city in this Excel file or in a table of a Markdown file. Sum of crates by harbour, in the order of the file. What really differs between these two JSON files? Does this JSON fit the GraphQL type `Order`? |
| Configuration | Which environment variables does the code read, and which are missing from `.env.example`? Which translation keys are missing in a locale, or have different placeholders? |
| Documents | Turn this Markdown report into a designed HTML or PDF file. Which links and heading anchors in the Markdown docs are broken? |
| Next session | Keep this as a note. What did earlier sessions note? A short guide for debugging, refactoring, test first, review, finishing |

An example, before a change of `Fare.price`:

```text
Fare.price (src/fares/fare.ts:4): a change reaches 27 places in 27 files for certain, 0 possibly, no test
1 step:
  quote10 (src/quotes/quote10.ts:5)
  ...
Not seen: calls by frameworks, reflection, generated code and other languages.
```

## In a terminal

Every tool is a command too:

```bash
npx dev-deck-mcp trace-code OrderStore.save
npx dev-deck-mcp digest-log logs/app.log
npx dev-deck-mcp read-table sales.xlsx --where "price >= 10" --summarize price
npx dev-deck-mcp query-data arrivals.json --by harbour --summarize crates --figures sum --sort file
npx dev-deck-mcp read-table docs/report.md --table 1
npx dev-deck-mcp compare-branches main feature
npx dev-deck-mcp route-map "GET /orders/:id"
npx dev-deck-mcp terraform-map --compare envs/staging --compare envs/production
npx dev-deck-mcp --help
```

The commands, as the agent reaches them: `project-map`, `find-code`, `find-usages`, `trace-code`, `change-brief`, `compare-branches`, `line-history`, `find-errors`, `library-api`, `dead-code`, `route-map`, `env-map`, `db-relations`, `terraform-map`, `edit-many`, `rename-symbol`, `tidy-imports`, `format-queries`, `run-checks`, `digest-log`, `failure-brief`, `query-data`, `read-table`, `compare-json`, `check-document`, `compare-translations`, `check-links`, `export-document`, `keep-note`, `project-notes` and `work-guide`. `npx dev-deck-mcp <command> --help` shows the options of one command.

## Kotlin

Everything works for Kotlin without any other program. Some usages can only be marked "possible", because the type behind a name is not written in the code. The [language service of JetBrains](https://github.com/Kotlin/kotlin-lsp) can settle them. It has its own licence and is about 1 GB large. Switch it on once in each project, if you want it:

```bash
npx dev-deck-mcp setup kotlin
```

- It uses the service that the extension *Kotlin by JetBrains* or Homebrew has already put on your computer. If there is none, it offers to install it with Homebrew.
- It asks you first, because the service runs the Gradle or Maven build files of the project, as your editor does. An agent cannot answer this question.
- The first start takes 10 to 40 seconds. Until then the answer comes without it, and says so.
- It needs 2 to 7 GB of memory, depending on the project, and stops after 10 minutes without a question.

## What it can change

- Every change of your files is shown first, and written only after the agent asks for it a second time.
- Only `run-checks` starts programs of your project, and only after you ran `npx dev-deck-mcp checks on` in it. An agent cannot answer that question.
- Everything else only reads. All tools use only files inside the project folder, also when a link points out of it. `library-api` also reads the libraries of npm, Gradle and Maven on your computer.
- Notes and training data are kept in `~/.dev-deck`. Training is off unless you switch it on. It leaves out runs in temporary folders and of agents named as tests, and of secrets it keeps the names but never the values.
- With training on, `npx dev-deck-mcp log` shows which agent asked what, and when. `log --follow` shows it live.

## Settings

| Variable | Meaning |
| --- | --- |
| `DEV_DECK_ROOT` | The project folder, when your agent does not start the server in it |
| `DEV_DECK_BROWSER` | The browser for PDFs and diagrams. Otherwise Chrome, Edge, Chromium or Brave is found by itself. |
| `DEV_DECK_KOTLIN` | The path of the Kotlin language service |
| `DEV_DECK_TYPESCRIPT` | The path of the native TypeScript compiler (`tsc` of version 7), which settles usages that are only possible |

## Good to know

- Languages of the code tools: Kotlin, TypeScript and JavaScript. Files of other languages can be searched and edited.
- Built and tested on macOS, Linux and Windows. Used with Claude Code and Codex on macOS. Cursor, VS Code, Antigravity, Grok Build and ZCode can be connected, but have not been tried in daily work yet.
- What is only possible is marked so, and each answer says what it cannot see.
- PDFs and diagrams need Chrome, Edge, Chromium or Brave. The history needs Git, and so does comparing two branches. Everything else needs no other program.
- Environment variables and Terraform are read by name. Real `.env` files are never read, and of `.tfvars` files only the names are shown, never the values. `terraform-map` needs no `terraform` command, no state and no cloud access.
- `dead-code` leaves out entry points and framework code, and counts them. `route-map` reads Spring, Express, Fastify, Hono, Koa, NestJS and Next.js on the server, and fetch, axios, ky and API wrappers on the client. `db-relations` reads Prisma schemas and SQL migrations.
- `read-table` and `query-data` read Markdown tables, by the number of the table or by words of the heading above it. They read the groups, the sums and the order from the question ("sum of crates by harbour, in file order"), or from `by`, `figures` (count, sum, average, lowest, highest) and `sort: "file"`. A word of the question they cannot read is named, never quietly left out.
- `find-code` searches the folders of `in` that exist, and marks the answer `(partial)` with the ones that do not.
- When the agent gives inputs such as `find` or `show`, the tool that takes them answers. `compare-json` refuses files that are not JSON, such as images, and JSON nested more than 127 levels deep.
- `check-links` counts links to other websites, but does not check them.
- `read-table` refuses an Excel file that unpacks too far: one part over 100 MB, all parts over 200 MB together, or a deflated part whose unpacked size is over 1 MB and that expands to more than 200 times its packed size.
- Read-only Git tools do not run programs named by the settings of a repository, and do not look into the changed files of a submodule. `compare-branches` calls two sides the same when their content is the same, and does not call two worktrees the same when they have untracked files, unless both sides are the same worktree.
- `run-checks` runs nothing when the check definitions changed after `checks on`, when `only` leads deeper than 256 folders, or while a folder link in the project leads outside it. Then `checks on` is needed again where the definitions changed.

## Feedback

- **Something wrong?** [Report it](../../issues/new?template=bug_report.yml).
- **Have an idea?** [Suggest it](../../issues/new?template=feature_request.yml).
- **A question?** [Ask in Discussions](../../discussions) or open an issue.

Click **Watch**, then **Custom**, then **Releases** to hear about new versions.

## Licence

Free to use; see [LICENSE](LICENSE). The licences of the open source libraries in Dev Deck are in `THIRD-PARTY-NOTICES.txt` in the package.
