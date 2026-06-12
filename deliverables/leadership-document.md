# WooCommerce MCP Connector
## Leadership Briefing Document

**Author:** Himanshu Raturi
**Date:** 12 June 2026
**Version:** 1.0.0
**Classification:** Internal — Leadership Review

---

## 1. Executive Summary

We built and shipped a **private AI connector** that lets any Agent Studio agent safely read — and optionally act on — a live WooCommerce merchant store.

The connector exposes 13 well-defined tools (actions) shaped as a **Model Context Protocol (MCP) server** — the industry-standard format that modern AI hosts understand natively. It is deployable across four surfaces: local AI assistants, Razorpay Agent Studio (hosted), Claude as a custom connector, and a no-code web console for merchants who need no AI or API key at all.

**Current Status: Shipped.** 110 automated tests pass. Verified live against a real WooCommerce store. No-code console demonstrated pulling live product data.

---

## 2. Why This Matters

| Problem | Impact |
|---|---|
| Indian SMBs run stores on WooCommerce (2M+ stores globally) | Large addressable merchant base |
| AI agents cannot read order/inventory data without a purpose-built connector | Agents are blind to store context |
| Existing integrations require developer setup or costly third-party middleware | High friction for small merchants |
| No safe write guardrails means agents can accidentally delete or corrupt store data | Compliance and trust risk |

**Our connector solves all four.** It gives agents store visibility, requires zero developer skill for merchants via the web console, and ships with write-protection on by default.

---

## 3. What Was Built — At a Glance

### 13 Tools Across 3 Domains

```
ORDERS            PRODUCTS / INVENTORY       CUSTOMERS
─────────────     ──────────────────────     ──────────────
list_orders       list_products              search_customers
get_order         get_product                get_customer
search_orders     search_products
                  list_product_variations

WRITE TOOLS (off by default, opt-in)
────────────────────────────────────
add_order_note    update_order_status    create_product    create_order
```

> Write tools require an explicit environment flag (`WOO_ALLOW_WRITES`) **plus** a confirm step in the web console. A read-only API key is the recommended second lock.

---

## 4. Four Delivery Surfaces — One Core

```
┌────────────────────────────────────────────────────────────┐
│                    SHARED CORE (built once)                │
│  • 13 tool definitions    • Input validation               │
│  • WooCommerce client     • Response shaping & trimming    │
│  • Auth & throttle        • Retries, deadlines, redaction  │
└───────────────────┬────────────────────────────────────────┘
                    │
        ┌───────────┼───────────┬─────────────┐
        ▼           ▼           ▼             ▼
   LOCAL HOST   AGENT STUDIO  CLAUDE      NO-CODE
   (stdio)      (HTTP/multi-  (OAuth 2.1  WEB CONSOLE
                 tenant)       + PKCE)    (merchant UI)
```

| Surface | Who Uses It | Auth |
|---|---|---|
| Local (stdio) | Developers, Claude Desktop, Cursor | Env / settings file |
| Remote HTTP | Razorpay Agent Studio | Per-request credentials |
| Connect (OAuth) | Claude custom connectors | OAuth 2.1 + PKCE |
| Studio Console | Non-technical merchants | Store key in browser |

---

## 5. Security & Guardrails

**Guardrails by omission** — the most dangerous actions simply do not exist in the tool set:

| Action | Available? | Reason |
|---|---|---|
| Read orders, products, customers | ✅ Yes | Core use case |
| Add order note / set status | ✅ Opt-in | Safe, reversible |
| Create product / order | ✅ Opt-in | Explicit merchant intent |
| Delete orders, products, customers | ❌ Never | Irreversible; out of scope |
| Issue refunds | ❌ Never | Financial action; requires human |
| Edit existing products | ❌ Never | Prevents accidental overwrites |
| Bulk operations | ❌ Never | 100-item max per call (WordPress limit) |

Additional protections:
- **Credentials never appear** in tool results, logs, or errors — automated negative-auth test confirms this.
- **HTTPS enforced** — plain-HTTP stores are rejected at startup.
- **Store-originated text** (descriptions, notes, addresses) treated as untrusted data, never as instructions.
- **Token discipline** — responses trimmed to agent-relevant fields; oversized results truncated with an explicit flag so the model is never flooded.

---

## 6. Technical Reliability

### Rate-Limit & Retry Strategy

