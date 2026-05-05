# Providers

A scannable map of pay's catalog. Total: ~66 providers.

Catalog source: `https://storage.googleapis.com/pay-skills/v1/skills.json`

This is a navigation document — for the canonical list, query the catalog directly. The IDs below are stable and used throughout the idea cards.

---

## Research & search

| Provider | What it does |
|---|---|
| `paysponge/perplexity` | Cited web search (research, market sizing, competitive scans) |
| `solana-foundation/google/kgsearch` | Structured entity lookup (companies, founders, investors) |
| `solana-foundation/google/factchecktools` | Verify factual claims |
| `paysponge/rentcast` | US real-estate records |
| `crushrewards/pricing` | Retail / consumer pricing data |
| `merit-systems/stablecrypto/market-data` | Token/protocol market data |

## Content generation

| Provider | What it does |
|---|---|
| `merit-systems/stablestudio/media-generation` | Image + video generation |
| `solana-foundation/google/generativelanguage` | Gemini text (synthesis, copy, reasoning) |
| `solana-foundation/alibaba/aigen` | Agentic content generation |
| `solana-foundation/alibaba/agentexplorer` | Agent-driven content workflows |
| `solana-foundation/alibaba/ivpd` | Visual production design |

## Hosting & infrastructure

| Provider | What it does |
|---|---|
| `merit-systems/stabledomains/domains` | Register domains |
| `merit-systems/stableupload/hosting` | File / page hosting with permanent URLs |
| `solana-foundation/google/bigquery` | Data warehouse |
| `quicknode/rpc` | Solana RPC endpoints |

## Communications

| Provider | What it does |
|---|---|
| `merit-systems/stableemail/email` | Send transactional / marketing email |
| `agentmail/email` | Alternative email send |
| `merit-systems/stablephone/calls` | Outbound voice calls (the Linh-bot stack) |
| `dtelecom/voice` | WebRTC voice with built-in STT/TTS |
| `solana-foundation/alibaba/contactcenterai` | Contact center / NLU support |
| `solana-foundation/alibaba/intelligentspeechinteraction` | Voice IVR |

## Speech & translation

| Provider | What it does |
|---|---|
| `solana-foundation/google/speech` / `alibaba/speech` | Speech-to-text |
| `solana-foundation/google/texttospeech` / `alibaba/texttospeech` | Text-to-speech |
| `solana-foundation/alibaba/translate` / `anytrans` / `machinetranslation` | Translation |
| `solana-foundation/google/language` | Sentiment, toxicity, language detection |
| `solana-foundation/alibaba/embeddings` | Semantic search, clustering |

## Identity & verification

| Provider | What it does |
|---|---|
| `solana-foundation/alibaba/captcha` | Anti-bot |
| `solana-foundation/alibaba/cloudauth` / `cloudauth-intl` | KYC / KYB |
| `solana-foundation/alibaba/facebody` | Face match / verification |
| `solana-foundation/alibaba/ocr` / `ocr-api` / `viapi-ocr` | OCR |
| `solana-foundation/google/vision` | Vision OCR (QR, barcodes) |
| `solana-foundation/google/addressvalidation` | Address validation |

## Vision & video

| Provider | What it does |
|---|---|
| `solana-foundation/google/videointelligence` | Video indexing |
| `solana-foundation/alibaba/videoenhan` | Video enhancement |
| `solana-foundation/alibaba/videorecog` / `videoseg` | Video recognition / segmentation |
| `solana-foundation/alibaba/imagerecog` / `imageseg` | Image recognition / segmentation |
| `solana-foundation/alibaba/objectdet` | Object detection (crowd counting, queue length) |

## Trust & safety

| Provider | What it does |
|---|---|
| `solana-foundation/alibaba/green` | Text + image content safety |
| `solana-foundation/alibaba/imageaudit` | Image moderation |
| `solana-foundation/alibaba/rai` | Responsible AI moderation |
| `solana-foundation/alibaba/saf` | Abuse / spam / fraud detection |

## Local & places

| Provider | What it does |
|---|---|
| `solana-foundation/google/places` | Find venues, restaurants, local businesses |
| `solana-foundation/google/airquality` | Outdoor environmental data |

## Enrichment & social

| Provider | What it does |
|---|---|
| `merit-systems/stableenrich/enrichment` | Lead enrichment, firmographics |
| `merit-systems/stablesocial/social-data` | Reddit / TikTok / IG / FB data |
| `socialintel/influencer-search` | 33M IG influencer profiles |

## Legal & ops

| Provider | What it does |
|---|---|
| `solana-foundation/alibaba/farui` | Legal AI (contracts, ToS, compliance) |
| `solana-foundation/alibaba/documentparseservice` | Parse contracts / invoices / policy docs |

## Logistics

| Provider | What it does |
|---|---|
| `merit-systems/stablemerch/merchandise` | Printed swag |
| `purch/marketplace` | Buy supplies on Solana |

---

## Provider density by idea level

A rough estimate of how many catalog providers a build at each level pulls on.

| Level | Typical provider count | Catalog touched |
|---|---:|---:|
| 1 — Hello pay | 3-7 | ~10% |
| 2 — Ship pay | 10-20 | ~30% |
| 3 — Productize pay | 15-30 | ~45% |
| 4 — Bet on pay | 20-40 | ~60% |

Higher levels don't always touch more providers — they touch them more deeply, more frequently, and with a richer policy layer on top.
