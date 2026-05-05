# Contributing

We accept new ideas, refinements to existing ideas, updated provider mappings, and corrections.

## What makes a good idea contribution

An idea earns its place in this repo if it meets **all four** of these:

1. **Maps clearly to one of the four levels.** If you can't tell whether your idea is L2 or L3, it probably needs sharper scoping.
2. **Names specific provider surfaces.** Vague ideas are not buildable. Each idea card lists the catalog providers it touches by ID.
3. **Has a non-consensus angle (L3 / L4 only).** A Level 3 or 4 idea that doesn't bend something — pricing, market structure, who captures the surplus — is a Level 2 in disguise.
4. **Is buildable in 2026.** Ideas that depend on infrastructure that doesn't exist yet belong in [PRINCIPLES.md](PRINCIPLES.md), not in the level docs.

## How to propose an idea

1. Open an issue with the title `Idea: <one-liner>` and describe the proposed level, vignette, and rough provider surfaces.
2. If discussion converges, open a PR adding the idea card to the appropriate level doc.
3. The card should follow the structure in existing entries:
   - One-liner
   - Vignette
   - What gets built
   - Provider surfaces (with specific IDs)
   - Why this level
   - Non-consensus angle (where applicable)
   - Build notes

## How to refine an existing idea

PRs are welcome for:
- Sharper provider surfaces (replacing vague references with specific IDs)
- Updated cost / virality estimates
- Build notes from people who actually shipped a v0
- Counter-arguments to the non-consensus framing (these are valuable — argue back, don't quietly remove)

## What we won't merge

- Ideas that are thin wrappers around a single API call (those are tutorials, not ideas).
- Ideas that are clearly an existing product with the word "shadow" or "agent" prepended.
- Ideas that depend on regulatory frameworks that don't exist yet (those go in `PRINCIPLES.md` as theses, not in level docs as buildables).
- Ideas without specific provider surfaces (we need the catalog grounding).

## How to update provider mappings

The `paysponge/`, `merit-systems/`, `solana-foundation/`, etc. provider IDs are the source of truth. If a provider ID changes, deprecates, or splits, update [PROVIDERS.md](PROVIDERS.md) and the affected idea cards in the same PR.

## Style

- Skimmable. Headings, tables, bullets. Long paragraphs get pruned.
- Specific. Names, numbers, provider IDs. No "various tools" or "a number of providers."
- Opinionated. The non-consensus framing is the point of this repo. Hedging undermines it.
- No emoji unless an idea card genuinely benefits — usually it doesn't.

## License

By contributing, you agree your contribution is licensed under the [MIT License](LICENSE).
