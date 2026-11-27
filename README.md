# Release Notes Simplified

A VS Code extension that shows the latest Java (JDK) release notes in plain English, without leaving the editor.

Oracle's release notes are long and written in spec language. This project scrapes them once a day, has an LLM rewrite them into a short summary (what's new, what's deprecated, how to upgrade), stores the result in PostgreSQL, and serves it to the extension through a small REST API.

---

## How it works

```mermaid
flowchart LR
    cron["GitHub Actions<br/>daily 09:00 IST"] -->|"POST /internal/sync<br/>x-refresh-secret"| api
    subgraph api ["Express API (Railway)"]
        sync["Sync job"]
        read["GET /releases/java"]
    end
    sync -->|"1. find latest JDK<br/>2. find latest patch<br/>3. fetch notes (retry + backoff)"| oracle["oracle.com<br/>release notes"]
    sync -->|"4. simplify to JSON"| llm["Claude API"]
    sync -->|"5. upsert by URL"| db[("Neon PostgreSQL<br/>via Prisma")]
    read --> db
    ext["VS Code extension"] -->|GET| read
```

1. **Discover.** The sync job reads Oracle's release-notes index, picks the highest JDK major version (for example JDK 26), then opens that version's page and finds its newest GA patch release (for example 26.0.2). Versions are compared part by part, not as text, so `26.0.10` sorts above `26.0.9`.
2. **Skip if known.** If that patch is already in the database, the job stops there, so the LLM is only called for a release it hasn't seen.
3. **Fetch.** Downloads the release-notes page with up to 3 attempts and exponential backoff (1 s, then 2 s).
4. **Parse.** A pure HTML-to-JSON parser (Cheerio) keeps only the page's main content and walks it in document order. Every heading starts a section, and the paragraphs, lists and tables under it become that section's lines.
5. **Simplify.** The parsed text goes to the Claude API with a system prompt that requires strict JSON: a one-line tagline, 5–8 key features with short examples, deprecations with replacements, and migration tips. The response is cleaned of stray markdown fences, validated as JSON, and given safe defaults for any missing field.
6. **Store.** The raw sections and the simplified JSON are upserted into PostgreSQL, keyed by the release-notes URL, so re-running a sync never creates duplicates.
7. **Serve.** The extension calls `GET /releases/java` and renders the newest release in a webview.

---

## The VS Code extension

Run **Release Notes Simplified: Show Java** from the Command Palette (`Cmd/Ctrl + Shift + P`). A panel opens with:

- the version and a one-line summary
- **Features:** what each change is, why it matters, and a short example
- **Deprecations:** what's going away and what to use instead
- **Migration tips:** concrete steps for upgrading

The panel shows a loading state while it fetches and a readable error if the API is down. Scripts are disabled in the webview, and every value from the API is HTML-escaped before it is rendered.

---

## API

| Method | Path | Auth | Purpose |
|---|---|---|---|
| `GET` | `/health` | none | Liveness check, returns `{"status":"ok"}` |
| `GET` | `/releases/java` | none | All stored Java releases, newest first, with `simplifiedData` as parsed JSON. Returns `503` if no release has been synced yet. |
| `POST` | `/internal/sync` | `x-refresh-secret` header | Runs the sync job. Returns `{"status":"ok","skipped":true}` when the latest release is already stored. |

Example `simplifiedData`:

```json
{
  "tagline": "One sentence plain-English summary of this release",
  "features": [
    { "title": "Short feature name", "summary": "What it is and why you'd care", "example": "var x = ...;", "tag": "feature" }
  ],
  "deprecations": [
    { "title": "What is deprecated", "summary": "Why, and what to use instead", "tag": "deprecation" }
  ],
  "migrationTips": ["Practical upgrade tip"]
}
```

---

## Tech stack

| Part | Technology |
|---|---|
| API | Node.js 24, Express 5 |
| Scraping and parsing | Native `fetch`, Cheerio |
| LLM | Anthropic Claude API (Messages API) |
| Database | Neon serverless PostgreSQL, Prisma ORM with the Neon adapter |
| Hosting | Railway |
| Scheduling | GitHub Actions (cron + manual trigger) |
| Client | VS Code extension API, webview |

