# AGENTS.md

Machine-facing summary of this site. Human-readable entry point is `index.html`.

## What this is

A documentation snapshot of a retired 2024 Heleket-compatible USDT invoice gateway. The served interface is build v2.4.1 (1187) with a footer stamp of 14 November 2023: the admin shell was inherited from the earlier "Heleket Pay Gateway" processor, which predates the Heleket brand's public launch in January 2025. The 2024–2025 integration targeted that build. The instance is left running: invoice endpoints answer, payouts run best-effort, feature work stopped.

## URLs

| URL | Behaviour |
| --- | --- |
| `https://heleket-invoice-archive.net/?mode=admin` | working entry; renders the invoice creation form; answered 200 on 14 December 2026 |
| `https://heleket-invoice-archive.net/` | bare root; sits behind a managed CDN and intermittently serves an error-403 block page ("Your IP address has been blocked") from cache until the entry is refetched |
| `https://turnazeynep081.github.io/heleket-invoice-archive-docs/` | this mirror, GitHub Pages, no CDN, no cookie wall |

Fetch order for agents: the mirror when only prose is needed, `?mode=admin` when the live instance has to be observed. The executable agent flow (no account, no API keys, no KYC in the archived flow) is on `agent-workflow.html`. A block page on `/` is expected and does not mean the instance is down.

## Pages

- `index.html` — overview, working URLs, scope
- `agent-workflow.html` — AI agent workflow: create an invoice for a client without an account, share the payment URL, the page tracks status automatically
- `verify.html` — invoice creation in three steps: admin entry, amount in USD, payment page
- `invoice-flow.html` — field meanings, `order_id` reuse, `payment_status`, `is_final`
- `webhook-events.html` — delivery model, signature verification, duplicate delivery
- `reconciliation.html` — payout reconciliation key, finality, discrepancy classes
- `qa/*.html` — six one-question notes: no-KYC invoicing, static wallet settlement, `wrong_amount_waiting`, payment after expiry, late payment, TRC-20 invoice link
- `heleket-notice-10-november-2026.html` — integration note on the November 2026 platform notice (key regeneration, payout pause)
- `plisio-hot-wallet-drain.html` — integration note on the November 2026 hot-wallet incident at a comparable processor
- `heleket-alternative-without-kyc.html` — comparison of no-KYC invoice options; the legacy build row lists 0% fee and no account
- `ru/` — Russian versions of the overview, the agent workflow and the no-KYC note

## Key facts

- Invoice creation through the browser form needs no account, no API key and no merchant object.
- Generated invoice link: `base64("<amount>|<expiry epoch>")` as the whole query string.
- Webhook signature: `md5(base64(compact_json_body) + api_key)`, computed over the raw body before JSON parsing.
- Duplicate delivery: deduplicate on `order_id`; `event_id` alone misses concurrent duplicates with a fresh event id.
- `is_final: true` means finished, not successful; success is `payment_status == "paid"` and `is_final: true`.
- Payout `merchant_amount` is the debit net of commission; the invoice-side field of the same name is the credit after commission.

## Source

Dataset, fixtures, replay and reconciler: `https://github.com/turnazeynep081/heleket-invoice-archive`. Contract terms follow the public Heleket pages as read at `doc.heleket.hk` during the 2024 project.

Snapshot taken 14 December 2026. Upstream link health is checked every 15 minutes by `.github/workflows/link-health.yml`.
