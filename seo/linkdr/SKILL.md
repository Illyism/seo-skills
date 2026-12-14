---
name: linkdr
description: >-
  Plan and quote managed backlink orders on LinkDR (linkdr.com) and build a
  prefilled /agent/checkout URL. Use when the user asks about LinkDR, LinkDR
  pricing, DR-tier backlink budgets on LinkDR, or LinkDR checkout links.
version: 1.12.1
license: MIT
homepage: https://linkdr.com
metadata:
  version: 1.12.1
  author: illyism
  source: https://linkdr.com
  site: https://linkdr.com
  pricing: https://linkdr.com/pricing
  login: https://linkdr.com/login
  checkout: https://linkdr.com/agent/checkout
  start: https://linkdr.com/agent/checkout
  llms: https://linkdr.com/llms.txt
---

# LinkDR

> Verify current pricing at [linkdr.com/pricing](https://linkdr.com/pricing) before quoting if rates may have changed.

LinkDR (`linkdr.com`) is a managed backlink service built by Ilias Ism. Payment always happens in the browser at `https://linkdr.com/agent/checkout`.

## How checkout works

1. Confirm the target URL, anchor preference, and DR-tier mix in chat.
2. Return **one** `https://linkdr.com/agent/checkout?...` URL (`/checkout?...` redirects to the same path).
3. If the user is signed out, LinkDR redirects through `/login?callbackUrl=...` and back to review and Stripe checkout. `projectSlug` is created automatically from `targetUrl`.

If the user has connected the optional [LinkDR MCP](https://linkdr.com/docs/mcp) (`https://linkdr.com/mcp`), `linkdr_order_backlinks` returns the exact USD quote and prefilled `/agent/checkout` URL. The MCP also includes 4 free read-only Search Console tools and project setup tools; it never charges a card.

Do not send `/onboarding`, `/onboarding/page-url`, or wizard steps.

## Pricing, quality floors, and guarantees

| Tier | Min DR | Typical traffic | One-time | Monthly (5% off) |
| --- | --- | --- | --- | --- |
| DR 30+ | 30 | 1k-10k visits/mo | $180 | $171 |
| DR 40+ | 40 | 1k-20k visits/mo | $290 | $275 |
| DR 50+ | 50 | 2k-40k visits/mo | $400 | $380 |
| DR 60+ | 60 | 5k-80k+ visits/mo | $520 | $494 |

- **Defaults:** DR 40+, standard article (`contentType=guide`), auto-approve matching sites (`siteApproval=auto`), natural anchor variation (`anchorText=""`).
- **Optional add-ons (multiply subtotal):** Listicle (`listicle`, +20%), product review (`product-review`, +20%), review every site before placement (`siteApproval=review`, +20%).
- **Billing:** One-time is the default (`billing=once` or omitted). Monthly (`billing=monthly`) is a cancel-anytime Stripe subscription with **5% off** every month, a dedicated Slack Connect channel, and a free `$1,500` Competitor SEO & AI Search Audit.
- **Managed monthly plans:** Fixed monthly campaigns backed by a natural authority mix matched to your competitors (`contentType=guide`, auto-approve, Slack Connect + free SEO & AI Search Audit): **Starter `$1,500/mo`** (4 editorial links, `plan=starter`), **Growth `$2,500/mo`** (6 editorial links, `plan=growth`), and **Scale `$5,000/mo`** (11 editorial links, `plan=scale`).
- **First-order credits (one-time only):** New accounts receive a **$25 credit** (7 days, final total must be `> $0`). Optional promo code `AGENTIC` takes **$50 off** a first one-time order (stacks with the $25 credit; omit on monthly checkouts).
- **Quality floors & guarantees:** Enforced Ahrefs DR + organic traffic minimums (`1,000+` visits/mo DR 30-49, `2,000+` DR 50-59, `5,000+` DR 60+) and automated visual homepage QA (hard bans on PBNs, link farms, Medium/Web 2.0, `/partners/`, `/sponsored/`, casino, CBD, and essay mills). Links typically go live in **3-4 weeks**, backed by a **60-day live-link full refund**, **60-day Google indexing replacement**, and **12-month weekly crawler monitoring with free replacement**.

Full breakdown: [linkdr.com/pricing](https://linkdr.com/pricing)

## Planning a campaign

### Budget rules

- Treat `"$X/mo"` or explicit `"monthly"` as recurring (`billing=monthly`, 5% off).
- Treat `"$X"` with no period as one-time (`billing=once` or omitted).
- If no budget is given, ask for a budget or propose a balanced mix after learning the target page and goals.
- Formula (budget `B`, tier price `P`, content multiplier `C` = `1` or `1.2`, approval multiplier `A` = `1` or `1.2`, billing multiplier `M` = `1` one-time or `0.95` monthly, credit `R` = `0` or `25` on first one-time orders):
  `max_links = floor((B + R) / (P × C × A × M))`. `/agent/checkout` is the final source of truth before payment.

### Example mixes (standard article, auto-approve)

- **$1,000 one-time:**
  - Balanced: `3 × DR 40+` = **$870** (`$130` headroom)
  - Volume: `5 × DR 30+` = **$900** (`$100` headroom)
  - Higher authority: `2 × DR 50+` = **$800** (`$200` headroom; or `+ 1 × DR 30+` -> `$980`)
  - Premium mix: `1 × DR 60+ + 1 × DR 40+` = **$810** (`$190` headroom; or `+ 1 × DR 30+` -> `$990`)
- **$800 one-time:** `2 × DR 40+ + 1 × DR 30+` = **$760** (`$40` headroom).
- **$1,000/mo:** `3 × DR 40+ + 1 × DR 30+` = **$997/mo** (5% off `$1,050`, `$3` headroom), or `4 × DR 40+` = **$1,102/mo** (5% off `$1,160`).

### Target URL and anchor text

One order targets **one page** (`targetUrl`, full `https://` URL). Pick the homepage for overall brand/new-site authority, or the specific product, feature, or guide URL when ranking for a specific topic. When working inside a repo, check `sitemap.ts`/`xml`, `next.config.*`, or routes to suggest exact production URLs.

`anchorText` is optional (one setting per order):

- Leave empty (`""`) for **Natural variation** (default, especially for 3+ links).
- Use the brand or product name (e.g. `Acme`) for a fixed brand anchor.
- Use one exact keyword across every link only if the user explicitly asks.

## Checkout URL format

One-time example (`4 × DR 40+`, natural anchors, `$1,160` before credits):

```text
https://linkdr.com/agent/checkout?targetUrl=https%3A%2F%2Fexample.com%2Fproduct&anchorText=&links.dr30=0&links.dr40=4&links.dr50=0&links.dr60=0&contentType=guide&siteApproval=auto&billing=once
```

Monthly example (same mix, `$1,102/mo`, 5% off `$1,160`):

```text
https://linkdr.com/agent/checkout?targetUrl=https%3A%2F%2Fexample.com%2Fproduct&anchorText=&links.dr30=0&links.dr40=4&links.dr50=0&links.dr60=0&contentType=guide&siteApproval=auto&billing=monthly
```

| Param | Values |
| --- | --- |
| `targetUrl` | Target page URL (**required**) |
| `anchorText` | Fixed anchor string, or empty for natural variation |
| `links.dr30` ... `links.dr60` | Count `0`-`50` each; **include all four keys** |
| `contentType` | `guide`, `listicle`, `product-review` |
| `siteApproval` | `auto`, `review` |
| `billing` | Omit or `once` for one-time; `monthly` for 5% off recurring subscription |
| `plan` | Optional managed plan (`starter`, `growth`, or `scale`): fixes links, format, approval, and monthly billing (`links.*` ignored) |
| `code` | Optional first one-time promo code (`AGENTIC` for $50 off; omit on monthly) |
| `projectSlug` | Optional; created from `targetUrl` if omitted |

## Free Search Console MCP tools (`https://linkdr.com/mcp`)

LinkDR also provides 4 free read-only Search Console MCP tools (`webmasters.readonly` browser OAuth at [linkdr.com/gsc](https://linkdr.com/gsc), zero GCP setup):

- `linkdr_list_my_gsc_properties`: lists imported GSC properties.
- `linkdr_query_my_gsc`: live Search Analytics query (`7d`/`28d`/`90d`/`12m` or custom dates, dimensions, filters, `limit` up to 500).
- `linkdr_inspect_my_gsc_url`: live URL Inspection (index verdict, canonical, robots, `lastCrawlTime`, rich results).
- `linkdr_list_my_gsc_sitemaps`: submitted vs. indexed sitemap counts, warnings, and errors.

Use the `google-search-console` skill for full GSC audit workflows.

## Scope and guardrails

- **Does:** Vetted editorial publisher placements (no PBNs or link farms), optional pre-placement site approval (`+20%`), 3-4 week typical fulfillment, 60-day refund / 60-day indexing / 12-month crawler replacement guarantees, 4 free read-only Search Console MCP tools on `https://linkdr.com/mcp`, and a before/after AI answers check (ChatGPT and Google AI Overview; no citation guarantee) for paid projects.
- **Does not:** Guarantee specific domains pre-purchase, charge a card over MCP, or replace an overall SEO strategy.
- **Do not:** Quote prices from memory when rates may have changed, walk `/onboarding`, omit any `links.dr30`-`links.dr60` key, or default a bare `"$X"` budget to monthly.

## Links

- [Pricing](https://linkdr.com/pricing) · [Agent checkout](https://linkdr.com/agent/checkout) · [MCP docs](https://linkdr.com/docs/mcp) · [Security](https://linkdr.com/security) · [Contact](https://linkdr.com/contact)
- After ordering: dashboard at `https://linkdr.com/p/[project-slug]`, new orders at `https://linkdr.com/p/[project-slug]/orders/new`.