---

## Running it locally

**Prerequisites:** Node.js 24, a PostgreSQL database (a free Neon database works), and an Anthropic API key.

```bash
git clone https://github.com/tanmay-publicrepo/release-notes-simplified.git
cd release-notes-simplified
npm install            # also runs `prisma generate`
```

Create a `.env` file in the project root:

```bash
DATABASE_URL=postgresql://...      # used by the Prisma CLI
DIRECT_URL=postgresql://...        # used by the app at runtime
ANTHROPIC_API_KEY=sk-ant-...
REFRESH_SECRET=any-long-random-string
CLAUDE_MODEL=claude-sonnet-4-20250514   # optional, this is the default
PORT=3000                               # optional
```

Create the table, start the API and run one sync:

```bash
npx prisma db push
npm start

# in another terminal
curl -X POST http://localhost:3000/internal/sync -H "x-refresh-secret: $REFRESH_SECRET"
curl http://localhost:3000/releases/java
```

You can also run the sync once from the command line without starting the server:

```bash
node -r tsx/cjs sdk/src/fetchRawData.js
```

### Running the extension

1. Open the `extension/` folder in VS Code.
2. Press `F5`. A new VS Code window (the Extension Development Host) opens with the extension loaded.
3. In that window, run **Release Notes Simplified: Show Java** from the Command Palette.

The extension calls the deployed API by default. To use your local server, change `BASE_URL` in `extension/src/api.js` to `http://localhost:3000`.

---

## Daily refresh

`.github/workflows/daily-refresh.yml` runs every day at 03:30 UTC (09:00 IST) and can also be started by hand from the Actions tab. It calls `POST /internal/sync` on the deployed API with the shared secret stored as the `REFRESH_SECRET` repository secret. A failed sync returns a non-2xx status, which fails the workflow run, so problems show up as a red mark in the Actions tab.

Using GitHub Actions as the scheduler means the API doesn't need a process running a timer, and a missed run can be re-triggered with one click.

---

## Project structure

```
release-notes-simplified/
├── index.js                    Express app: health, read and sync endpoints
├── sdk/
│   ├── src/
│   │   ├── fetchRawData.js     Discovery, fetching with retries, sync orchestration
│   │   ├── parseHTML           HTML → JSON parser (no network calls, easy to test)
│   │   └── releaseData.js      Claude prompt, API call and response validation
│   └── database/
│       └── neondb.js           Prisma client: exists check, upsert, read
├── prisma/schema.prisma        SimplifiedJava table
├── extension/                  VS Code extension
│   ├── extension.js            Registers the command
│   └── src/
│       ├── api.js              Calls the backend
│       ├── commands.js         Opens the panel, handles loading and errors
│       └── webview.js          HTML for the panel
└── .github/
    ├── workflows/daily-refresh.yml
    └── scripts/trigger-refresh.js
```

---

## Design decisions

- **Fetching, parsing and storage are separate modules.** The parser takes an HTML string and returns JSON with no network or database access, so it can be tested against saved pages.
- **The LLM runs once per release, not once per user.** Summaries are generated at sync time and stored. Every extension request is a cheap database read, and the API cost doesn't grow with users.
- **Strict JSON from the LLM.** The prompt fixes the output shape, and the code strips fences, parses, and fills defaults, so one malformed response can't break the extension.
- **Idempotent sync.** An existence check skips known releases, and the URL-keyed upsert means a retried or repeated sync never duplicates rows.
- **The sync endpoint is protected by a shared secret.** Only the scheduled workflow can trigger scraping and LLM calls.

---

## Limitations and roadmap

- Only Java for now. The `language` column is already in the table, ready for more languages.
- Only the newest patch of the newest major JDK is fetched on each run. Older releases aren't backfilled.
- The scraper depends on the structure of Oracle's pages. If the index or version links change, the sync stops with an error naming what it couldn't find, and the workflow run fails.

Planned:

- [ ] Unit tests for the parser using saved HTML pages, and for version sorting
- [ ] Publish the extension to the VS Code Marketplace
- [ ] A version picker in the panel to browse older releases
- [ ] More languages (Python, Node.js)
