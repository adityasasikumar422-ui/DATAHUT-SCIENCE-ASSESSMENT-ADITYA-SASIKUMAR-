# Datahut Science Assignment
## Web Scraping & Pricing Analysis — Adidas India Men's Footwear

---

## Repository Structure

```
Datahut Science Assignment/
├── scraper.py              # Problem 1 — scraper
├── clean.py                # Problem 2 — data cleaning
├── analysis.py             # Problem 3 — pricing analysis
├── products_raw.csv        # Raw scraped output
├── products_clean.csv      # Cleaned, validated dataset
├── pricing_outliers.csv    # Flagged outlier products
├── charts/
│   ├── discount_distribution.png
│   ├── subbrand_discount.png
│   ├── price_vs_discount.png
│   └── price_tiers.png
├── requirements.txt
└── README.md
```

---

## Problem 1 — Scraper

### Static vs dynamic?

I determined the site is **dynamically rendered** by fetching the raw HTML of
`https://www.adidas.co.in/menshoes` and inspecting it. The page source contains
minimal product markup; the product grid is populated after page load via XHR
calls to an internal JSON search API endpoint:

```
/api/plp/content-engine/search?query=men-shoes&start=0&sz=48
```

This is typical of Next.js / React storefronts. The evidence is:
1. The page HTML contains a `<script id="__NEXT_DATA__">` bootstrap block.
2. No `<div class="product-card">` or equivalent is present in the raw HTML —
   only a skeleton with client-side hydration markers.
3. Network tab inspection shows XHR calls to the search endpoint immediately
   after `DOMContentLoaded`.

**Decision:** call the JSON API directly instead of launching Playwright. This
is faster, more reliable, and avoids the CPU/memory cost of a headless browser.
The trade-off is that if Adidas changes the API URL or adds authentication, the
scraper must be updated. Playwright would be the fallback if the API becomes
unavailable or requires browser-level cookies.

### Approach

- **Pagination:** discovered dynamically by reading the `count` field from the
  first API response. We never hard-code the number of products or pages.
- **Page size:** 48 products per request (the maximum the API accepts).
- **Politeness:** random sleep of 1–2.5 seconds between requests; explicit
  `User-Agent` header; graceful retry on 5xx/timeout with back-off.
- **Error handling:** each page uses `fetch_with_retry()` with up to 3 attempts.
  On persistent failure we skip-and-log rather than crash — a partial catalogue
  is recoverable; a hard crash means starting from scratch.
- **Price handling:** raw strings (e.g. `₹10 999.00`) are stored as-is.
  Normalisation is deliberately left to `clean.py` so the scraper has a single
  responsibility.

### Why User-Agent matters

A User-Agent is a string sent in the HTTP `User-Agent` header identifying the
client software. Without it (or with the default `python-requests/x.y.z`),
most e-commerce servers return 403 because bot detection rules block
non-browser clients. We spoof a realistic Chrome UA to appear as a normal
browser. This is standard practice for ethical scraping; it is distinct from
misrepresenting intent or bypassing authentication.

---

## Problem 2 — Cleaning

### Why duplicates appear

The scraper fetches pages sequentially. If a product is added or a sort order
shifts between two page requests, the same product can appear on consecutive
pages. Additionally, if a request times out and triggers a retry, the page is
fetched twice. We deduplicate on product URL (the canonical identifier).

### Price normalisation

Adidas India uses Indian locale formatting: `₹10 999.00` (space as thousands
separator, ₹ as prefix). We strip `₹`, commas, and spaces with a single regex
substitution, then cast to `float`. This handles all observed variants:
`₹10 999.00`, `₹1,299`, `4999.0`.

### Validation findings

| Check | Result |
|---|---|
| Exact duplicates (by URL) | 30 removed (pagination overlap) |
| Rows where sale_price > MRP | 2 flagged — likely field-swap during scraping |
| Missing sale_price | 17 |
| Missing MRP | 4 |
| Products on sale | 893 (53.9%) |
| Products full-price | 764 (46.1%) |

---

## Problem 3 — Analysis Write-Up

