# Wiki Schema

## Domain
Personal knowledge base and startup intelligence. Covers AI/ML trends, market opportunities, emerging technologies, founder insights, product strategy, and industry analysis.

## Conventions
- File names: lowercase, hyphens, no spaces (e.g., `openai-company.md`)
- Every wiki page starts with YAML frontmatter (see below)
- Use `[[wikilinks]]` to link between pages (minimum 2 outbound links per page)
- **Only link to pages that exist.** A passing mention of something without its own page gets plain text, not `[[...]]` — otherwise lint reports a broken link that no one intends to fix. Track such names in `_meta/pending-pages.md` so a future ingest knows the page is worth creating once the entity appears in a second source.
- Alias form is allowed for pages that cover a sub-item: `[[baoyu-skills|baoyu-comic]]` (target must still exist; lint parses up to the `|`).
- When updating a page, always bump the `updated` date
- Every new page must be added to `index.md` under the correct section
- Every action must be appended to `log.md`

## Frontmatter
```yaml
---
title: Page Title
created: YYYY-MM-DD
updated: YYYY-MM-DD
type: entity | concept | comparison | query | summary
tags: [from taxonomy below]
sources: [raw/articles/source-name.md]
---
```

## Tag Taxonomy
- **Companies/People**: company, person, lab, open-source, investor
- **AI/ML**: model, architecture, benchmark, training, inference, alignment, fine-tuning, agent, multimodal
- **Market**: market, funding, acquisition, ipo, valuation
- **Product**: product, feature, platform, api, tool
- **Strategy**: strategy, moat, competition, pricing, go-to-market
- **Creative**: skill, creative, design, prompt-engineering
- **游戏/媒体素材**: game, vfx, audio, procedural
- **逆向工程/互操作**: reverse-engineering, interoperability, preservation
- **Data**: data, dataset, open-data
- **Meta**: comparison, timeline, controversy, prediction, trend

Rule: every tag on a page must appear in this taxonomy. If a new tag is needed, add it here first, then use it.

## Page Thresholds
- **Create a page** when an entity/concept appears in 2+ sources OR is central to one source
- **Add to existing page** when a source mentions something already covered
- **DON'T create a page** for passing mentions, minor details, or things outside the domain
- **Split a page** when it exceeds ~200 lines — break into sub-topics with cross-links
- **Archive a page** when its content is fully superseded — move to `_archive/`, remove from index

## Entity Pages
One page per notable entity (company, person, product). Include:
- Overview / what it is
- Key facts and dates
- Relationships to other entities ([[wikilinks]])
- Source references

## Concept Pages
One page per concept or topic. Include:
- Definition / explanation
- Current state of knowledge
- Open questions or debates
- Related concepts ([[wikilinks]])

## Comparison Pages
Side-by-side analyses. Include:
- What is being compared and why
- Dimensions of comparison (table format preferred)
- Verdict or synthesis
- Sources

## Update Policy
When new information conflicts with existing content:
1. Check the dates — newer sources generally supersede older ones
2. If genuinely contradictory, note both positions with dates and sources
3. Mark the contradiction in frontmatter: `contradictions: [page-name]`
4. Flag for user review in the lint report
