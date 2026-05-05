# Level 3 — Productize pay

**Scope:** Full products with go-to-market and recurring revenue.
**Cycle time:** One quarter.
**Goal:** Real users, retained, paying. The catalog isn't the demo anymore — it's the engine.

A Level 3 build is a SaaS-shaped product (or its agent-economy equivalent: micropayment-metered, no-signup, x402-gated). It uses 15-30 providers continuously, has multi-user state, and can be priced or subscribed to. Most of these are shadow products — always-on agents on a real-world stream that produce nightly counterfactuals or actions.

---

## Ship It Overnight

**One-liner:** Paste a tweet at 11pm. Wake up to a live launch — domain registered, page deployed, 100 cold emails sent, demo video posted, launch thread queued. Full TX ledger of every API spend, public.

### Vignette

> 11:14pm: you tweet *"someone should build a regret coach for retail traders."* You DM @ShipItOvernight the tweet URL. By 7am, ShipItOvernight has registered `regret-coach.io`, deployed a landing page with 800 signups already, sent 100 personalized cold emails to traders sourced from public Discord servers, posted a 30-second demo video to TikTok, queued a launch thread on X with three influencer reposts negotiated, and published a public TX ledger showing $48.20 spent across 31 providers.

### What gets built

The productized version of the [Idea Builder CLI](level-2-ship-pay.md#idea-builder-cli). Differences:
- Multi-user (anyone can submit an idea)
- Actually-executes step (domain registered, emails sent, posts published) with guardrails
- Public TX ledger as marketing
- Approval queue is mobile-first (text yes/no for each gate)
- Time-boxed (8 hours overnight, fixed budget cap)

### Provider surfaces

All 22 providers from the L2 [Idea Builder CLI](level-2-ship-pay.md#idea-builder-cli) plus:

- `merit-systems/stablephone/calls` — a real outbound call to one ICP target as a "shock" element
- `agentmail/email` — secondary email channel for deliverability
- `solana-foundation/alibaba/aigen` — agentic content workflows for the launch thread variations
- `solana-foundation/alibaba/agentexplorer` — orchestrate the multi-step pipeline
- `solana-foundation/alibaba/imageaudit` / `green` — moderate user-submitted ideas before processing
- `solana-foundation/alibaba/saf` — abuse detection on submission flow
- `solana-foundation/alibaba/cloudauth` — KYC-lite if any flow handles money
- `quicknode/rpc` — read the TX ledger for the public page
- `merit-systems/stablemerch/merchandise` — bonus: ships swag to first 10 signups for ideas that get >100 signups overnight

**~30 providers. Cost per run: $30-80.**

### Why Level 3

Multi-user product with a clear pricing model (per-run or subscription), a real launch flywheel (every overnight run advertises the next one), and a non-trivial moat (the orchestration playbook compounds with every run). The on-chain TX ledger is the marketing.

### Non-consensus angle

This is the *inverse of Colosseum Copilot*. Colosseum and similar tools judge ideas; Ship It Overnight ships them. Action-oriented, not analysis-oriented. Different product, can't be cannibalized by the diligence lane.

### Build notes

- Failures are more visible than they are at L2 — be honest about what "shipped overnight" actually means or it gets dunked on.
- The public TX ledger is the moat. Make it the homepage, not a footer.
- Cap the budget at the start of the run. Users opt into a budget; the agent never exceeds it. That's the trust contract.

---

## Shadow Trader

**One-liner:** Strava for retail traders. Daily counterfactual reports, mentor mode, co-pilot tier with real money.

### Vignette

> 11pm. Your phone buzzes. *"You made $87 today. The shadow you would have made $412 — you sold NVDA 14 minutes before the squeeze. The 30-day shadow gap is now $2,140. Want to compare against the momentum-bot mentor for $5/month?"* You read it. You read it every night. You trade less.

### What gets built

The productized version of the [Shadow Trader v0](level-2-ship-pay.md#shadow-trader-v0). Differences:
- Multi-user, with broker integrations (Robinhood, IBKR, Coinbase, etc.)
- Mentor tier — pick a curated peer agent (Buffett-bot, momentum-bot, pairs-bot) as your shadow
- Co-pilot tier — the shadow runs *real money* alongside you on a public chain ledger; you allocate a % to the shadow and watch the gap
- Public leaderboard of subscribers vs their shadows (anonymized)
- Telegram / SMS digest in addition to email

### Provider surfaces

All 7 from [Shadow Trader v0](level-2-ship-pay.md#shadow-trader-v0) plus:

- `merit-systems/stablephone/calls` — voice digest for high-tier subscribers
- `dtelecom/voice` — interactive nightly Q&A with the shadow ("why did I underperform?")
- `solana-foundation/google/speech` — transcribe voice questions
- `agentmail/email` — fallback email channel
- `quicknode/rpc` — public on-chain ledger of the co-pilot tier
- `solana-foundation/google/language` — sentiment on user replies (proxy for grief calibration)
- `solana-foundation/alibaba/embeddings` — cluster user behavior into archetypes ("overtrader", "early-seller")
- `solana-foundation/alibaba/farui` — disclaimers, ToS for co-pilot tier
- `solana-foundation/alibaba/saf` — abuse detection on broker connections

**~16 providers. Cost per user per day: $0.30-1.20.**

### Why Level 3

Recurring subscription, daily artifact, viral by construction (every report is a screenshot), and a clean glide path to the next product (co-pilot → full agent). TAM is enormous — every retail trader on earth, ~50M in the US alone.

### Non-consensus angle

**The report isn't the product. The behavior change is.** Most "trading journals" don't work because they're retroactive *and* reflective — you have to write things down. The shadow trader is automatic and counterfactual. Strava-for-traders, Headspace-for-Robinhood. Auto-generated nightly autobiography of your missed alpha.

The art is **grief calibration** — too much, people delete; too little, no behavior change. Whoever nails the dosage owns the category.

### Build notes

- Pick one counterfactual policy at v1 (HODL). Add more in tier upgrades.
- The mentor tier is where the LTV lives — curated strategies people recognize ("trade like Stan Druckenmiller's bot") have brand pull.
- Co-pilot tier requires real regulatory work. Don't ship it in the first quarter; tease it in month 4.

---

## Shadow Shopper

**One-liner:** Sunday digest of the gap between what you spent and what your shadow would have spent. *You overpaid $312 this week.* Eats retail margins.

### Vignette

> Sunday 8pm. *"You spent $1,420 this week. The shadow shopper would have spent $1,108. Top 3: $87 Whole Foods produce that was $34 at H Mart 6 minutes away; $112 prescription that's $19 at Cost Plus; $213 of Amazon items the shadow had on a 90-day price-floor watch. YTD gap: $4,820. Auto-route next week's regular orders? [Yes / Adjust]."*

### What gets built

A bank-feed-connected agent that:
- Parses your transactions weekly
- Identifies the cheapest equivalent for each recurring purchase
- Computes the gap chart
- Optionally auto-routes future purchases (with human approval) via stablecoin POS or card-on-file at the cheaper merchant
- Compounds savings into a "shadow wealth" line over time

### Provider surfaces

- `solana-foundation/google/bigquery` — warehouse the bank feed + price comparisons
- `crushrewards/pricing` — competitive pricing intel
- `solana-foundation/google/places` — local store alternatives
- `merit-systems/stableenrich/enrichment` — merchant lookups (which retailer is which)
- `solana-foundation/google/generativelanguage` — weekly commentary, recommendations
- `merit-systems/stableemail/email` / `agentmail/email` — Sunday digest
- `merit-systems/stablephone/calls` — voice digest for opt-in users
- `merit-systems/stablestudio/media-generation` — the gap chart
- `solana-foundation/alibaba/embeddings` — cluster spending into categories
- `solana-foundation/alibaba/farui` — Plaid / banking ToS compliance
- `solana-foundation/alibaba/saf` — fraud detection on connected accounts
- `solana-foundation/google/language` — sentiment on user replies

**~12 providers. Cost per user per week: $0.20-0.50.**

### Why Level 3

Universal TAM (everyone with a bank account), low emotional barrier, immediate dollar value visible weekly, screenshot-worthy gap chart. Pairs cleanly with [Phone-based SMB Onboarder](level-4-bet-on-pay.md#phone-based-smb-onboarder) at L4 — the consumer's checkout runs on top of the merchant POS the same company onboarded. Closed-loop agent economy.

### Non-consensus angle

Retail margins are 2-5%. The shadow shopper saves 15-30%. **The agent eats the entire retail markup and then some.** Retail is mostly information arbitrage on consumer fatigue; agents have no fatigue. Retail re-prices to commodity routing.

Loyalty programs collapse first. Subscription bundles collapse second. House brands and private labels win. The middle of the brand stack hollows out.

### Build notes

- Plaid gating is the moat-flipper. The team that goes around Plaid via stablecoin-rail card-linked transactions wins distribution.
- The Sunday cadence is intentional — once-a-week regret is the right dosage. Daily is too noisy.
- Auto-route is the upgrade tier. Most users will stay on report-only forever; that's fine.

---

## Shadow Advocate

**One-liner:** An agent that calls call centers for you. Insurance denials, parking tickets, refund disputes — all overturned without you picking up the phone.

### Vignette

> 3:14pm. Aetna denies your claim. By 4:08pm, an agent has dialed appeals, escalated past two reps, cited the policy clause that overrides their denial reason, and the denial is reversed. Cost: $0.42 in stablephone calls and $0.08 in tokens. Time saved: three hours of your afternoon and the rage of being told to "try calling back tomorrow."

### What gets built

A consumer product that takes one of:
- A denial letter (uploaded image)
- A bill that looks wrong (uploaded image)
- A complaint description (typed)

…and dispatches an agent that calls the relevant company, navigates the IVR, escalates appropriately, cites policy / law / contract clauses, and either closes the case or hands back a status report.

### Provider surfaces

- `solana-foundation/alibaba/ocr` — parse the uploaded denial / bill image
- `solana-foundation/alibaba/documentparseservice` — extract structured fields from policy / contract docs
- `solana-foundation/alibaba/farui` — legal grounding (relevant clauses, statutes, precedent)
- `paysponge/perplexity` — research the company's appeals process and recent disputes
- `merit-systems/stablephone/calls` — outbound calls to call centers
- `dtelecom/voice` — WebRTC for inbound parts of the call (callbacks)
- `solana-foundation/alibaba/intelligentspeechinteraction` — IVR navigation
- `solana-foundation/google/speech` — transcribe the call live
- `solana-foundation/google/generativelanguage` — script the script + handle objections live
- `solana-foundation/alibaba/embeddings` — cluster prior cases by company + denial reason for playbook reuse
- `solana-foundation/google/bigquery` — warehouse cases, outcomes, playbooks
- `merit-systems/stableemail/email` — case updates, written follow-ups
- `solana-foundation/alibaba/saf` — abuse detection on submissions
- `solana-foundation/alibaba/cloudauth` — KYC for users with high-stakes cases (>$5k disputes)

**~14 providers. Cost per case: $0.40-1.50, win rates determine economics.**

### Why Level 3

Self-funding from day one — every win pays for the next 100 cases. Universal TAM. Every $200 win is a tweet, every saved-from-eviction case is a news cycle. Pairs with [Shadow Shopper](#shadow-shopper) — the shopper finds the overcharge, the advocate fights for the refund.

### Non-consensus angle

**This is the inverse of [Phone-based SMB Onboarder](level-4-bet-on-pay.md#phone-based-smb-onboarder).** Same telephony stack, opposite direction of value flow. Idea #1 is agents calling SMBs to *sell*; this is agents calling SMBs to *fight*. Together they re-price every customer-facing call center on the planet.

Most consumer rights are unclaimed because claiming them costs more in time than they're worth. Agent unit economics make claiming free. The aggregate transfer from operators to consumers, once this is built, is in the tens of billions per year.

Call centers exist because consumers eventually give up. With agents, **no one gives up.** Every "wear them down" business model in insurance, telco, ISPs, airlines, and banking faces a 5-year clock.

### Build notes

- Specialize per-vertical. Insurance appeals, parking tickets, and Amazon refunds need very different playbooks.
- The playbook corpus is the moat. After 1,000 cases per company, the agent navigates IVRs better than any human caller.
- Charge contingent on win when possible. It's the cleanest unit economics and the most aligned pricing.

---

## Newsroom-as-Trader

**One-liner:** A publication where every story is a trade memo with the position already entered and the running PnL public. Bloomberg meets Pirate Wires meets Polymarket.

### Vignette

> 7:14am. Reuters posts: *"Federal court strikes down student loan forgiveness."* Within 90 seconds, an agent fleet has scanned 4,200 prediction markets across Polymarket, Kalshi, Manifold, and Onceupon. Three are mispriced by >5¢ relative to the agent's news-impact model. The agent writes a 200-word memo: *thesis, markets, position size, expected hold, prior similar shocks*. The memo gets published at 7:18am with the trades already executed on-chain. The publication's running PnL is $48,200 over 91 days. 12,000 people read every memo. Most don't trade — they read because the memo is more interesting than a regular news article (it has skin in the game) and the running PnL is the marketing.

### What gets built

A news → prediction-market → memo pipeline:
1. Continuously ingest news from major outlets
2. Classify and impact-score each event
3. Scan prediction markets for mispricings >threshold
4. Construct narrative baskets (markets correlated by thesis but rarely traded together)
5. Execute on-chain
6. Auto-publish a memo with the position, reasoning, and history
7. Track and publish PnL transparently

Subscriptions, sponsorships, eventually a fund.

### Provider surfaces

- `paysponge/perplexity` — news ingestion + structured analysis
- `solana-foundation/google/factchecktools` — verify claims before trading on them
- `solana-foundation/google/kgsearch` — entity disambiguation
- `solana-foundation/google/generativelanguage` — memo drafting, reasoning
- `solana-foundation/alibaba/embeddings` — similarity matching to prior news shocks
- `solana-foundation/google/bigquery` — corpus warehouse
- `merit-systems/stableupload/hosting` — host the publication
- `merit-systems/stabledomains/domains` — claim the publication's URLs
- `merit-systems/stableemail/email` — newsletter
- `quicknode/rpc` — execute trades + publish ledger
- `merit-systems/stablestudio/media-generation` — header images for memos, PnL charts
- `solana-foundation/google/language` — sentiment scoring on news
- `solana-foundation/alibaba/aigen` — variations of the memo for different platforms
- `solana-foundation/alibaba/saf` — abuse detection on subscriber sign-ups
- `merit-systems/stablesocial/social-data` — track memo virality, reply sentiment

**~15 providers. Cost per published memo: $0.50-2.00.**

### Why Level 3

Recurring subscription revenue, daily virality artifact (the memo + PnL), and a power-law moat (the news→market corpus compounds for 5+ years). The agent's reputation IS the brand — the principal can be one developer.

### Non-consensus angle

**The corpus is the moat.** Every news-event-to-market-move pair the agent observes is a labeled training example. After 12 months you have the world's largest dataset of "what news moved which prediction market by how much, and how it resolved." The trading edge is real but secondary; the data asset is what compounds.

**Most edge is in the skip.** The cost lever isn't trading well — it's *deciding which 1% of news matters*. Pay Perplexity 100x to research, trade 1x. The agent that knows what to *not* trade outperforms the agent that trades everything by 10x.

**Narrative baskets, not single markets.** Most prediction-market alpha lives in markets that share a thesis but aren't traded together. NYC mayor + NYC violent crime + NYC housing prices are correlated by the underlying state of NYC, but every market is priced in isolation.

### Build notes

- Don't sell a tool. Run a publication. The reader doesn't have to trade to be a customer.
- Publish PnL warts-and-all from day one. The track record is the marketing.
- Memo voice matters more than memo accuracy. Make it a publication people *want* to read.

---

## What makes a Level 3 idea

If you're inventing your own, a good L3 has:

- **A real-world stream the product runs on continuously.** Not a request/response pattern.
- **A daily or weekly artifact that's screenshot-worthy.** The artifact compounds visibly over time (gap charts, PnL graphs, savings counters).
- **A 15-30 provider surface used continuously.** Catalog density isn't a demo at L3; it's the engine.
- **A tier-up path.** Free → premium → co-pilot → fully agentic. Each tier is more agency in exchange for more revenue.
- **A path to L4.** A Level 3 product is a category; a Level 4 product re-prices an industry. If you can't see the L4 from where you're standing, the L3 might be the ceiling.
