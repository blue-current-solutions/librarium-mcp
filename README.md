# librarium-mcp

Model Context Protocol server for **[Librarium](https://librarium.press)**, a self-hosted, privacy-focused tracker for your physical book, manga, and comic collection. A self-hosted alternative to Libib and similar cloud catalog services. Free and AGPL 3.0; there is no paid tier. iOS Lite is next up.

Chat with your library from Claude Desktop, Cursor, Claude Code, or any MCP-aware client. Go · streamable HTTP. Talks to [`librarium-api`](https://github.com/fireball1725/librarium-api) like any other client.

> ⚠︎ **Early beta.** Things are changing fast, some edges are rough, and self-hosters should expect to read release notes before upgrading.

Part of the Librarium stack:

| Repo                                                                              | Role                                                                       |
| --------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| [`librarium`](https://github.com/fireball1725/librarium)                          | Marketing site at [librarium.press](https://librarium.press), planning docs |
| [`librarium-api`](https://github.com/fireball1725/librarium-api)                  | Backend · Go · Postgres · River jobs                                       |
| [`librarium-web`](https://github.com/fireball1725/librarium-web)                  | Web client · React · TypeScript · Tailwind · Vite                          |
| [`librarium-ios`](https://github.com/fireball1725/librarium-ios)                  | Native iOS client · SwiftUI · iOS 26+ (TestFlight)                         |
| [`librarium-mcp`](https://github.com/fireball1725/librarium-mcp) ← **you are here** | MCP server · Go · chat with your library from Claude / Cursor / etc.     |

## How it works

`librarium-mcp` is a standalone Go service that speaks MCP over streamable HTTP. It's just another Librarium API client, same as `librarium-web` and `librarium-ios` — no special backend access. MCP clients connect, authenticate with an inbound token, and call tools; each tool translates into an authenticated request against your Librarium API using the personal access token you mint from the web UI.

## Tools

Every tool inherits the permissions of the `lbrm_pat_*` token you configured, so narrowing the token's scope in the web UI narrows what the LLM can do here. Write tools are gated by the MCP client's per-call approval prompt on top of that.

> **These tables describe `main`.** Some arguments and tools below are newer than
> the latest stable release (v26.4.2) and first shipped in v26.8.0. An older
> server rejects an argument it does not know, for example
> `validating root: unexpected additional properties ["author"]`. See
> [Version compatibility](#version-compatibility) for what changed, and
> [Check which version you are running](#check-which-version-you-are-running).

### Read

| Tool | Args | Returns |
|---|---|---|
| `list_libraries` | — | Libraries the current user can access (id, name, description). |
| `search_books` | `query?`, `author?`\*, `tag?`\*, `genre?`\*, `media_type?`\*, `read_status?`\*, `library_id?`, `include?`\* (shelf/wishlist/suggested/gap/any), `limit?` (default 25, max 100) | Compact book summaries, ranked together across every library the user can read. |
| `get_book` | `book_id` | Full book record: contributors, tags, genres, series, libraries, your read status. |
| `lookup_isbn` | `isbn` | Provider-merged catalog lookup (Google Books, Open Library, Hardcover, …). Same call the iOS scan flow uses. |
| `list_series`\* | `query?`, `library_id?`, `genre?`, `media_type?`, `status?`, `incomplete?`, `sort?` (name/volumes/missing/read/rating), `limit?` | Each run with how many volumes are held and how many are missing. `incomplete` drops the complete ones. |
| `get_series`\* | `series_id?` or `name?`, `only?` (all/missing/held) | The volumes of one run in order, saying which are on the shelf and which are not. |
| `get_recent_suggestions` | `limit?` (default 5, max 25) | Recent AI suggestion runs with their books, reasoning, and per-suggestion status. |
| `list_loans` | `library_id?`\*, `book_id?` (needs `library_id`), `borrower?`\*, `overdue?`\*, `include_returned?` | Active-only by default; opt-in to returned, narrow to one book. Without `library_id` it covers every library the user can read. |

### Write

| Tool | Args | Returns |
|---|---|---|
| `add_book_by_isbn` | `isbn`, `library_id`, `media_type` (novel/manga/comic/…), `format` (paperback/hardcover/ebook/audiobook) | New `{book_id}`. Triggers metadata + cover enrichment asynchronously. |
| `set_read_status` | `book_id`, `status` (unread/reading/read/did_not_finish) | Updated reading state. |
| `set_rating` | `book_id`, `rating` (1–10 half-star integer, or null to clear) | Updated reading state. |
| `write_review` | `book_id`, `notes?`, `review?`, `is_favorite?` | Updated reading state. Notes are private; review is visible to other library members. |
| `create_loan` | `library_id`, `book_id`, `loaned_to`, `loaned_at?`, `due_date?`, `notes?` | Records a book lent to someone. `loaned_at` defaults to today. |
| `mark_loan_returned` | `library_id`, `loan_id`, `returned_at?` | Marks an active loan returned. Preserves borrower / due date / notes / tags. |
| `delete_loan` | `library_id`, `loan_id` | Removes a loan record entirely. Prefer `mark_loan_returned` for normal returns. |

\* Needs v26.8.0 or later. The stable v26.4.x releases do not have this tool or
argument. The three reading-state tools also changed in v26.8.0: the table
shows the new shape, and v26.4.x still wants `library_id` (required) and
`edition_id` (optional) on each of them. See
[Version compatibility](#version-compatibility) for the full list.

Reading state belongs to the work, not to a printing or a library, so the three
reading-state tools locate it with a `book_id` and nothing else. Marking a book
read marks it read however many copies or editions are owned. Each is one
request: the endpoint is a partial update, so a tool names only the fields it
owns and leaves the rest alone.

## Version compatibility

Tags checked: v26.4.0, v26.4.1, v26.4.2 (stable) and v26.8.0-rc.1. The loan
tools (`list_loans`, `create_loan`, `mark_loan_returned`, `delete_loan`) first
shipped in v26.4.2; v26.4.0 and v26.4.1 do not have them. Apart from that, v26.4.2
and `main` differ as below, and v26.8.0-rc.1 matches `main`. The resources are
the same in every one of them.

| Tool | Stable v26.4.x | v26.8.0 and later |
|---|---|---|
| `search_books` | `query` (required), `library_id?`, `limit?` | `query` becomes optional, so you can browse by filter alone. Adds `author`, `tag`, `genre`, `media_type`, `read_status` and `include`. |
| `list_loans` | `library_id` (required), `book_id?`, `include_returned?` | `library_id` becomes optional (all libraries). Adds `borrower` and `overdue`. `book_id` still needs `library_id`. |
| `list_series`, `get_series` | Not available. | Added. |
| `set_read_status`, `set_rating`, `write_review` | `book_id` and `library_id` (both required), `edition_id?` | `book_id` only. `library_id` and `edition_id` are removed. |
| `add_book_by_isbn`, `get_book`, `lookup_isbn`, `list_libraries`, `get_recent_suggestions`, `create_loan`, `mark_loan_returned`, `delete_loan` | Same arguments as the tables above (the loan tools need v26.4.2 or later). | Same arguments as the tables above. |

Each tool checks its arguments against a strict schema, so a stable server
rejects an argument it does not list (`unexpected additional properties`), and
a v26.8.0 server rejects `library_id` and `edition_id` on the reading-state
tools. Match the arguments to the version you run.

### Check which version you are running

The server reports its version in three places:

- The MCP `initialize` result carries it as `serverInfo.version`. Many clients
  show this in their server list or connection details.
- `GET /health` returns `{"status":"ok","version":"..."}`:

  ```sh
  curl -H "Authorization: Bearer <mcp-token>" http://localhost:8090/health
  ```

- The startup log has a `librarium-mcp version=...` line.

A release build reports its version without the `v`, for example `26.4.2` or
`26.8.0-rc.1`, and a nightly build looks like `26.8.1-nightly.202608080642`. A
build with no injected version reports `0.0.0-dev` and the start time.
`:latest` is a moving tag, so read the version rather than assuming it is new
enough.

## Resources

Resources are read-only catalog views the LLM (or end-user via `/resource` UI) can pull on demand without consuming a tool-call slot. Useful for "show me what's in my library" prompts where a tool would be wasteful. Same outbound auth as tools — every resource respects the configured `lbrm_pat_*` token's scope.

| URI | Returns |
|---|---|
| `librarium://libraries` | Every library the current user can access. |
| `librarium://library/{id}` | Single library metadata (no book list). |
| `librarium://library/{id}/books` | First page of books in a library. Use `search_books` for filtering. |
| `librarium://library/{id}/series` | Every series tracked in a library. |
| `librarium://library/{id}/loans` | Every active loan in a library. |
| `librarium://library/{lib}/series/{sid}` | Single series detail with status, total volumes, and arcs. |
| `librarium://book/{id}` | Single book detail (library-agnostic). |
| `librarium://book/{id}/loans` | Every loan ever recorded for a book (active + returned), across every library the user can see. |
| `librarium://suggestions/recent` | Most recent AI suggestions with lifecycle status. |
| `librarium://stats` | Aggregate counts across every library the current user can see. |

All resources return `application/json`. Templated URIs use RFC 6570 `{name}` placeholders.

## Quick start

1. In your Librarium web UI, open **Profile → API tokens** and create a new token. Copy the raw value.
2. Drop an `mcp` service into your existing `docker-compose.yml`:

   ```yaml
   services:
     mcp:
       image: ghcr.io/fireball1725/librarium-mcp:latest
       restart: unless-stopped
       ports:
         - "8090:8090"
       environment:
         LIBRARIUM_API_URL: https://librarium.example.com
         LIBRARIUM_ACCESS_TOKEN: lbrm_pat_...   # from step 1
       volumes:
         - ./mcp-data:/data
   ```

   The tool arguments in this README need v26.8.0 or later in places. See
   [Version compatibility](#version-compatibility).

3. Start it: `docker compose up -d mcp`. On first boot the server generates an inbound MCP token, prints it in the log, and persists it to `/data/mcp-token`. Copy that value.
4. Add the server to your MCP client (e.g. Claude Desktop's `claude_desktop_config.json`):

   ```json
   {
     "mcpServers": {
       "librarium": {
         "url": "http://localhost:8090/mcp",
         "headers": {
           "Authorization": "Bearer lbrm_mcp_..."
         }
       }
     }
   }
   ```

## Configuration

| Env var | Required | Default | Notes |
|---|---|---|---|
| `LIBRARIUM_API_URL` | yes | — | Base URL of your Librarium API (no trailing slash). |
| `LIBRARIUM_ACCESS_TOKEN` | yes | — | `lbrm_pat_*` token minted in the web UI. |
| `LIBRARIUM_MCP_LISTEN` | no | `:8090` | Bind address for the MCP server. |
| `LIBRARIUM_MCP_TOKEN` | no | auto | Inbound bearer token. If unset, checks `$LIBRARIUM_MCP_DATA_DIR/mcp-token`; if still missing, generates one and persists it. Env var wins over the file. |
| `LIBRARIUM_MCP_DATA_DIR` | no | `/data` | Where the persisted token lives. |

## Development

```sh
go mod tidy
LIBRARIUM_API_URL=http://localhost:8080 \
LIBRARIUM_ACCESS_TOKEN=lbrm_pat_... \
LIBRARIUM_MCP_DATA_DIR=./data \
  go run ./cmd/mcp
```

Health check: `curl -H "Authorization: Bearer <mcp-token>" http://localhost:8090/health`.

## Support

Questions, updates, and works in progress: [FireBall Codes on Discord](https://discord.gg/QpV82CFfVD).

If this saved you some time, you can [buy me a sushi roll](https://ko-fi.com/fireball1725).

## License

AGPL-3.0-only, matching the rest of the Librarium stack.

## Who builds this

Created and maintained by [FireBall1725](https://fireball1725.ca) in Ontario, Canada. More projects and writing there, including [why Librarium exists](https://fireball1725.ca/blog/why-i-wrote-librarium).

Patches welcome; see [CONTRIBUTING.md](./CONTRIBUTING.md). Everyone who has landed code is on the [contributors list](https://github.com/fireball1725/librarium-mcp/graphs/contributors).
