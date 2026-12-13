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
| **[VibeSecurity](https://vibesecurity.evios.app)** | Security | `https://vibesecurity.evios.app/mcp` | 5 tools | [Server Card](https://vibesecurity.evios.app/.well-known/mcp/server-card.json) · [SKILL.md](https://vibesecurity.evios.app/SKILL.md) · [Auth](https://vibesecurity.evios.app/auth.md) |
| **[MCPGateway](https://mcpgateway.evios.app)** | Developer Tools & Infrastructure | `https://mcpgateway.evios.app/mcp` | 2 tools | [Server Card](https://mcpgateway.evios.app/.well-known/mcp/server-card.json) · [SKILL.md](https://mcpgateway.evios.app/SKILL.md) · [Auth](https://mcpgateway.evios.app/auth.md) |
| **[AgentInbox](https://agentinbox.evios.app)** | Developer Tools & QA | `https://agentinbox.evios.app/mcp` | 6 tools | [Server Card](https://agentinbox.evios.app/.well-known/mcp/server-card.json) · [SKILL.md](https://agentinbox.evios.app/SKILL.md) · [Auth](https://agentinbox.evios.app/auth.md) |
| **[SignCheck](https://signcheck.evios.app)** | Legal & Agreements | `https://signcheck.evios.app/mcp` | 4 tools | [Server Card](https://signcheck.evios.app/.well-known/mcp/server-card.json) · [SKILL.md](https://signcheck.evios.app/SKILL.md) · [Auth](https://signcheck.evios.app/auth.md) |
| **[CiteCheck](https://citecheck.evios.app)** | Research & Verification | `https://citecheck.evios.app/mcp` | 2 tools | [Server Card](https://citecheck.evios.app/.well-known/mcp/server-card.json) · [SKILL.md](https://citecheck.evios.app/SKILL.md) · [Auth](https://citecheck.evios.app/auth.md) |
| **[PDFtoJSON](https://pdftojson.evios.app)** | Document Extraction & Finance | `https://pdftojson.evios.app/mcp` | 3 tools | [Server Card](https://pdftojson.evios.app/.well-known/mcp/server-card.json) · [SKILL.md](https://pdftojson.evios.app/SKILL.md) · [Auth](https://pdftojson.evios.app/auth.md) |
| **[CNC Quote](https://cnc-quote.evios.app)** | Manufacturing & CNC | `https://cnc-quote.evios.app/mcp` | 5 tools | [Server Card](https://cnc-quote.evios.app/.well-known/mcp/server-card.json) · [SKILL.md](https://cnc-quote.evios.app/SKILL.md) · [Auth](https://cnc-quote.evios.app/auth.md) |

---

## Quick Connect

### Claude Code

```bash
claude mcp add --transport http vibe-security https://vibesecurity.evios.app/mcp
claude mcp add --transport http mcp-gateway https://mcpgateway.evios.app/mcp
claude mcp add --transport http agent-inbox https://agentinbox.evios.app/mcp
claude mcp add --transport http sign-check https://signcheck.evios.app/mcp
claude mcp add --transport http cite-check https://citecheck.evios.app/mcp
claude mcp add --transport http pdf-to-json https://pdftojson.evios.app/mcp
claude mcp add --transport http cnc-quote https://cnc-quote.evios.app/mcp
```

### Cursor / VS Code / `mcp.json`

See [`mcp.json`](mcp.json) for all 7 servers, or add any individual server:

```json
{
  "mcpServers": {
    "vibe-security": {
      "type": "http",
      "url": "https://vibesecurity.evios.app/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

### Verify Any Endpoint Live

```bash
curl -sS -X POST https://vibesecurity.evios.app/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

---

## Tool Catalog

### [VibeSecurity](https://vibesecurity.evios.app) (`https://vibesecurity.evios.app/mcp`)

80-check external security scanner mapped to OWASP, SOC 2, ISO 27001, and PCI DSS v4.0.

- **Manifest:** [`servers/vibe-security/server.json`](servers/vibe-security/server.json)
- **MCP Server Card (SEP-1649):** https://vibesecurity.evios.app/.well-known/mcp/server-card.json
- **Auth & API Keys:** https://vibesecurity.evios.app/auth.md

| Tool | Description |
| --- | --- |
| `audit_app_security` | Run an 80-check security scan (58 instant perimeter/secret/DOM/DNS/ASM checks + 22 verified active BaaS/CVE/API probes) and track issue diffs. |
| `list_targets` | List your monitored targets with posture grades, open issue counts, tech stack, and verification status. |
| `list_open_issues` | List persistent open security issues across your targets with OWASP/SOC 2 tags, curl repro commands, and fixes. |
| `get_domain_verify_token` | Return your account's domain ownership verification token (DNS TXT, /.well-known/vibesecurity-verify.txt, or <meta>) for verified deep audits. |
| `list_security_checks` | List VibeSecurity's 80-check catalog mapped to OWASP Web/API/LLM, SOC 2 CC6/CC7, ISO 27001:2022, PCI DSS v4.0, and CWE. |

### [MCPGateway](https://mcpgateway.evios.app) (`https://mcpgateway.evios.app/mcp`)

Multi-server MCP edge proxy with Read-Only Guardrails, PII redaction, and audit logs.

- **Manifest:** [`servers/mcp-gateway/server.json`](servers/mcp-gateway/server.json)
- **MCP Server Card (SEP-1649):** https://mcpgateway.evios.app/.well-known/mcp/server-card.json
- **Auth & API Keys:** https://mcpgateway.evios.app/auth.md

| Tool | Description |
| --- | --- |
| `inspect_mcp_server` | Inspect a remote HTTP MCP server URL and return token count, latency, and findings. |
| `list_gateways` | List your configured MCPGateway edge proxy URLs and allowlists. |

### [AgentInbox](https://agentinbox.evios.app) (`https://agentinbox.evios.app/mcp`)

Disposable email inboxes and webhook catchers with server-side /wait OTP extraction.

- **Manifest:** [`servers/agent-inbox/server.json`](servers/agent-inbox/server.json)
- **MCP Server Card (SEP-1649):** https://agentinbox.evios.app/.well-known/mcp/server-card.json
- **Auth & API Keys:** https://agentinbox.evios.app/auth.md

| Tool | Description |
| --- | --- |
| `create_inbox` | Provision a fresh receive-only email address and paired /hook/:token webhook URL. Pro accounts support up to 720h (30-day) TTL and forwardWebhookUrl. |
| `list_inboxes` | List active disposable and persistent inboxes owned by this API key. |
| `wait_for_email` | Server-side long-poll (up to 25s) until a matching email arrives in inboxId. Returns extracted OTP code, verification links, SPF/DKIM/DMARC verdicts, and sanitized text without manual retry loops. |
| `wait_for_webhook` | Server-side long-poll (up to 25s) until an HTTP webhook payload arrives at the inbox's /hook/:token endpoint. |
| `get_latest_otp` | Immediately fetch the latest sanitized message, extracted OTP code, verification links, SPF/DKIM signals, and injection flags for an inboxId. |
| `list_webhook_events` | List HTTP webhook events captured by an inbox's paired /hook/:token URL. |

### [SignCheck](https://signcheck.evios.app) (`https://signcheck.evios.app/mcp`)

12-point agreement risk checker and modular SaaS, NDA, freelance, and SOW contract builder.

- **Manifest:** [`servers/sign-check/server.json`](servers/sign-check/server.json)
- **MCP Server Card (SEP-1649):** https://signcheck.evios.app/.well-known/mcp/server-card.json
- **Auth & API Keys:** https://signcheck.evios.app/auth.md

| Tool | Description |
| --- | --- |
| `check_agreement_risks` | Run a 12-point self-help commercial risk and missing-protection check on agreement text from a specified role (seller, buyer, employee, tenant, balanced). |
| `draft_modular_agreement` | Generate a fresh two-part modular agreement (1-Page Order Form + Standard Terms) or rewrite an existing draft. |
| `list_reviews` | List saved agreement risk reports for this account. |
| `list_drafts` | List saved modular agreement drafts for this account. |

### [CiteCheck](https://citecheck.evios.app) (`https://citecheck.evios.app/mcp`)

Deterministic citation verifier across OpenAlex, Crossref, arXiv, and PubMed + BibTeX fix.

- **Manifest:** [`servers/cite-check/server.json`](servers/cite-check/server.json)
- **MCP Server Card (SEP-1649):** https://citecheck.evios.app/.well-known/mcp/server-card.json
- **Auth & API Keys:** https://citecheck.evios.app/auth.md

| Tool | Description |
| --- | --- |
| `verify_citations` | Extract and deterministically verify up to 40 citations (DOIs, arXiv, PubMed PMIDs, BibTeX, plain-text APA/IEEE refs, URLs) against OpenAlex, Crossref, arXiv, and PubMed. Flags retracted papers, title mismatches, fabricated citations, and dead links, and returns fixedBibtex. |
| `export_fixed_bibtex` | Return canonical corrected BibTeX (.bib) for a previously completed checkId. |

### [PDFtoJSON](https://pdftojson.evios.app) (`https://pdftojson.evios.app/mcp`)

Schema-validated bank statement and invoice PDF extraction to verified JSON and CSV.

- **Manifest:** [`servers/pdf-to-json/server.json`](servers/pdf-to-json/server.json)
- **MCP Server Card (SEP-1649):** https://pdftojson.evios.app/.well-known/mcp/server-card.json
- **Auth & API Keys:** https://pdftojson.evios.app/auth.md

| Tool | Description |
| --- | --- |
| `extract_document_json` | Extract bank_statement, invoice, or custom_json from text or base64 page images with deterministic math verification. |
| `list_extractions` | List recent verified document extractions for this account. |
| `list_schemas` | List your saved custom JSON extraction schema templates and default webhook URLs. |

### [CNC Quote](https://cnc-quote.evios.app) (`https://cnc-quote.evios.app/mcp`)

CNC cycle-time calculator & 2D drawing GD&T/DFM extractor for milling and turning job shops.

- **Manifest:** [`servers/cnc-quote/server.json`](servers/cnc-quote/server.json)
- **MCP Server Card (SEP-1649):** https://cnc-quote.evios.app/.well-known/mcp/server-card.json
- **Auth & API Keys:** https://cnc-quote.evios.app/auth.md

| Tool | Description |
| --- | --- |
| `estimate_cnc_quote_math` | Free deterministic CNC cycle-time, billet/round-bar stock weight, buy-to-fly ratio, and multi-quantity unit pricing calculator for 3-axis/5-axis milling and 2-axis/mill-turn turning (0 credits, no API key needed). |
| `analyze_cnc_rfq` | Analyze commercial non-ITAR 2D CNC drawing text/RFQ notes (and optional 3D STEP geometry metrics) to extract alloy, GD&T tolerances, surface finish, threads/hardware, outside finishes, DFM risks, buyer clarification questions, and saved multi-quantity quote math (1 credit). |
| `list_quotes` | List saved CNC RFQ quotes for the authenticated shop account. |
| `get_shop_rates` | Retrieve the authenticated shop's saved hourly machine rates, setup minutes, material markup, tool wear, and target margin. |
| `update_shop_rates` | Save custom 3-axis, 5-axis, lathe, and programming hourly rates plus setup minutes and target margin for the authenticated shop. |

---

## Links & Support

- **Portfolio Hub:** https://evios.app
- **Terms of Service:** https://evios.app/terms
- **Privacy Policy:** https://evios.app/privacy
- **Agent Discovery Catalog (ARD):** https://evios.app/.well-known/ai-catalog.json
