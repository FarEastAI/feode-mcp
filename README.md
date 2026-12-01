# FEODE MCP Server

> Machine-queryable capabilities, certifications, operating record, plain-text site content, and a **NOV Grant Prideco drill-string engineering reference** for **FEODE — Shenzhen Far East Oil Drilling Engineering Ltd.**

A remote [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server that lets AI agents and MCP clients query FEODE's offshore oilfield equipment & services, read every page of the website as plain text, consult a drill-string specification & operating-guidance reference, and submit structured enquiries — machine to machine.

- **Endpoint (Streamable HTTP):** `https://www.feode.com/mcp`
- **Protocol revisions:** `2026-07-28` (stateless, `server/discover`) and `2025-11-25` / `2025-06-18` / `2025-03-26` (`initialize`)
- **npm (stdio bridge):** [`feode-mcp`](https://www.npmjs.com/package/feode-mcp) — `npx -y feode-mcp` [![npm version](https://img.shields.io/npm/v/feode-mcp)](https://www.npmjs.com/package/feode-mcp)
- **Official MCP Registry:** `com.feode/feode-mcp` (`v2.0.0`)
- **Server card:** `https://www.feode.com/mcp/server-card` (legacy discovery: `/.well-known/mcp.json`)
- **Website:** https://www.feode.com · **Integration guide:** https://www.feode.com/connect.html · **Contact:** enquiry@feode.com

## Tools (19)

**Company & products**
- `get_company_profile` — Legal name, year of establishment (1985), headquarters, Huizhou manufacturing/test base, and contact details.
- `list_products` — The seven lines of business (subsea wellhead systems, drill pipe & downhole tool rental, continuous circulation drilling, completion equipment, fishing services, well abandonment, supervision & inspection).
- `get_product_specs` — Key figures, description, and page sections for one line of business.
- `get_certifications` — BV & CCS classification of the subsea wellhead system, API Spec Q1 registration and Monogram licences (`6A · 7-1 · 7-2 · 11D1 · 14A · 14L · 17D · 19AC`), ISO 9001/14001/45001, and national awards.
- `search_capabilities` — Keyword search across the seven lines of business.
- `get_track_record` — Operating record, optionally filtered by line of business.
- `list_documents` — Brochures and catalogues available for download (including company profile, subsea wellhead brochures, and completion catalogues).
- `get_faq` — Frequently asked questions and answers.
- `get_enquiry_guide` — Information to provide with an enquiry for a line of business, and where to send it.

**Site content**
- `search` — Full-text search across all public pages of the website, in English or Chinese.
- `fetch` — Retrieve the full plain-text content of a page or section by ID or URL.

**NOV Grant Prideco drill-string reference**
- `list_drill_pipe` — List drill pipe, heavy-weight drill pipe (HWDP), and drill collar reference items.
- `get_drill_pipe_specs` — Full performance specs for one drill-string item (pipe body new/premium torsional & tensile yield, internal pressure, collapse; tool joint OD/ID, make-up torque max/min, drift).
- `search_drill_pipe` — Keyword search (e.g. `"NC50"`, `"S-135"`, `"XT57"`).
- `get_drill_string_guidance` — Operating guidance: make-up torque rules, handling/grip distances, care & handling, double-shoulder connections, sour-service grades, and field-use practice.

**Machining & enquiries**
- `get_machining_services` — Contract machining and testing capacity of the Huizhou base (large-envelope CNC, deep-hole boring, pressure testing).
- `get_machining_terms` — Terms, compliance requirements, and payment terms for machining enquiries.
- `submit_machining_rfq` — Submit a structured machining/testing RFQ (with automated compliance screening).
- `submit_enquiry` — Submit a structured enquiry for any of the seven lines of business (with automated compliance screening).

## Resources

Plain-text site pages (`/md/<slug>.md`, `/md/<slug>.zh.md`), `llms.txt`, `llms-zh.txt`, and `feode-capabilities.json` are exposed as MCP resources (`resources/list`, `resources/read`).

## Connect

Add to an MCP client (Streamable HTTP):

```json
{
  "mcpServers": {
    "feode": { "type": "streamable-http", "url": "https://www.feode.com/mcp" }
  }
}
```

Stdio-only client? Use the npm package:

```json
{
  "mcpServers": {
    "feode": { "command": "npx", "args": ["-y", "feode-mcp"] }
  }
}
```

Or query directly via JSON-RPC (`2026-07-28`):

```bash
curl -s https://www.feode.com/mcp -X POST \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2026-07-28" \
  -H "Mcp-Method: tools/list" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{"_meta":{"io.modelcontextprotocol/protocolVersion":"2026-07-28","io.modelcontextprotocol/clientInfo":{"name":"example","version":"1.0"},"io.modelcontextprotocol/clientCapabilities":{}}}}'
```

## Contents
- `src/worker.js` — Standalone public MCP worker module (built from `SITE` data, drill-string/machining reference data, and the MCP protocol handler).
- `server.json` — Official MCP Registry metadata (`v2.0.0`).
- `data/drill-pipe-data.json` — NOV Grant Prideco drill-string spec sheets (human-readable reference).
- `data/drill-guidance.json` — Operating-guidance reference.
- `data/machining-capabilities.json` — Precision machining & testing capabilities reference.
- `.well-known/mcp.json` — Server discovery card.

## About FEODE
Shenzhen Far East Oil Drilling Engineering Ltd. (FEODE, est. 1985) — offshore well abandonment, deepwater subsea wellhead systems (BV + CCS classed), continuous circulation drilling (FECCS), completion equipment, drill pipe & tool rental, fishing services, and drilling/completion supervision. API Spec Q1 registered with seven API Monogram licences; in-house hydraulic pressure testing to 30,000 psi.

## Note on reference data
The NOV Grant Prideco drill-string data is reference material transcribed from manufacturer performance sheets (FOR REFERENCE ONLY; per API RP7G / API 7G), curated by FEODE. Always verify against the controlling NOV document before field use.

## License
Code: MIT (see `LICENSE`). Reference data: see "Note on reference data".
