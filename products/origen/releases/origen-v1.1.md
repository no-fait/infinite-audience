# Origen by Infinite Audience v1.1

**Release Tag:** `origen-v1.1`  
**Release Date:** December 2026  
**Specification:** v1.1 (independent of Graph and Platform API versions; the [Infinite Audience Platform](https://github.com/no-fait/infinite-audience/tree/main/products/infinite-audience-platform) OpenAPI contract governs API requests and responses)  

---

### Release Highlights
**Origen by Infinite Audience v1.1** upgrades accuracy, geographic completeness, linguistic depth, and calibration across the standalone first-party cultural affinity and preferred spoken language data processor.

- **Optional `dob` Input (14th Column):** Accepts full dates (`YYYY-MM-DD`, `MM/DD/YYYY`) or bare 4-digit birth years (`YYYY`) to refine spoken language proficiency and generational heritage priors. Completely backwards-compatible when omitted; sentinel dates are ignored safely.
- **Spoken English Proficiency Tier (`language_proficiency_tier`):** Returns four self-documenting Title Case tiers (`English Only`, `English-Dominant Bilingual`, `Non-English Dominant Bilingual`, `Limited English Proficiency`) inside customer-authorized first-party processor exports.
- **Calibrated Macro Race Confidence (`race_confidence`):** Returns a standalone calibrated probability score (`0.0` to `1.0`) for the assigned federal OMB macro `race` category.
- **Gated Secondary Affinity (`cultural_affinity_secondary`):** Eliminates redundant and low-evidence runner-up predictions so callers see secondary affinities only when independent signal strength passes gating.
- **Expanded Language, Geography & Religion Support:** Adds `Haitian Creole` (57 cleared commercial languages across 67 modeled languages), expands spatial coverage across Alaska and Hawaii, standardizes 11 religious heritage categories (including `Mormon`), and improves married-name, regional sub-origin, and multi-syllable East Asian name disambiguation.
- **Improved Language Fusion Calibration:** Applies correlation damping across combined name and neighborhood language signals so rare small-probability languages never overwhelm strong primary language indicators.

---

### Upgrade Notes (v1.0 -> v1.1)
- Existing v1.0 input schemas remain 100% compatible without adding `dob`.
- Output schemas add two new columns: `race_confidence` (`number`) and `language_proficiency_tier` (`string`).
- `cultural_affinity_secondary` is now null when no secondary candidate clears the gating threshold (with `top2_prob = 0.0`).

---

*Maintained by **Finn** (<finn@infiniteaudience.ai>) • Infinite Audience*

---

### Downloadable Assets & Specifications
- `origen_contract_v1.1.json`: JSON Schema for Origen v1.1 input (incl. optional `dob`) and 13-column output records.
- `origen_taxonomy_v1.1.json`: Machine-readable reference catalog of all 16 macro cultural groups, 123 affinities, 57 cleared languages, 4 proficiency tiers, and 11 religion categories.
- `SPECIFICATION.md`: Complete standalone v1.1 specification.
