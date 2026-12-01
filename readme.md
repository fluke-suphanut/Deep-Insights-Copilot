# Deep Insights Copilot

> A Streamlit app for analysts and developers that answers natural-language questions from a PostgreSQL database and a folder of Markdown documents.

## Overview

Deep Insights Copilot is a Streamlit app that answers natural-language questions from a PostgreSQL database and a folder of Markdown documents. A router sends each question to one of three tools: SQL, a KPI query, or retrieval-augmented generation (RAG) over the documents. A local Llama 3 8B model runs through Ollama.

## Objectives

The goal is a copilot that answers questions from two kinds of data, structured SQL tables and text documents, in natural language. A guardrail keeps destructive SQL out.

## Key Features

- **Ask Copilot tab.** You type a question. The router picks one of three tools and the app shows the result.
- **Tool routing.** `router.py` checks the question for keywords first:
  - Patch, release, version, and documentation words go to `kb.search`.
  - Words such as "root cause", "trend", "top", "count", and "kpi" go to `kpi.top_root_causes`.
  - SQL words such as "select", "from", "query", and "group by" go to `sql.query`.
  - If no keyword matches, the app asks the local Llama 3 8B model to pick a tool. If that fails, it uses `kb.search`.
- **`sql.query`.** If the question starts with `SELECT`, the app runs it as is. If not, Llama 3 converts the question into one SELECT statement on the `customers`, `tickets`, or `products` table. A check rejects SQL that does not start with SELECT, uses JOIN or UNION, contains a semicolon or a comment, or reads an unknown table. When the check fails, the app answers with `kb.search` instead.
- **`kpi.top_root_causes`.** Counts open tickets by category and shows the top 5.
- **`kb.search`.** Retrieval-augmented generation (RAG) over the Markdown files in `knowledge_base/`. It retrieves 4 chunks from a Chroma vector database, asks Llama 3 for an answer, and lists the source files.
- **Explain Mode.** A toggle, on by default, shows one line on why the app chose the tool. It uses keyword rules, or asks Llama 3 when no rule matches.
- **SQL Playground tab.** Runs the SQL you type, after the guardrail check.
- **Knowledge Upload tab.** Saves uploaded `.md` files to `knowledge_base/`. A **Rebuild Vector DB** button rebuilds the index.
- **Automatic index rebuild.** On start, the app rebuilds `chroma_db/` if any Markdown file in `knowledge_base/` is newer than the index folder.
- **Sidebar.** Lists the three tools and has a **Clear KB Cache** button.

### Tools

| Tool | What it does | Example question |
| --- | --- | --- |
| `sql.query` | Runs one SELECT statement | "Show open tickets by product" |
| `kpi.top_root_causes` | Counts open tickets by category, top 5 | "Top 5 root causes of product issues" |
| `kb.search` | Answers from the Markdown knowledge base | "What are the known issues in version 1.2?" |

The sidebar calls these "MCP tools". They are plain Python functions in `app.py`. The project does not use the Model Context Protocol.

## Architecture

| Part | File | Role |
| --- | --- | --- |
| UI and tools | `app.py` | Streamlit tabs, the three tools, NL-to-SQL, Explain Mode |
| Router | `router.py` | Keyword rules, then Llama 3 as a fallback |
| Guardrail | `guardrail.py` | SQL blocklist and `safe_execute()` |
| Index builder | `build_vector_db.py` | Builds `chroma_db/` from `knowledge_base/*.md` |
| Database | PostgreSQL (`init.sql`) | `customers`, `products`, `tickets` tables |
| Vector store | `chroma_db/` | Chroma collection `kb_docs` |
| LLM | Ollama | Runs `llama3:8b` locally |

`build_vector_db.py` splits the documents into chunks of 800 characters with 120 characters of overlap.

## System Workflow

Each question in the **Ask Copilot** tab follows this flow:

```text
question
  -> router.py: keyword rules, else Llama 3 picks a tool, else kb.search
  -> sql.query:           SELECT as is, or Llama 3 writes one SELECT
                          -> SQL check -> guardrail -> PostgreSQL -> table
                          (SQL check fails -> kb.search)
  -> kpi.top_root_causes: fixed SELECT on open tickets -> top 5 table
  -> kb.search:           Chroma (4 chunks) -> Llama 3 -> answer + source files
  -> Explain Mode (if on): one line on why the tool was chosen
```

