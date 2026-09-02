# mcp-oauth-gateway

A self-hosted [MCP](https://modelcontextprotocol.io/) server, written in [Go](https://go.dev/), with built-in [OAuth 2.0](https://en.wikipedia.org/wiki/OAuth#History), designed to make your resources accessible to remote MCP clients.

MCP clients that support remote servers require OAuth 2.0 for authentication. This project handles the OAuth flow, HTTP transport, and security middleware.

## How It Works

### Gateway

A single Go process serves MCP tools over HTTP, with OAuth 2.0 authentication. Can be exposed to the public internet via a tunnel or reverse proxy like [Tailscale Funnel](https://tailscale.com/docs/features/tailscale-funnel), [Caddy](https://caddyserver.com/), [Traefik](https://traefik.io/traefik), etc.

### Tools

Tools are the operations that MCP clients can invoke — reading a file, searching notes, querying a database, or anything else you want to expose. They are grouped into tool sets, each served under its own path prefix (e.g., `/notes/mcp`). Each tool set can be registered as a separate connector in your MCP client.

```
MCP client (remote)
    |
    |  HTTPS
    v
mcp-oauth-gateway
    |-- /.well-known/*   OAuth metadata discovery
    |-- /oauth/*         Authorization + token exchange
    |-- /notes/mcp       Notes tool set (included)
    |-- /{other}/mcp     Future tool sets
```

### Observability

Observability is built in via OpenTelemetry — traces, metrics, and logs are exported over OTLP to any compatible backend.

## Included Tools

### Notes

A tool set that exposes a directory of files via MCP. Works with any directory layout — flat files, nested folders, markdown wikis, [Obsidian](https://obsidian.md/) vaults, etc.

| Tool           | Description                            |
| -------------- | -------------------------------------- |
| `list_files`   | List files and directories at a path   |
| `read_file`    | Read a file by path                    |
| `write_file`   | Create or update a file by path        |
| `search_files` | Full-text search across all files      |

## Deployment

The gateway reads files from a configured directory and serves them over HTTP. How that directory is populated and how HTTPS is terminated are separate concerns.

### Self-hosted

Run the container on any always-on machine (Mac Mini, NAS, Raspberry Pi, etc). Expose it to the internet via a tunnel like [Tailscale Funnel](https://tailscale.com/docs/features/tailscale-funnel).

### Cloud-hosted

Deploy to any container platform like ([Railway](https://railway.com?referralCode=0sUDXz), [fly.io](https://fly.io/), etc.) with a persistent volume for the notes directory. The platform handles HTTPS.

### Keeping Notes in Sync

If you edit notes on multiple machines (laptop, phone, the server itself), you need a sync layer to keep the notes directory consistent. The gateway is agnostic to how sync happens — it reads from and writes to the configured directory.

If the gateway is the only process writing to the directory (e.g., cloud-hosted with a platform volume), no sync is needed — remote MCP clients read and write through the gateway, and the directory is the source of truth.

## Quick Start

```bash
mkdir mcp-gateway && cd mcp-gateway

# Download example config files
curl -O https://raw.githubusercontent.com/case/mcp-oauth-gateway/main/config.example.yaml
curl -O https://raw.githubusercontent.com/case/mcp-oauth-gateway/main/docker-compose.example.yaml

cp config.example.yaml config.yaml
cp docker-compose.example.yaml docker-compose.yml

# Edit config.yaml — set your tool instances and directories
# Edit docker-compose.yml — set your volume mounts

# Start
MCP_OAUTH_PASSWORD=your-secret docker compose up -d
```

## Configuration

### config.yaml

```yaml
# Optional. Default: 3000
# Port the gateway listens on for HTTP requests.
port: 3000

# Optional. Default: /config/tokens.json
# Path where the gateway stores hashed OAuth tokens it has issued.
# These are SHA-256 hashes, not plaintext — safe to persist on disk.
token_file: /config/tokens.json

# Required. At least one tool entry.
# Each entry registers a tool set at an MCP endpoint URL path.
# The same tool type can be instantiated multiple times with different settings.
tools:
    # Which tool set implementation to use. Currently available: "notes"
  - type: notes
    # URL path for this tool set's MCP endpoint.
    # E.g., with path_prefix "/scratchpad", the MCP endpoint is /scratchpad/mcp
    # This is the URL you register as a connector in your MCP client.
    path_prefix: /scratchpad
    # Remaining fields are type-specific.
    # For "notes": the directory of files to expose.
    directory: /data/scratchpad

  # Example: a second directory for a different context
  # - type: notes
  #   path_prefix: /house
  #   directory: /data/house
```

### docker-compose.yml

```yaml
services:
  gateway:
    image: ghcr.io/case/mcp-oauth-gateway:latest
    ports:
      - "3000:3000"
    volumes:
      - ./config.yaml:/config/config.yaml:ro
      - /path/to/your/notes:/data/scratchpad:rw
      - ./data:/config:rw    # token storage
    environment:
      - MCP_OAUTH_PASSWORD   # required, set in environment
    restart: unless-stopped
```

### Environment Variables

| Variable                       | Required | Description                              |
| ------------------------------ | -------- | ---------------------------------------- |
| `MCP_OAUTH_PASSWORD`           | Yes      | Password for the OAuth approval screen   |
| `OTEL_EXPORTER_OTLP_ENDPOINT`  | No       | OTLP endpoint for traces, metrics, logs  |
| `OTEL_SERVICE_NAME`            | No       | Service name for telemetry (default: `mcp-oauth-gateway`) |

Secrets should only be set via environment variables, not in config files.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to add new tool types or contribute to the project.

## Future

- **Better search** — the Notes `search_notes` tool uses simple substring matching. A future version could use [Bleve](https://blevesearch.com/) for ranked results, stemming, and fuzzy matching.
- **Refresh tokens** — avoid re-doing the OAuth flow when the access token expires.

## License

MIT
