---
name: build-on-sulihuli-api
description: Build an app, script or agent on the SuliHuli electric vehicle API, MCP server or Markdown pages - which door to pick, a first request with no key, the free key and limits, and how data and photos must be credited. Use when a developer wants EV specs, range, charging, prices, rankings or incentives inside their own code or product.
---

# Build on the SuliHuli API

The developer wants a working call, then a product that stays within the terms. Get them there in that order.

## 1. Pick the door

| They build | Door | Address |
| --- | --- | --- |
| code that needs JSON | HTTP API | `https://sulihuli.com/api/v1/` |
| an AI assistant or agent | MCP server (Streamable HTTP, read-only) | `https://sulihuli.com/api/mcp` |
| a text or retrieval step | Markdown pages | add `.md`, or send `Accept: text/markdown` |

## 2. First request, no key

```sh
curl "https://sulihuli.com/api/v1/models/hyundai-ioniq-6"
```

The answer has `specs` (figures), `specs_unverified` (which of them are unverified, each with its source `url` and
`observed_at`), `prices`, `markets`, `sources`, `canonical_url` and `terms`. Run it and show the real output before
writing code around field names.

Next calls:

```sh
curl "https://sulihuli.com/api/v1/models?q=ioniq"
curl "https://sulihuli.com/api/v1/models?min_range_km=400&range_basis=wltp&per_page=10"
curl "https://sulihuli.com/api/v1/compare/hyundai-ioniq-6-vs-tesla-model-3"
curl "https://sulihuli.com/api/v1/incentives/de"
```

The machine description of **every** address and parameter is `https://sulihuli.com/openapi.json` (OpenAPI 3.1).
Read it before using an address or parameter - do not guess one. Comparison slugs go in alphabetical order (another
order redirects, so follow redirects: `curl -L`).

MCP, in a client that takes a URL:

```json
{ "mcpServers": { "sulihuli": { "type": "http", "url": "https://sulihuli.com/api/mcp" } } }
```

Tools: `search_models`, `get_model`, `compare_models`, `get_ranking`, `get_incentives`, `get_ownership_cost`,
`get_changes`, `search`, `fetch`, `send_feedback`. The server's `tools/list` gives their
schemas. Inside this conversation, `search_models` finds the slugs the developer needs, `get_model` shows what is
held for one model, and `fetch {"id": "/developer"}` or `fetch {"id": "/api-terms"}` reads the current rules.

## 3. Handle the answers

- **Empty is empty.** A missing field means no source has the figure. Do not default it to 0 or copy it from
  another version or market.
- **Status travels with the figure:** verified or unverified. Keep it in the data model, next to source and date.
- **Range has a cycle** (`range_cycle`: WLTP, EPA, CLTC...). To sort or filter across cycles use
  `range_km_wltp_equivalent` (in list rows) and label it as converted.
- **Prices** belong to one market, currency, version and date. A row with an empty `country` names no market.
- A list search that matches nothing, or a page past the last one, answers **404**. Follow `next` to page.

## 4. Limits and key

| | Without a key | With a free key |
| --- | --- | --- |
| Requests | 60 per minute per address | 600 per minute |
| Model lists | pages of 50, no per-value source chains | up to 500, with source chains |

- Over the limit: **429** with `Retry-After`. Wait that long; do not retry in a loop or rotate addresses.
- An unknown or revoked key: **401**. Drop the header to use the open tier.
- The key is free: `https://sulihuli.com/developer` in a browser (passkey, no email). The person gets it and accepts
  the API Terms themselves; never do it for them.
- Send it as `Authorization: Bearer <key>` or `X-API-Key: <key>`, from a server. Never put it in public code or a
  browser page.

## 5. Terms to build in before shipping

Read `https://sulihuli.com/terms.md` (always applies) and `https://sulihuli.com/api-terms.md` (keyed access), the
Markdown versions - they are
the authority, this is the short version of what the code must do:

- wherever people see the data, show **"Data: SuliHuli"** with a link to the model page (`url` or `canonical_url`
  from the answer);
- keep source links, dates and verified / unverified status when you show them;
- show each photo's author and licence as delivered;
- cache up to 7 days, then refresh or delete; do not keep a copy of the catalog or a substantial part of it;
- do not resell it, rebuild a competing database from it, or train models on it.

## Say "we don't have it" when

- they need writes, orders, dealer stock, VIN data or charger availability - the API is read-only EV catalog data;
- they need the whole database as a file, a scheduled feed or a guarantee of uptime - that needs a contract;
- they ask for an SDK or a command-line package - this skill names none; call the HTTP API;
- a parameter or filter is not in `openapi.json` (for example, the model list has no price filter).

## Where to send them next

- `https://sulihuli.com/developer` - key and examples in curl, JavaScript and Python;
- `https://sulihuli.com/openapi.json` and `https://sulihuli.com/llms.txt` - every address;
- `https://sulihuli.com/agents` - connecting an assistant to the MCP server;
- `hello@sulihuli.com` - contract, bulk access, questions on the terms.

When you quote a figure in your own answer, give its SuliHuli page, date, source link and status.

## Tools

| Tool | Purpose |
| --- | --- |
| `search` | Search every SuliHuli page |
| `fetch` | Read a SuliHuli page whole |
| `search_models` | Search and rank EVs |
| `get_model` | Get one EV with sources |
| `compare_models` | Compare EVs side by side |
| `get_ranking` | Best EVs for a use case |
| `get_incentives` | EV incentives by country |
| `get_ownership_cost` | Cost to own and run an EV |
| `get_changes` | EV launches and observed price changes |
| `send_feedback` | Send SuliHuli feedback |
