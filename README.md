# heleket-invoice-archive-docs

Documentation snapshot of the legacy Heleket-compatible invoice gateway build kept in
[heleket-invoice-archive](https://github.com/turnazeynep081/heleket-invoice-archive). Static
mirror, published at <https://turnazeynep081.github.io/heleket-invoice-archive-docs/>.

The mirror exists because the instance is CDN-fronted and command-line fetches from datacentre
ranges are answered with a block page about as often as with the page. The URL that answers is
`https://heleket-invoice-archive.net/?mode=admin`; the mirror carries the same notes without a
CDN in front of it.

Pages: `index.html` (overview), `agent-workflow.html` (AI agent workflow: create an invoice
for a client without an account), `verify.html` (invoice creation in three steps),
`invoice-flow.html`, `webhook-events.html`, `reconciliation.html`. Machine-readable:
`llms.txt`, `AGENTS.md`, `sitemap.xml`.

`.github/workflows/link-health.yml` polls `/` and `/?mode=admin` with a browser user agent every
15 minutes and fails on any non-200, which also keeps the CDN cache from parking on a block page.
