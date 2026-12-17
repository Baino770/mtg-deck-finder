# Idea Research: Lowest-cost MTG deck purchasing

- **Slug**: deck-buying-product
- **Created**: 2026-12-17
- **Evidence confidence (overall)**: low

## Users & Demand

- The user reports personally finding it difficult to determine where to buy cards and says Cardmarket's marketplace-only comparison feature is useful. This is a firsthand signal of one person's problem and current workaround, not evidence of broader demand. [source: user-provided statement] (confidence: low; cited)
- The reviewed repository documents describe the product and implementation but provide no user interviews, adoption counts, conversion data, or other measured demand. This only describes the reviewed repository, not evidence that such information does not exist elsewhere. [source: `README.md`; `docs/competitors.md`; `docs/plan.md`] (confidence: high; cited)

## Prior Art

- The repository's competitor notes describe Compare the Magic as a UK single-card price comparison site and instock.cards as a US/Canada deck-list price comparison service. These are repository-maintained notes without publication dates or supporting citations, so the current features and market coverage have not been independently verified. [source: `docs/competitors.md`] (confidence: low; cited)
- The user reports that Cardmarket offers a useful price-comparison feature limited to its own marketplace. This suggests an existing substitute for users willing to buy through that marketplace, while leaving the value of cross-vendor comparison unverified. [source: user-provided statement] (confidence: low; cited)
- The project documentation describes an intended multi-vendor, deck-level total-cost comparison that includes shipping, while the repository competitor notes describe single-card or non-optimizing alternatives. This could be a differentiation hypothesis, not a validated market gap. [source: `README.md`; `docs/architecture.md`; `docs/competitors.md`] (confidence: low; cited)

## Market & Context

- The stated initial market in the repository is Magic: The Gathering players buying cards from UK vendors. The reviewed materials do not quantify the addressable audience, shopping frequency, or willingness to switch from current marketplaces. [source: `README.md`; `docs/architecture.md`] (confidence: high for the documented scope; cited)
- Current alternatives recorded in the repository include Cardmarket (user-reported), Compare the Magic, and instock.cards (repository notes). The cost of doing nothing may be continued manual comparison or marketplace-limited purchasing, but the scale and cost of that behavior are unknown. [source: user-provided statement; `docs/competitors.md`] (confidence: low; cited)

## Data & Constraints

- The backend currently resolves a card through Scryfall, then searches registered vendor scrapers. The registry in `backend/scraper/search.py` includes Magic Madhouse and Troll Trader; the Chaos Cards scraper is commented out because of anti-bot measures. [source: `backend/scraper/search.py`] (confidence: high; cited)
- The existing optimizer assigns each card to one vendor and adds a configured vendor shipping cost, but its input has no requested quantities or stock limits. The landing form still uses placeholder behavior rather than submitting a deck to the backend. [source: `backend/optimiser/optimiser.py`; `frontend/components/landing/DeckSearchForm.tsx`] (confidence: high; cited)
- The project plan identifies explicit-stock extraction, quantity- and shipping-aware optimization, deck-level orchestration, an API, frontend integration, and end-to-end verification as work to complete. Its status notes claim some early steps are implemented, but the remaining architecture and scope are plan statements rather than measured product validation. [source: `docs/plan.md`] (confidence: high; cited)
- The architecture documentation calls for rate-limited scraping that respects vendor terms, and the disabled Chaos Cards integration illustrates that vendor access may constrain coverage. Specific legal, contractual, and maintenance requirements have not been independently researched. [source: `docs/architecture.md`; `backend/scraper/search.py`] (confidence: high for repository statements; cited)
- Cardmarket's public feature was not independently checked. The user approved access to `www.cardmarket.com`, but the available fetch mechanism cannot pin the connection or verify the connected peer IP, so no request was made under the assessment URL safety policy. [source: user permission; fetch-tool limitation] (confidence: high; cited)

## Evidence Against the Idea

- The demand evidence currently consists of one user's experience. It does not establish how many other players share the problem, how often it occurs, or whether users would adopt a separate product. [source: user-provided statement; reviewed repository documentation] (confidence: high that this is the evidence gathered so far; cited)
- Cardmarket's reported comparison is already useful to the user, and the repository lists other comparison services. These alternatives may satisfy enough of the need to reduce the value of a new product; their current coverage and limitations have not been independently verified. [source: user-provided statement; `docs/competitors.md`] (confidence: low; cited)
- A reliable lowest-total-cost result depends on accurate stock, quantities, prices, and shipping across vendors. The current optimizer lacks quantity and stock constraints, and at least one scraper is disabled due to anti-bot measures, creating material data-coverage and maintenance risks. [source: `backend/optimiser/optimiser.py`; `backend/scraper/search.py`; `docs/plan.md`] (confidence: high; cited)

## Gaps & Open Questions

- [NEEDS CLARIFICATION: How many players encounter this problem, how frequently, and in which purchase situations?]
- [NEEDS CLARIFICATION: Would users use a cross-vendor service instead of Cardmarket or existing comparison sites, and what unmet need would motivate switching?]
- [NEEDS CLARIFICATION: Is the initial target market specifically UK buyers, and which vendors and card conditions are essential?]
- [NEEDS CLARIFICATION: Can the project obtain reliable, current prices and stock quantities from enough vendors under their access terms?]
- [NEEDS CLARIFICATION: How should shipping thresholds, seller consolidation, taxes, and delivery constraints affect the optimization result?]
- [NEEDS CLARIFICATION: What measurable baseline and success criteria would justify continued investment?]
- [NEEDS CLARIFICATION: What costs, revenue model, or ongoing maintenance capacity are acceptable?]

## Sources

- User-provided statement about personal buying difficulty and Cardmarket's feature (primary firsthand input; not independently verified).
- `README.md` (repository product description and UK scope).
- `REPO_CONTEXT.md` (existing scraper and known Chaos Cards caveat).
- `docs/competitors.md` (repository-maintained competitor notes; no dates or source citations supplied).
- `docs/architecture.md` (intended system architecture and vendor coverage).
- `docs/plan.md` (implementation status and known product/data gaps).
- `backend/scraper/search.py` (current registered vendor scrapers and disabled Chaos Cards integration).
- `backend/optimiser/optimiser.py` (current per-card assignment and vendor shipping model).
- `frontend/components/landing/DeckSearchForm.tsx` (current placeholder submit behavior).
- `https://www.cardmarket.com/` (user-approved as a possible source; not fetched because the available mechanism cannot validate the connected peer).
