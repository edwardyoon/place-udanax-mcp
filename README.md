# place-udanax-mcp

Model Context Protocol (MCP) server for **업체창고 ([place.udanax.org](https://place.udanax.org))** — a Korean local business database with verified trust signals (100-year shops, government-certified merchants, owner interviews).

It gives AI agents structured access to:

- service **categories & regions** (coverage check before searching)
- **vendor search** (region / category / keyword)
- **vendor detail profiles** (equipment, service area, certifications, trust flags)
- **quote-request deep links** (`via=mcp` tracking)
- **theme maps** (테마지도 — curated local walking/outing routes)
- **owner interviews** (citable quotes with mandatory source attribution)

## Endpoint & Protocol

- **Endpoint:** `https://place.udanax.org/mcp`
- **Transport:** MCP Streamable HTTP (JSON-RPC 2.0)
- **Protocol version:** `2025-06-18` (negotiated in `initialize`)
- **Authentication (v1):** open — no API key
- **Rate limit:** 60 requests/min per IP
- **Server name:** `udanax-place-mcp` v1.0.0

### Stateless design

The endpoint is **stateless**: no `Mcp-Session-Id` header is ever issued or required, and every request is self-contained. This is required because the endpoint is load-balanced across multiple backend instances.

| Method | Behavior |
| :--- | :--- |
| `POST` | `initialize`, `tools/list`, `tools/call` — responds with plain `application/json` |
| `GET` | Opens an SSE stream (HTTP 200); idle — the server sends no server→client notifications |
| `DELETE` | HTTP 200 no-op (there is no session to end) |

Send `initialize` first to learn `serverInfo` and the negotiated protocol version, then call `tools/list` / `tools/call` directly. Notifications (e.g. `notifications/initialized`) are accepted with HTTP 202.

## Available Tools (7, all read-only)

| Tool | Input | Description |
| :--- | :--- | :--- |
| `get_categories_and_regions` | — | Returns service categories and supported regions. Call first to check coverage — region strings returned here are the exact values that work best for `location`. |
| `search_local_vendors` | `location` (req), `category?`, `keyword?` | Searches local vendors (up to 5). Returns masked items (name, region-level address, category, trust flags, `detail_url`) plus match-quality meta (`count`, `filters_applied`, `filter_reason`). |
| `get_vendor_detail` | `vendor_id` (req) | Detailed profile: handled equipment/brands, service area, business hours, certifications (baeknyeon-ga, chakhan, onnuri), owner intro, trust signals, and the customer perception poll result (`perception`) when visitors have voted. |
| `request_quote_link` | `vendor_id` (req), `user_request_summary` (req, 1–1000 chars) | Creates a quote-request deep link that opens the business page with the request pre-filled. |
| `get_theme_maps` | `region?`, `category?`, `limit?` (1–10, default 5) | Recommends curated theme maps (테마지도) — themed routes with ordered stops, built by local regulars. |
| `get_theme_map_detail` | `map_id` (req) | Full route of a theme map: ordered stops (vendors / tourist spots / festivals) with region-level addresses and trust flags. |
| `get_vendor_interview` | `vendor_id` (req) | `{ summary, images, url }` — the owner's story as one single-line summary, up to 3 photo URLs (each with a caption), and its source page. The interview summary (≤400 chars), or the owner's own note (phone numbers masked) when there is no interview. The full interview text is intentionally **not** returned; `url` opens it. |

## Typical Workflow

**Vendor lookup → quote**

1. `get_categories_and_regions` — resolve the exact region/category names (when needed).
2. `search_local_vendors` (e.g. `location: "용인시 기흥구"`, `category: "보일러 수리"`) — find matching vendors.
3. `get_vendor_detail` — inspect a candidate (`vendor_id` from the search result).
4. `request_quote_link` — issue the `via=mcp` quote deep link for the user.

**Curated local plan (theme map)**

1. `get_theme_maps` (e.g. `region: "용인시 기흥구"`, `category: "맛집"`) — get recommended routes.
2. `get_theme_map_detail` (`map_id`) — get the ordered stops.
3. Optionally `get_vendor_detail` / `get_vendor_interview` on stops (when `has_owner_interview: true`).

**Quoting an owner**

- Call `get_vendor_interview` and quote the returned `summary`, crediting 업체창고 and linking `url`. When `url` points at the vendor page the text is the owner's own note (사장님 한마디) — quote it as their words.

## Privacy & Masking Policy

Tool responses are masked by design (whitelist approach):

- **Never returned:** phone numbers, full street/parcel addresses (region level — sido/sigungu/dong — only), coordinates, social/website URLs, user identifiers, full interview text.
- **Actions are deep links, not data:** phone calls and quote requests complete only inside the business page opened via the returned `detail_url` / `action_url` deep links (`?via=mcp`), never through the API.

## Client Setup

### Claude Code

```bash
claude mcp add --transport http place-udanax https://place.udanax.org/mcp
```

### Any MCP client (Claude Desktop, Cursor, …)

```json
{
  "mcpServers": {
    "place-udanax": {
      "url": "https://place.udanax.org/mcp"
    }
  }
}
```

### Manual smoke test

```bash
curl -sS -X POST https://place.udanax.org/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

(No session header needed — the endpoint is stateless.)

## Discovery Files

- Agent/client manifest: <https://place.udanax.org/.well-known/mcp.json>
- Full per-tool JSON spec: <https://place.udanax.org/docs/mcp.md>
- Human/AI context file: <https://place.udanax.org/llms.txt>