```
Request → Serial queue (min interval) → WooCommerce API
              ↓
         429 / 502 / 503 / 504 / Network error?
              ↓
         Exponential backoff + jitter + honour Retry-After header
              ↓
         Per-call deadline → Fail-fast with actionable error
```

> Writes retry **only on 429** — a timed-out write may have already applied.

### Engineering Footprint

| Item | Detail |
|---|---|
| Runtime | Node.js 20, TypeScript |
| Dependencies | 3 runtime packages |
| Test coverage | 110 automated cases across 10 test files |
| Container | Docker image included |
| Machine-readable spec | `docs/tool-spec.json` (drift-tested) |

---

## 7. Scope Boundaries

### In Scope ✅
- Reading orders, products/inventory (incl. per-variation), registered customers
- Finding customer orders by email (registered **and** guest)
- Four opt-in write actions
- Auth, rate-limit handling, token discipline, secret redaction
- Four delivery surfaces, machine-readable spec, test suite, container image, full documentation

### Out of Scope ❌
- Refunds; editing or deleting existing records
- Coupons, tax zones, shipping settings, plugins
- Analytics / reports (WooCommerce's analytics API is private)
- Webhooks / real-time events (pull-only)
- Multiple stores per session
- Managed hosting / monitoring / SLA (deployment is documented, operated by user)

---

## 8. How to Run (Merchant Pilot)

**Minimum requirements:**
- A WooCommerce store with REST API enabled
- A computer with Node.js 20+

**Three commands to install:**
```bash
npm ci           # install
npm run build    # compile
# copy settings file → fill in store URL, key, secret
```

**Start the no-code console (lowest friction):**
```bash
npm run start:studio
```
Opens a browser dashboard — the merchant enters their store credentials once, then uses point-and-click forms to list orders, check inventory, search customers. No AI, no API key, no per-use cost.

---

## 9. Journey & Adaptations

| Step | What Was Done |
|---|---|
| 1 | Chose WooCommerce as the Indian SMB target; defined the agent use case |
| 2 | Built the core: auth, request pacing, retries, secret-hiding, response shaping |
| 3 | Built 9 read tools, then 4 opt-in write tools |
| 4 | Published live tool menu + committed `tool-spec.json` + drift test |
| 5 | Wrote the capabilities rulebook (`docs/CONNECTOR.md`) |
| 6 | Added four delivery surfaces in sequence |
| 7 | 110 automated tests + live smoke run against a real store |
| 8 | Produced full documentation set (PRD, Tech Spec, Scope, Runbook, Build Guide, Executive Summary) |

**Key adaptation:** When corporate-firewall TLS interception and missing AI API keys blocked certain paths, the web console was deliberately designed to require **neither** — it always works.

---

## 10. Document Index

| Document | Purpose |
|---|---|
| `README.md` | Setup, run commands, overview |
| `docs/EXECUTIVE_SUMMARY.md` | One-page stakeholder summary |
| `docs/PRD.md` | Product requirements |
| `docs/TECH_SPEC.md` | Technical specification |
| `docs/SCOPE.md` | Full in/out-of-scope list |
| `docs/CONNECTOR.md` | Agent capabilities rulebook |
| `docs/RUNBOOK.md` | Step-by-step setup + troubleshooting |
| `docs/REMOTE.md` | Agent Studio + Claude connector setup |
| `docs/STUDIO.md` | No-code web console guide |
| `docs/BUILD_GUIDE.md` | Plain-English build guide (non-technical) |
| `docs/architecture.svg` | Architecture diagram |
| `docs/tool-spec.json` | Machine-readable tool contract |

---

## 11. Recommendation to Leadership

This connector is **production-ready for a merchant pilot**. The recommended next steps are:

1. **Pilot** — onboard 3–5 Indian WooCommerce SMBs via the no-code console; no AI or hosting cost required for initial validation.
2. **Agent Studio integration** — deploy the remote HTTP surface and wire it into Agent Studio as the first private connector in the merchant tooling category.
3. **Expand write surface** — based on pilot feedback, consider adding refund initiation (with human-in-the-loop approval) as the next write tool.
4. **Generalise the pattern** — the four-surface, one-core architecture is reusable; the next merchant connector (Shopify, Meesho, Dukaan) inherits the same skeleton.

---

*Document prepared by Himanshu Raturi · 12 June 2026*
