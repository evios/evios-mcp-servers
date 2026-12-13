# Evios Remote MCP Servers

Official directory, documentation, and MCP Registry manifests (`server.json`) for the **hosted Streamable HTTP Model Context Protocol (MCP) servers** operated by **[Evios Apps](https://evios.app)**.

All 7 endpoints run natively on Cloudflare Workers with:
- **Streamable HTTP transport** (no local install, no Docker, no `npx` process)
- **Public MCP discovery** (`initialize` & `tools/list` work immediately with zero auth, plus SEP-1649 `/.well-known/mcp/server-card.json`, RFC 9727 `/.well-known/api-catalog`, `/SKILL.md`, and `/auth.md`)
- **Scoped Bearer API keys** generated inside each app (`https://<app>.evios.app/app`) with free starter credits on sign-in

---

## Hosted MCP Servers

| Server | Category | Remote MCP Endpoint | Tools | Discovery & Docs |
| --- | --- | --- | --- | --- |
| **[SignCheck](https://signcheck.evios.app)** | Legal & Agreements | `https://signcheck.evios.app/mcp` | 4 tools | [Server Card](https://signcheck.evios.app/.well-known/mcp/server-card.json) · [SKILL.md](https://signcheck.evios.app/SKILL.md) · [Auth](https://signcheck.evios.app/auth.md) |
| **[VibeSecurity](https://vibesecurity.evios.app)** | Security | `https://vibesecurity.evios.app/mcp` | 5 tools | [Server Card](https://vibesecurity.evios.app/.well-known/mcp/server-card.json) · [SKILL.md](https://vibesecurity.evios.app/SKILL.md) · [Auth](https://vibesecurity.evios.app/auth.md) |
| **[AgentInbox](https://agentinbox.evios.app)** | Developer Tools & QA | `https://agentinbox.evios.app/mcp` | 6 tools | [Server Card](https://agentinbox.evios.app/.well-known/mcp/server-card.json) · [SKILL.md](https://agentinbox.evios.app/SKILL.md) · [Auth](https://agentinbox.evios.app/auth.md) |
| **[MCPGateway](https://mcpgateway.evios.app)** | Developer Tools & Infrastructure | `https://mcpgateway.evios.app/mcp` | 2 tools | [Server Card](https://mcpgateway.evios.app/.well-known/mcp/server-card.json) · [SKILL.md](https://mcpgateway.evios.app/SKILL.md) · [Auth](https://mcpgateway.evios.app/auth.md) |
| **[PDFtoJSON](https://pdftojson.evios.app)** | Document Extraction & Finance | `https://pdftojson.evios.app/mcp` | 3 tools | [Server Card](https://pdftojson.evios.app/.well-known/mcp/server-card.json) · [SKILL.md](https://pdftojson.evios.app/SKILL.md) · [Auth](https://pdftojson.evios.app/auth.md) |
| **[CiteCheck](https://citecheck.evios.app)** | Research & Verification | `https://citecheck.evios.app/mcp` | 2 tools | [Server Card](https://citecheck.evios.app/.well-known/mcp/server-card.json) · [SKILL.md](https://citecheck.evios.app/SKILL.md) · [Auth](https://citecheck.evios.app/auth.md) |
| **[CNC Quote](https://cnc-quote.evios.app)** | Manufacturing & CNC | `https://cnc-quote.evios.app/mcp` | 5 tools | [Server Card](https://cnc-quote.evios.app/.well-known/mcp/server-card.json) · [SKILL.md](https://cnc-quote.evios.app/SKILL.md) · [Auth](https://cnc-quote.evios.app/auth.md) |

---

## Quick Connect

### Claude Code

```bash
claude mcp add --transport http sign-check https://signcheck.evios.app/mcp
claude mcp add --transport http vibe-security https://vibesecurity.evios.app/mcp
claude mcp add --transport http agent-inbox https://agentinbox.evios.app/mcp
claude mcp add --transport http mcp-gateway https://mcpgateway.evios.app/mcp
claude mcp add --transport http pdf-to-json https://pdftojson.evios.app/mcp
claude mcp add --transport http cite-check https://citecheck.evios.app/mcp
claude mcp add --transport http cnc-quote https://cnc-quote.evios.app/mcp
```

### Cursor / VS Code / `mcp.json`

See [`mcp.json`](mcp.json) for all 7 servers, or add any individual server:

```json
{
  "mcpServers": {
    "sign-check": {
      "type": "http",
      "url": "https://signcheck.evios.app/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

### Verify Any Endpoint Live

```bash
curl -sS -X POST https://signcheck.evios.app/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

---

## Tool Catalog

### [SignCheck](https://signcheck.evios.app) (`https://signcheck.evios.app/mcp`)

12-point agreement risk checker and modular single-language or bilingual SaaS/NDA/SOW contract builder.

- **Manifest:** [`servers/sign-check/server.json`](servers/sign-check/server.json)
- **MCP Server Card (SEP-1649):** https://signcheck.evios.app/.well-known/mcp/server-card.json
- **Auth & API Keys:** https://signcheck.evios.app/auth.md

| Tool | Description |
| --- | --- |
| `check_agreement_risks` | Scan agreement text from Seller, Buyer, Employee, Tenant, or Balanced perspective for 12-point commercial risks with verbatim quotes. |
| `draft_modular_agreement` | Generate or rewrite a two-part modular agreement (1-Page Order Form + Standard Terms) for global jurisdictions. |
| `list_reviews` | List saved agreement risk reports for this account. |
| `list_drafts` | List saved modular agreement drafts for this account. |

### [VibeSecurity](https://vibesecurity.evios.app) (`https://vibesecurity.evios.app/mcp`)

80-check external security scanner (58 passive + 22 verified active probes) mapped to OWASP, SOC 2, ISO 27001, and PCI DSS v4.0.

- **Manifest:** [`servers/vibe-security/server.json`](servers/vibe-security/server.json)
- **MCP Server Card (SEP-1649):** https://vibesecurity.evios.app/.well-known/mcp/server-card.json
- **Auth & API Keys:** https://vibesecurity.evios.app/auth.md

| Tool | Description |
| --- | --- |
| `audit_app_security` | Run an 80-check external security scan (58 passive + 22 verified active probes) against an authorized web app. |
| `list_targets` | List monitored domains and ownership verification status. |
| `list_open_issues` | List open security findings tracked across scans. |
| `get_domain_verify_token` | Get DNS TXT / .well-known / meta ownership verification token. |
| `list_security_checks` | Inspect the full 80-check catalog and compliance framework coverage. |

### [AgentInbox](https://agentinbox.evios.app) (`https://agentinbox.evios.app/mcp`)

Disposable receive-only email inboxes and HTTP webhook catchers with server-side /wait long-polling and OTP extraction.

- **Manifest:** [`servers/agent-inbox/server.json`](servers/agent-inbox/server.json)
- **MCP Server Card (SEP-1649):** https://agentinbox.evios.app/.well-known/mcp/server-card.json
- **Auth & API Keys:** https://agentinbox.evios.app/auth.md

| Tool | Description |
| --- | --- |
| `create_inbox` | Provision a disposable email address and paired /hook/:token webhook catcher. |
| `list_inboxes` | List active disposable and persistent inboxes owned by this API key. |
| `wait_for_email` | Server-side long-poll until a matching email arrives and extract OTP/verification links. |
| `wait_for_webhook` | Server-side long-poll until an HTTP webhook payload arrives. |
| `get_latest_otp` | Fetch the latest sanitized message, OTP code, and verification links. |
| `list_webhook_events` | List HTTP webhook events captured by an inbox. |

### [MCPGateway](https://mcpgateway.evios.app) (`https://mcpgateway.evios.app/mcp`)

Hosted multi-server MCP edge proxy with Read-Only Guardrails, inline PII/secret redaction, token pruning, and audit logs.

- **Manifest:** [`servers/mcp-gateway/server.json`](servers/mcp-gateway/server.json)
- **MCP Server Card (SEP-1649):** https://mcpgateway.evios.app/.well-known/mcp/server-card.json
- **Auth & API Keys:** https://mcpgateway.evios.app/auth.md

| Tool | Description |
| --- | --- |
| `inspect_mcp_server` | Inspect a remote HTTP MCP server URL and return tool token count, latency, and security findings. |
| `list_gateways` | List configured virtual MCP gateways and guardrails policies. |

### [PDFtoJSON](https://pdftojson.evios.app) (`https://pdftojson.evios.app/mcp`)

Strict schema-validated bank statement, invoice, and receipt extraction to verified JSON, QuickBooks CSV, and Xero CSV.

- **Manifest:** [`servers/pdf-to-json/server.json`](servers/pdf-to-json/server.json)
- **MCP Server Card (SEP-1649):** https://pdftojson.evios.app/.well-known/mcp/server-card.json
- **Auth & API Keys:** https://pdftojson.evios.app/auth.md

| Tool | Description |
| --- | --- |
| `extract_document_json` | Extract bank_statement, invoice, or custom_json with deterministic arithmetic verification. |
| `list_extractions` | List recent verified document extractions. |
| `list_schemas` | List saved reusable custom extraction schemas. |

### [CiteCheck](https://citecheck.evios.app) (`https://citecheck.evios.app/mcp`)

Deterministic academic citation verifier & retraction detector across OpenAlex, Crossref, arXiv, and PubMed with fixed BibTeX export.

- **Manifest:** [`servers/cite-check/server.json`](servers/cite-check/server.json)
- **MCP Server Card (SEP-1649):** https://citecheck.evios.app/.well-known/mcp/server-card.json
- **Auth & API Keys:** https://citecheck.evios.app/auth.md

| Tool | Description |
| --- | --- |
| `verify_citations` | Extract and deterministically verify up to 40 citations against OpenAlex, Crossref, arXiv, and PubMed. |
| `export_fixed_bibtex` | Export corrected canonical BibTeX entries for a completed citation check. |

### [CNC Quote](https://cnc-quote.evios.app) (`https://cnc-quote.evios.app/mcp`)

CNC cycle-time, stock weight, and multi-quantity cost calculator plus AI 2D drawing GD&T/DFM extractor for 3-axis/5-axis milling and 2-axis/mill-turn job shops.

- **Manifest:** [`servers/cnc-quote/server.json`](servers/cnc-quote/server.json)
- **MCP Server Card (SEP-1649):** https://cnc-quote.evios.app/.well-known/mcp/server-card.json
- **Auth & API Keys:** https://cnc-quote.evios.app/auth.md

| Tool | Description |
| --- | --- |
| `estimate_cnc_quote_math` | Free public deterministic CNC cycle-time, stock weight, buy-to-fly, and multi-quantity unit pricing calculator across 12 alloys (0 credits, no API key required). |
| `analyze_cnc_rfq` | Extract alloy, tightest GD&T tolerances, surface finish, tapped holes/hardware, outside finishing processes, DFM risks, and buyer clarification questions from 2D drawing notes and optional STEP metrics. |
| `list_quotes` | List saved CNC RFQ quotes for the authenticated shop account. |
| `get_shop_rates` | Retrieve the authenticated shop's saved hourly machine rates, setup minutes, material markup, tool wear, and target margin. |
| `update_shop_rates` | Save custom 3-axis, 5-axis, lathe, and programming hourly rates plus setup and margin defaults. |

---

## Links & Support

- **Portfolio Hub:** https://evios.app
- **Terms of Service:** https://evios.app/terms
- **Privacy Policy:** https://evios.app/privacy
- **Agent Discovery Catalog (ARD):** https://evios.app/.well-known/ai-catalog.json
