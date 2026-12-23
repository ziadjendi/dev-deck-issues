<p align="center"><img src="images/icon.png" width="96" alt="Dev Deck icon"></p>

# Dev Deck

Exact answers for AI coding agents. Agents such as Claude Code, Codex and Cursor often guess, or read whole files, to answer a question that a compiler or a parser can answer exactly. Dev Deck gives them seven small tools for that.

It runs on your computer. No account, no telemetry, and your files are not sent anywhere by it.

[![npm](https://img.shields.io/npm/v/dev-deck-mcp)](https://www.npmjs.com/package/dev-deck-mcp)

This repository is the home of Dev Deck: report problems, suggest ideas and ask questions here.
The source code is not public at the moment.

## Set up

Claude Code:

```bash
claude mcp add dev-deck -- npx -y dev-deck-mcp
```

Codex:

```bash
codex mcp add dev-deck -- npx -y dev-deck-mcp
```

Cursor and others, in `mcp.json`:

```json
{ "mcpServers": { "dev-deck": { "command": "npx", "args": ["-y", "dev-deck-mcp"], "env": { "DEV_DECK_ROOT": "${workspaceFolder}" } } } }
```

It needs Node.js 20 or newer.

## The tools

| Tool | What you or your agent can ask |
| --- | --- |
| `check_document` | Does this JSON fit the GraphQL type `Order`? What is missing or wrong, and in which line? |
| `compare_json` | What really differs between these two files, apart from `updatedAt`? |
| `read_table` | Which rows of this Excel or CSV file have a price of 10 or more? What is their sum? |
| `find_usages` | Who calls this function, and which classes implement this interface? Only tests? |
| `tidy_imports` | Remove the unused imports of these files, and sort the rest |
| `format_queries` | Format the SQL, GraphQL and MongoDB queries inside this code |
| `export_document` | Turn this Markdown report into a designed HTML or PDF file, with diagrams |

An example. Your agent asks `check_document` with `order.json`:

```text
order.json does not fit Order (the most similar type): 3 errors
- Customer.email is missing, String! expected: customer (line 4)
- Line.amount is text, Int expected: lines[1].amount (line 14)
- Order.total is text, Float expected: total (line 17)
```

Agents choose their tools themselves. A line in your `AGENTS.md` or `CLAUDE.md` helps:

```text
Before you rename, change or delete a function or class, ask find_usages of dev-deck. Check JSON against the schema with check_document.
```

## In a terminal

Every tool is a command too:

```bash
npx dev-deck-mcp check-document order.json --type Order
npx dev-deck-mcp read-table sales.xlsx --where "price >= 10" --summarize price
npx dev-deck-mcp find-usages OrderService
npx dev-deck-mcp --help
```

## Kotlin

`find_usages`, and unused imports, need to understand your project. For TypeScript and JavaScript everything is included. For Kotlin, Dev Deck uses the [language service of JetBrains](https://github.com/Kotlin/kotlin-lsp), which has its own licence and is about 1 GB large. Switch it on once in each project:

```bash
npx dev-deck-mcp setup kotlin
```

- It uses the service that the extension *Kotlin by JetBrains* or Homebrew has already put on your computer. If there is none, it offers to install it with Homebrew.
- It asks you first, because the service runs the Gradle or Maven build files of the project, as your editor does. An agent cannot answer this question.
- The first start takes 10 to 40 seconds. Until then the answer is "still loading", never "no usages".
- It needs 2 to 7 GB of memory, depending on the project, and stops after 10 minutes without a question.

## What it can change

- `tidy_imports` and `format_queries` show their change first, and write only with `apply`.
- `export_document` writes one new file, and replaces one only when asked to.
- Everything else only reads. All tools use only files inside the project folder, also when a link points out of it.

## Settings

| Variable | Meaning |
| --- | --- |
| `DEV_DECK_ROOT` | The project folder, when your agent does not start the server in it |
| `DEV_DECK_BROWSER` | The browser for PDFs and diagrams. Otherwise Chrome, Edge, Chromium or Brave is found by itself. |
| `DEV_DECK_KOTLIN` | The path of the Kotlin language service |

## Good to know

- Tested on macOS, Linux and Windows. Used with Claude Code on macOS; Codex and Cursor have not been tested yet. Kotlin usages have been tested on macOS only.
- `find_usages` helps most when several things share a name. For a unique name a text search is as good.
- Java usages are not included.
- PDFs and diagrams need one of the browsers above. HTML works without one.
- If a project has its own import sorter, such as an ESLint rule, `tidy_imports` leaves TypeScript imports to it.

The tools share their code with my extensions for VS Code and Cursor: File Deck, Import Tidy, Query Lens, Usages Lens and Markdown Press.

## Feedback

- **Something wrong?** [Report it](../../issues/new?template=bug_report.yml).
- **Have an idea?** [Suggest it](../../issues/new?template=feature_request.yml).
- **A question?** [Ask in Discussions](../../discussions) or open an issue.

Click **Watch**, then **Custom**, then **Releases** to hear about new versions.

## Licence

Free to use; see [LICENSE](LICENSE). The licences of the open source libraries in Dev Deck are in `THIRD-PARTY-NOTICES.txt` in the package.
