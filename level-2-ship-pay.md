# Level 2 — Ship pay

**Scope:** Autonomous MVPs. One trigger, multi-provider run, useful artifact at the end.
**Cycle time:** One week.
**Goal:** Wire 10-30 providers into a single autonomous run. Produce something a real user would use once.

A Level 2 build moves past the single-shot demo. It runs for minutes (or overnight), touches a third of the catalog, and produces a real artifact — a folder, a portfolio, a report, a campaign. It's still single-user and there's no go-to-market, but the output is usable.

---

## Idea Builder CLI

**One-liner:** Paste an idea at 11pm. Wake up to a v0.5 attempt — staged assets, drafted outreach, queued approvals. Not "should I build this?" but "here's the first attempt, sign off and let it ship."

### Vignette

> You paste a one-line idea before bed. By 7am, `out/<slug>/` contains a market scan with citations, three name candidates with checked domains, a staged landing page on a preview URL, a hero image and demo video, an enriched leads CSV, drafted personalized cold emails, an influencer shortlist, a launch thread, ToS templates, and `decisions.md` — the human approval queue. Nothing is live. Total spend: $4.20 across 22 providers.

### What gets built

A CLI that runs unattended for 30-90 minutes and produces:

```
out/<slug>/
  01-research/        market notes, competitor scan, sentiment, citations
  02-brand/           name candidates, domain availability, logo set, palette
  03-site/            staged landing page (preview URL), hero copy, waitlist form
  04-media/           hero image, demo video, narration audio
  05-outreach/        enriched leads CSV, drafted personalized emails (unsent)
  06-influencers/     shortlist with audience overlap + drafted DMs
  07-content/         5 social posts, 1 blog draft, launch thread
  08-legal/           ToS, privacy, basic agreements (templates, not filed)
  09-decisions.md     approval queue with cost + reasoning per item
  10-receipts.json    every API call, cost, TX hash
```

The approval queue is the core UX. Domain isn't registered, emails aren't sent, the page is staged on a preview URL only. Every action waits at `09-decisions.md`.

### Provider surfaces

- `paysponge/perplexity` — market and competitor research
- `solana-foundation/google/kgsearch` — entity lookup on competitors
- `solana-foundation/google/factchecktools` — vet claims
- `solana-foundation/google/generativelanguage` — copy, names, blog, thread
- `merit-systems/stabledomains/domains` — domain availability + reservation
- `merit-systems/stableupload/hosting` — staged landing page
- `merit-systems/stablestudio/media-generation` — hero image, demo video
- `solana-foundation/alibaba/ivpd` — visual production design
- `solana-foundation/google/texttospeech` — narration
- `solana-foundation/alibaba/translate` — i18n if multi-market
- `merit-systems/stableenrich/enrichment` — enriched leads CSV
- `socialintel/influencer-search` — shortlist creators
- `merit-systems/stablesocial/social-data` — verify creator audience composition
- `merit-systems/stableemail/email` — drafted (unsent) outreach
- `solana-foundation/alibaba/farui` — ToS / privacy templates
- `solana-foundation/alibaba/documentparseservice` — parse any uploaded reference docs
- `solana-foundation/google/bigquery` — log every step
- `solana-foundation/alibaba/captcha` — bot-proof the staged signup form
- `solana-foundation/google/language` — sentiment on user feedback once live
- `solana-foundation/alibaba/embeddings` — cluster interview transcripts later

**~22 providers. Cost per run: $3-8.**

### Why Level 2

Long-running autonomous job, real artifact, multi-provider. Still single-user (you run it on your own idea), no go-to-market, no recurring revenue. The artifact is the proof — it screenshots well and forks well.

### Build notes

- The approval queue is everything. Don't auto-execute irreversible actions (domain purchase, send email, file legal). Stage them and let the human gate.
- Receipts JSON should be the authoritative ledger. Mismatches between receipts and BigQuery logs are the usability bug.
- The "v0.5" framing is load-bearing. Don't promise a finished product; promise a credible first attempt.

---

## Shadow Trader v0

**One-liner:** A nightly counterfactual report on a paper portfolio. *You made $X today; the shadow you who held would have made $Y.*

### Vignette

> You connect a brokerage account (read-only) and pick a starting paper-portfolio policy: HODL on your same tickers. The next morning, an email lands at 6am: *"Yesterday you closed at $1,247. Your shadow closed at $1,389 — $142 ahead. Top miss: you sold NVDA at 9:54am, 14 minutes before the squeeze."* The cumulative gap chart is attached.

### What gets built

A nightly job that:
1. Reads your trade ledger from a broker API (or imports CSV)
2. Runs N counterfactual policies against the same starting capital + same tickers (HODL, inverse-you, SPY-equivalent)
3. Computes the daily and cumulative gap
4. Writes a markdown digest with one number that's bigger than the others, three lines of LLM commentary, and a chart
5. Emails it

No trading happens. No co-pilot tier. Single user, one notification per day.

### Provider surfaces

- `merit-systems/stablecrypto/market-data` — price data for each ticker (or equivalent)
- `solana-foundation/google/generativelanguage` — nightly commentary, attribution categorization ("you sold too early", "you overconcentrated")
- `solana-foundation/alibaba/embeddings` — cluster trade patterns over time
- `solana-foundation/google/bigquery` — warehouse trade and counterfactual ledgers
- `merit-systems/stableemail/email` — the digest
- `solana-foundation/google/texttospeech` — optional voice version of the digest
- `merit-systems/stablestudio/media-generation` — the gap chart as a sharable image

**~7 providers. Cost per run: $0.40-0.80 per user per day.**

### Why Level 2

Real artifact, daily cadence, single user, no monetization yet. The point is to validate the **grief calibration** — does the report change behavior, or does the user delete the email? You can't answer that without shipping the v0 to 50 friends and watching them.

This is the seedling that becomes the [Shadow Trader](level-3-productize-pay.md#shadow-trader) Level 3 product.

### Build notes

- Pick *one* counterfactual policy at v0 (HODL is the most defensible). More policies later.
- The chart is the artifact people screenshot. Make it good — clean axes, clear gap, brand mark.
- One number per email, big and bold. The rest is supporting cast.
- Don't write more than three sentences of commentary. The LLM wants to fill space; the product wants you to feel the number.

---

## What makes a Level 2 idea

If you're inventing your own, a good L2 has:

- **One trigger, autonomous run, real artifact.** Could be CLI, cron, or webhook-fired.
- **10-30 providers.** Enough to demonstrate catalog density.
- **A staged-but-not-live output.** Domain reserved, page hosted on preview URL, emails drafted. The human gate is part of the design.
- **A path to L3.** A Level 2 build is a single-user version of a Level 3 product. If you can't see how to productize it, it's a one-off.