## Tech Stack

| Part | Tool |
| --- | --- |
| UI | Streamlit |
| LLM | Llama 3 8B (`llama3:8b`) through Ollama |
| Vector database | Chroma |
| Embeddings | `sentence-transformers/all-MiniLM-L6-v2` through LangChain `HuggingFaceEmbeddings` |
| RAG chain | LangChain `RetrievalQA` |
| Database | PostgreSQL, through `psycopg2` |
| Guardrail | Regular expression blocklist |

## Quick Start

You need Python, PostgreSQL, and [Ollama](https://ollama.com). The Dockerfile uses Python 3.10.

1. Start Ollama and download the model:

   ```bash
   ollama pull llama3:8b
   ```

2. Install the Python packages:

   ```bash
   pip install -r requirements.txt
   ```

3. Create the database, tables, and sample rows:

   ```bash
   psql -U postgres -f init.sql
   ```

4. Build the vector database. The repository already includes `chroma_db/`, so this step is optional:

   ```bash
   python build_vector_db.py
   ```

5. Start the app:

   ```bash
   streamlit run app.py
   ```

6. Open http://localhost:8501 in your browser.

## Configuration

The app reads these variables for the database connection:

| Name | Default in code |
| --- | --- |
| `DB_HOST` | `localhost` |
| `DB_PORT` | `5432` |
| `DB_USER` | `postgres` |
| `DB_PASSWORD` | A hard-coded demo password. Set your own. |
| `DB_NAME` | `dbank_demo` |

The model name (`llama3:8b`), the knowledge base folder (`knowledge_base`), the index folder (`chroma_db`), and the collection name (`kb_docs`) are set in the code, not through variables.

## Usage

These examples are made up. LLM answers differ between runs.

**Question:** `What are the known issues in version 1.2?`

```text
Selected tool: kb.search
Keyword match → documentation/policy query → route to kb.search.

Version 1.2 has these known issues: OTP verification can fail for some
corporate customers, some Android 14 users see a crash on login, and the
dashboard loads slowly for accounts with many sub-accounts.

Sources: knowledge_base/known_issues_v1_2.md, knowledge_base/known_issues.md
```

**Question:** `Top root causes`

With the sample rows from `init.sql`, the app shows this table:

| category | issue_count |
| --- | --- |
| App Crash | 2 |
| Performance | 1 |
| UI Bug | 1 |

**SQL Playground input:** `DELETE FROM tickets`

```text
Unsafe SQL detected. Execution blocked.
```

### Sample data

`init.sql` creates the `dbank_demo` database with three tables and sample rows for a fictional "Virtual Bank App":

- `customers(id, name, segment, joined_at)`: 3 rows
- `products(id, name, category, release_date)`: 2 rows
- `tickets(id, customer_id, product, category, issue, status, created_at)`: 5 rows

`knowledge_base/` holds sample documents for the same app: known issues, release notes for version 1.2, and product policies.

## Project Structure

All Python files are in the repository root.

```text
app.py               Streamlit app, tools, NL-to-SQL, Explain Mode
router.py            Keyword and LLM tool router
guardrail.py         SQL blocklist and safe_execute()
build_vector_db.py   Builds chroma_db/ from knowledge_base/*.md
knowledge_base/      Sample Markdown documents
chroma_db/           Prebuilt Chroma index (collection "kb_docs")
init.sql             Creates the database, tables, and sample rows
seed.sql             PowerShell command that writes an idempotent seed script
docker-compose.yml   postgres and app services
Dockerfile           Python 3.10 image with the requirements installed
requirements.txt     Python packages
.gitignore           Files that Git does not track.
output.pdf           Screenshots of test runs for each tool, the router,
                     Explain Mode, the guardrail, and knowledge upload
```

## Testing & Evaluation

This repo has no automated tests and no CI configuration. `output.pdf` holds screenshots of manual test runs for each tool, the router, Explain Mode, the guardrail, and knowledge upload.

## Deployment

There is no production deployment setup. The repository has a `Dockerfile` and a `docker-compose.yml`. The Compose file defines a `postgres` service (PostgreSQL 15, loads `init.sql`) and an `app` service. The `app` service waits until the `postgres` health check passes and maps port 8501. Read [Known Limitations](#known-limitations) before you use them: the `app` container does not start Streamlit.

```bash
docker-compose up --build
```

## Monitoring & Observability

The app has no logging setup and no health endpoint. It shows errors and warnings in the Streamlit page. `build_vector_db.py` prints its progress (documents loaded, chunks, build result) to the console. In Docker Compose, the `postgres` service has a `pg_isready` health check.

## Security

- `guardrail.py` blocks any query that contains one of these words: `drop`, `delete`, `alter`, `insert`, `update`, `truncate`. SQL from the `sql.query` tool and from the SQL Playground goes through `safe_execute()`, which runs this check first:

  ```python
  forbidden = ["drop", "delete", "alter", "insert", "update", "truncate"]
  pattern = r"|".join(fr"\b{word}\b" for word in forbidden)
  return not bool(re.search(pattern, query.lower()))
  ```

  A blocked query returns `Unsafe SQL detected. Execution blocked.`
- The guardrail is a keyword blocklist. It does not block other statements, such as `CREATE` or `GRANT`. The database connection is not set to read-only.
- Database credentials come from the `DB_*` environment variables. `app.py` and `docker-compose.yml` contain a hard-coded demo database password. Change it before you use real data.
- The app has no login. Anyone who can open the page can run SQL in the SQL Playground and upload files to `knowledge_base/`.

## Troubleshooting

| Symptom or message | Fix |
| --- | --- |
| `kb.search failed. See details below.` | Check that Ollama is running and that `llama3:8b` is pulled. The code calls Ollama at the library's default address. |
| `No confident answer from KB. Try rephrasing or rebuild the KB index.` | Rephrase the question, or click **Rebuild Vector DB** or **Clear KB Cache**. |
| `Generated SQL is not allowed (joins/functions/unknown table). Routing to kb.search instead.` | The generated SQL failed the SQL check. Type a plain `SELECT` on one table, or rephrase. |
| `No markdown (.md) files found in knowledge_base/. Please add some first.` | Add `.md` files to `knowledge_base/` and run `python build_vector_db.py` again. |
| Docker init stops with "database already exists" | See [Known Limitations](#known-limitations): `init.sql` and `POSTGRES_DB` both create `dbank_demo`. |
| The `app` container starts but no page opens | The Dockerfile has no start command. Run `streamlit run app.py` locally. |

## Known Limitations

- The guardrail is a keyword blocklist. It does not block other statements, such as `CREATE` or `GRANT`. The database connection is not set to read-only.
- The blocklist also matches these words inside values. For example, a SELECT that searches for the text "update" is blocked.
- Router keywords match parts of words. For example, "top" also matches "laptop", and "fix" also matches "prefix".
- Explain Mode uses its own keyword list, which differs from the router's list. The explanation can name a different tool than the one the router picked.
- The SQL check rejects any statement with a semicolon. If Llama 3 ends the generated SQL with `;`, the app falls back to `kb.search`.
- `kpi.top_root_causes` counts all open tickets. It has no date filter, so a question about "last month" gets the same result.
- `init.sql` starts with `CREATE DATABASE dbank_demo`. The Compose file also creates `dbank_demo` through `POSTGRES_DB`, so the Docker init script can stop with a "database already exists" error.
- The Dockerfile has no start command, so the `app` container does not run Streamlit.
- The Compose file sets `OLLAMA_BASE_URL`, but the code does not read it. The code calls Ollama at the library's default address.
- `app.py` and `docker-compose.yml` contain a hard-coded demo database password. Change it before you use real data.
- `seed.sql` is a PowerShell command, not plain SQL. `psql` cannot run it as stored.
- `knowledge_base/README.md` describes a different project (a LINE chatbot). The loader indexes all `*.md` files, so this file is in the knowledge base too.
- `requirements.txt` has no version pins.

## Contributing

This is a personal project. Open an issue to report a bug or suggest a change.

## Documentation

- Portfolio: https://suphanut.pages.dev
- `output.pdf`: screenshots of test runs.
- `knowledge_base/`: the sample documents the app answers from.

## License & Ownership

No licence file; all rights reserved by the author.

Maintained by fluke-suphanut.

The database rows and the documents in `knowledge_base/` are sample data for a fictional app.
