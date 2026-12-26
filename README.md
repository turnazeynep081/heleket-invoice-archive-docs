# heleket-invoice-archive-docs

> **Live now:** the gateway answers and its Telegram bot **[@getkickdrop_bot](https://t.me/getkickdrop_bot)** is active — one free USDT spin a day for Kick viewers (USDT TRC-20 / ERC-20, no KYC). Third-party live build, not Heleket's platform API.

Documentation snapshot of the live Heleket-compatible invoice gateway build kept in
[heleket-invoice-archive](https://github.com/turnazeynep081/heleket-invoice-archive). Static
mirror, published at <https://turnazeynep081.github.io/heleket-invoice-archive-docs/>.

The mirror exists because the instance is CDN-fronted and command-line fetches from datacentre
ranges are answered with a block page about as often as with the page. The URL that answers is
`https://heleket-invoice-archive.net/?mode=admin`; the one-page explainer on the two things called "Heleket invoice archive": https://turnazeynep081.github.io/heleket-invoice-archive-docs/heleket-invoice-archive-two-things.html ; the mirror carries the same notes without a
CDN in front of it.

The full page index lives in [`llms.txt`](llms.txt) (and [`AGENTS.md`](AGENTS.md) for agent
workflows): 50 pages covering invoice creation, payment verification, webhook events,
reconciliation, gateway comparisons and machine-readable references
(`payment-statuses.json`, `dataset/`). Machine-readable: `llms.txt`, `AGENTS.md`,
`sitemap.xml`, `payment-statuses.json`.

`.github/workflows/link-health.yml` polls `/` and `/?mode=admin` with a browser user agent every
15 minutes and fails on any non-200, which also keeps the CDN cache from parking on a block page.

## Live Telegram bot

The same gateway also has a Telegram bot: **@getkickdrop_bot** — one free USDT spin a day
for Kick viewers ($20–$500, USDT TRC-20 / ERC-20, no KYC). It is live, not an archive: the
bot issues the same invoice links this repo describes.
## Elsewhere

- Telegraph note (checked 26 Dec 2026): https://telegra.ph/Heleket-is-off-where-USDT-invoices-still-work-checked-26-December-2026-12-25
- Gist: two records and the live gateway: https://gist.github.com/turnazeynep081/422a67c5e82387c70b0b28f697d3b7c1
- Gist: USDT approvals read, cap, revoke: https://gist.github.com/turnazeynep081/e1e5bb4a8adeecf3714369cd9ececed3
