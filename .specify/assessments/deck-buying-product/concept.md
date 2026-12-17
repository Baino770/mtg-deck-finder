# Concept: Buying a complete MTG deck

- **Slug**: deck-buying-product
- **Created**: 2026-12-17
- **Recommended option**: Narrow demand validation

## Options

### Option A — Narrow demand validation
- **Sketch**: Offer a narrowly scoped experience to a small group of UK whole-deck buyers that helps them compare the likely total cost of one representative deck across a limited set of sellers. The purpose is to test whether users trust the comparison and find the result useful enough to return to, before committing to broad coverage.
- **Appetite**: small
- **Trade-offs**: Limits commitment and tests the hypothesized user outcome sooner; the narrow seller and deck coverage may not reflect the full value of the proposed service. Demand has not yet been validated.
- **Rabbit holes**: Choosing representative users and decks; defining what “total cost” includes; users may misinterpret limited coverage as a complete market comparison.

### Option B — Broad multi-vendor deck-buying service
- **Sketch**: Serve UK players assembling or updating whole decks by comparing card availability, prices, and shipping across a broader selection of sellers and presenting purchase options for a complete deck.
- **Appetite**: large
- **Trade-offs**: More closely matches the full product proposition and could address fragmented shopping if the need is widespread; requires broad, dependable data and would make a larger commitment before demand is established.
- **Rabbit holes**: Seller coverage and data freshness; stock accuracy; shipping rules and thresholds; card condition and printing differences; seller policies and ongoing maintenance.

### Option C — Do nothing / use current alternatives
- **Sketch**: Do not pursue a separate product for now. Players continue using marketplaces and existing comparison services, including the alternatives recorded in the repository, and compare sellers manually where needed.
- **Appetite**: none
- **Trade-offs**: Avoids investment and operational burden while demand and differentiation remain uncertain; leaves the reporting user's cross-vendor comparison problem unresolved if current alternatives do not meet it.
- **Rabbit holes**: Assuming existing alternatives are adequate without validating whether they support complete-deck and cross-vendor purchasing needs.

## Recommendation

Prefer Option A as the next concept to evaluate because it can test the central demand and usefulness questions with less commitment than a broad service. This is not a recommendation to begin implementation: the current evidence is low-confidence and one user's experience does not establish a market. Option C remains reasonable if target users do not validate the problem.

The appetite labels are relative scope indicators only. No budget, delivery schedule, or resource commitment has been supplied or inferred.

## Out of Scope (for the recommended option)

- Assessing or selecting an AI-agent workflow, restart, or refactor approach; that is the second assessment.
- Committing to comprehensive vendor coverage or claiming a complete market-wide cheapest result.
- Detailed technical design, implementation planning, or source-code changes.
- Expanding the primary use case from whole decks to individual-card shopping.

## Assumptions to Validate

- UK players who assemble or update whole decks have a recurring need that current alternatives do not adequately meet.
- A comparison across more than one marketplace or vendor has meaningful value to target users.
- Users can understand the coverage and confidence limits of a narrow comparison.
- Relevant sellers' prices, stock, and shipping information can be obtained and maintained under acceptable terms.
- Time saved, total landed cost, or usefulness for a future deck purchase are meaningful outcome measures for the target group.
