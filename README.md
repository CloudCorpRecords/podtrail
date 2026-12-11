# podtrail

How to Read the Future podcast: episodes, transcripts, clips, reading trails, flashcards. podtrail is a local forwarding client for the hosted MCP service at howtoreadthefuture.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`get_episode`** — Get one episode and its chapter metadata by slug. Required: `slug`.
- **`get_transcript_segment`** — Get transcript turns overlapping an optional window of at most five minutes, with exact timestamps. Required: `episode`.
- **`list_episode_clips`** — List clips for an episode, including citations, media details, and publication state. Required: `slug`.
- **`get_clip`** — Get one clip by ID with its URL, transcript, media, and publication details. Required: `id`.
- **`get_reading_trail`** — Get an episode reading trail with citations and cursor pagination. Required: `slug`.
- **`get_flashcards`** — Get reviewed, evidence-linked episode flashcards with bounded cursor pagination. Required: `slug`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/podtrail mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "podtrail": {
      "command": "npx",
      "args": ["-y", "@reneturcios/podtrail", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/podtrail
docker run --rm ghcr.io/cloudcorprecords/podtrail get_episode '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
podtrail get_episode '{"slug":"example-slug"}'
podtrail get_transcript_segment '{"episode":"test episode"}'
podtrail --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://howtoreadthefuture.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so podtrail sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `podtrail error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 6 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
