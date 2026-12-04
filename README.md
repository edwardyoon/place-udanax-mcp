# place-udanax-mcp

Model Context Protocol (MCP) server for **업체창고 (`place.udanax.org`)**, providing structured access to South Korean local business categories/regions, vendor search, vendor detail profiles, and quote request deep links (`via=mcp`).

## Endpoint & Protocol

- **Endpoint:** `https://place.udanax.org/mcp`
- **Transport:** MCP Streamable HTTP (JSON-RPC 2.0, protocol `2025-06-18`)
  - `POST`: `initialize`, `tools/list`, `tools/call`
  - `GET`: SSE stream
  - `DELETE`: Session termination
- **Authentication (v1):** Open — no API key required
- **Rate Limit:** 60 requests/min per IP
- **Discovery Files:**
  - `https://place.udanax.org/.well-known/mcp.json`
  - `https://place.udanax.org/llms.txt`

## Available Tools

| Tool | Description |
| :--- | :--- |
| `get_categories_and_regions` | Returns available local service/business categories and supported regions. |
| `search_local_vendors` | Searches local vendors filtered by region, category, or query keywords. |
| `get_vendor_detail` | Retrieves detailed profile information for a specific vendor ID. |
| `request_quote_link` | Generates a quote request deep link with `via=mcp` tracking (`via=mcp&quote=...`). |

## Typical Workflow

1. Call `get_categories_and_regions` (when needed) to resolve target region and category names.
2. Call `search_local_vendors` (e.g., region: `용인시 기흥구`, query: `보일러 수리`) to find matching local vendors.
3. Call `get_vendor_detail` for candidate vendor IDs to inspect details.
4. Call `request_quote_link` to issue a `via=mcp` quote deep link for the user.

## Client Setup

### Claude Code

```bash
claude mcp add --transport http place-udanax [https://place.udanax.org/mcp](https://place.udanax.org/mcp)
