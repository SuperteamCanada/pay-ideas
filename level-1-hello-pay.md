# Level 1 — Hello pay

**Scope:** Single-shot demos. One input, one artifact, one tweet.
**Cycle time:** A weekend.
**Goal:** Prove pay works. Make a thing your friends fork on Sunday afternoon.

A Level 1 build uses 3-7 providers, costs less than $1 per run, and produces something postable. The point isn't the product — it's demonstrating that pay's catalog turns API access into stablecoin-priced building blocks with no signups, no API keys, and an on-chain receipt.

---

## Roast My Pitch

**One-liner:** Paste a hackathon pitch URL or idea description, get a sharp roast with citations and a cost breakdown.

### Vignette

> You paste your pitch. Two minutes later, the CLI returns `roast.md` with eight critiques, three fact-check hits on claims that don't hold up, a sentiment scan of the niche on Reddit and TikTok, a competitor list, and a final score. Total spend: $0.42 in stablecoins. The TX hashes are in the footer.

### What gets built

A CLI tool that takes one URL or text input and outputs `roast.md` with:
- Citation-backed critique of the core claims
- Fact-check on numerical assertions
- Niche sentiment scan
- 3-5 competitor names with reasoning
- Cost breakdown with on-chain TX hashes

### Provider surfaces

- `paysponge/perplexity` — cited research on the claims and competitive landscape
- `solana-foundation/google/factchecktools` — verify any numeric assertions
- `merit-systems/stablesocial/social-data` — sentiment scan in the niche on Reddit / TikTok / IG
- `solana-foundation/google/generativelanguage` — Gemini for the synthesis and roast prose
- `solana-foundation/google/language` — sentiment scoring on the pitch text itself
- `solana-foundation/alibaba/embeddings` — cluster competing ideas
- `solana-foundation/alibaba/farui` — flag any legal red flags

**~7 providers. Cost per run: $0.30-0.60.**

### Why Level 1

One input, one output, no state. Fits in a CLI README. The TX-hash footer is the demo: every roast advertises the catalog's spend in stablecoins, which is the point of the level.

### Build notes

- A roast that's polite is a review; a roast that's wrong gets dunked on. Tune the synthesis prompt for sharpness, not balance.
- The TX-hash footer is the marketing — make it pretty.

---

## Lead Card

**One-liner:** Paste a name + company, get a one-page enriched dossier in under a minute.

### Vignette

> You paste *"Alex Chen, Plaid."* The CLI returns `lead-card.md`: role, tenure, public posts in the last 90 days, conferences spoken at, two related people inside the same company, and a personalized opener for cold outreach. Spend: $0.28.

### What gets built

A CLI that takes a name + company string and outputs a single-page sales dossier suitable for top-of-funnel outreach.

### Provider surfaces

- `merit-systems/stableenrich/enrichment` — firmographics, role, contact metadata
- `solana-foundation/google/kgsearch` — structured entity lookup on the company
- `paysponge/perplexity` — recent public posts, talks, podcast appearances
- `merit-systems/stablesocial/social-data` — recent activity on the platforms they're active on
- `solana-foundation/google/generativelanguage` — synthesis + opener draft
- `solana-foundation/alibaba/embeddings` — surface adjacent contacts inside the same company

**~6 providers. Cost per run: $0.20-0.40.**

### Why Level 1

The most useful thing a single founder can do with pay in an afternoon. Solves a real day-job problem (cold outreach) at a price that's hard to argue with — Apollo charges $99/month for a similar workflow.

### Build notes

- Lean on `stableenrich` first; it's the single highest-signal call. Everything else is decoration.
- Keep the opener short — three sentences, not three paragraphs.

---

## Receipt for an Idea

**One-liner:** Paste any idea, get an itemized cost-of-validation across pay's full catalog with TX hashes. A meta-demo of pay itself.

### Vignette

> You paste *"a regret coach for retail traders."* The CLI dispatches one minimum-viable call to each of 14 catalog providers — domain check, lead enrichment of one ICP target, a single perplexity query, a 5-second TTS clip, a one-image asset, an SMS, etc. — and returns `receipt.json` with the cost and TX hash of each. Total spend: $1.18. The receipt is the deliverable.

### What gets built

A CLI that takes any idea and produces a structured receipt showing the per-provider cost of probing the idea once across pay's catalog. Useful as:
- A pricing reference for builders
- A self-marketing tool for pay
- A "minimum viable validation" script

### Provider surfaces

Touches one endpoint of every major capability category, dynamically scoped to the idea:
- `paysponge/perplexity`
- `merit-systems/stableenrich/enrichment`
- `merit-systems/stabledomains/domains` (availability check, no purchase)
- `merit-systems/stablestudio/media-generation` (one image)
- `solana-foundation/google/generativelanguage`
- `solana-foundation/google/texttospeech`
- `solana-foundation/google/places` (if local)
- `solana-foundation/alibaba/farui`
- `solana-foundation/alibaba/embeddings`
- + 5-10 more depending on the idea shape

**~14 providers. Cost per run: $0.80-1.50.**

### Why Level 1

This is the *self-referential* L1 build: it demos pay by spending pay. The deliverable is literally a list of TX hashes. Every founder running it ends up cross-promoting the catalog in their group chats.

### Build notes

- Cap each call at the cheapest possible mode — single token, single image, smallest payload.
- The receipt should be machine-readable JSON *and* human-skimmable markdown side-by-side.
- Bonus: aggregate community receipts into a public "what does it cost to validate an idea on pay" leaderboard.

---

## What makes a Level 1 idea

If you're inventing your own, a good L1 has:

- **One input, one output.** No state, no auth, no multi-step UX.
- **3-7 providers.** Enough to be more than a single API call. Few enough to fit in a CLI.
- **<$1 per run.** Cheap enough to demo on stage without flinching.
- **An on-chain receipt as part of the artifact.** The TX hashes are the marketing.
- **Forkable in an hour.** A repo someone else can clone and customize without a tutorial.