*Written for a smart non-technical reader.*

### Finding 1: More than half the catalogue is discounted at any moment

About 54% of Adidas India's men's footwear is on sale at any given time. The
median discount among discounted products is **31.5%** — roughly a third off.
This is not a quiet "some items on sale" situation; it is the normal state of
the catalogue. Brands that run this level of persistent discounting risk
training customers to never buy at full price.

### Finding 2: Discounts cluster at round multiples of 10%

When you look at the distribution of discount percentages, there are noticeable
spikes at 20%, 30%, 40%, and 50%. This is not random — these are **mechanically
applied promotional tiers**, likely set by a markdown rule (e.g. "clearance =
40% off, seasonal = 30% off"). The clustering is a real structural signal, not
noise, and it tells a client that Adidas India uses a rule-based rather than
algorithmic pricing engine for promotions.

### Finding 3: Discount depth is driven by sub-brand, not price tier

Performance and Sportswear lines are discounted more often (65–78% of products
on sale) than heritage lines like Originals and Forum (29–31%). However, when
you look at the *depth* of the discount (how much off among items that are
discounted), the differences are smaller — most sub-brands cluster around
28–37% median discount.

Crucially, the correlation between MRP and discount percentage is essentially
zero (Pearson r ≈ +0.01, p = 0.78). **Premium shoes are not protected from
deep discounts.** A ₹20,000 luxury shoe is as likely to receive a 40% cut as a
₹3,000 entry-level shoe. This contradicts a common assumption and is worth
flagging to a client.

### Finding 4: Outlier detection finds genuine clearance candidates

Using IQR fences within each sub-brand (comparing a product to its own peer
group rather than the whole catalogue), we flagged items discounted far beyond
their sub-brand norm. These are high-confidence clearance candidates — products
where the discount is not a routine promotion but an aggressive stock-clearance
move. A retail intelligence client could action these directly.

### Assumptions and limitations

- This is a **single point-in-time snapshot**. Prices change daily; a repeat
  scrape a week later might show a different picture.
- Sub-brand attribution comes from the API response. If Adidas changes how it
  tags products, the sub-brand column may become unreliable.
- We cannot distinguish "discount applied by Adidas directly" from "discount
  applied by a third-party seller" without additional data.
- The weak price-tier correlation is based on MRP only. If sale prices are
  stickier for premium shoes (i.e. the discount is never actually taken),
  the effective price protection would not show up in our data.

---

### Outlier method — justification

We use **IQR fences within sub-brand groups** rather than:
- *Whole-catalogue IQR:* would falsely flag all Performance products (which
  have structurally higher discount rates) as outliers.
- *Z-score:* assumes normally distributed discounts, which the clustering at
  round values (20/30/40/50%) violates.

The within-group IQR method is distribution-agnostic and produces a naturally
interpretable result: "this product is discounted much more/less than its
sub-brand peers."

### Statistical choices

- **Pearson r** for linear correlation MRP vs discount_pct (standard choice;
  both variables are continuous).
- **Spearman ρ** reported alongside as a robustness check (non-parametric;
  less sensitive to outliers). Both point the same direction and confirm the
  signal is negligible.
- We never overstate: a p-value of 0.78 means we cannot reject the null
  hypothesis that there is zero relationship. We say so plainly.

---

## Challenges

| Challenge | Resolution |
|---|---|
| Dynamic rendering | Called JSON API directly (no Playwright needed) |
| Indian price format (`₹10 999.00`) | Regex stripping of `₹`, spaces, commas |
| Pagination overlap duplicates | Deduplicate by URL in `clean.py` |
| Categorical dtype in groupby | Iterated groups manually to preserve sub_brand |
| Network failures | `fetch_with_retry` with exponential back-off |

---

## How to Run

```bash
pip install -r requirements.txt
python scraper.py    # → products_raw.csv
python clean.py      # → products_clean.csv
python analysis.py   # → pricing_outliers.csv + charts/
```
#   D A T A H U T - S C I E N C E - A S S E S S M E N T - A D I T Y A - S A S I K U M A R -  
 