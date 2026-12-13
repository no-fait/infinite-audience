# Origen by Infinite Audience v1.0

**Release Tag:** `origen-v1.0`  
**Release Date:** December 2026  
**Specification:** v1.0 Baseline (independent of Graph and Platform API versions; the [Infinite Audience Platform](https://github.com/no-fait/infinite-audience/tree/main/products/infinite-audience-platform) OpenAPI contract governs API requests and responses)  

---

### Release Highlights
**Origen by Infinite Audience v1.0** launches our standalone first-party cultural affinity and preferred spoken language data processor.

- **16 Macro Cultural Groups & 123 Commercial Affinities:** Moves past broad demographic buckets with calibrated cultural affinities (from 148 modeled origins) powered by 225K+ name and linguistic signals, 8M+ U.S. micro-neighborhood profiles, and 100+ cultural commercial venue categories.
- **50+ Preferred Languages (`56` Cleared):** Identifies preferred spoken language for localized creative personalization across U.S. markets.
- **11-Column Structured Output Contract:** Returns `row_id` plus `race`, `cultural_affinity_group`, `cultural_affinity`, `cultural_affinity_secondary`, `country_of_origin`, `language`, `religion`, `top1_prob`, `top2_prob`, and `confidence_score` uniformly inside customer-authorized first-party exports.
- **Flexible Name & Location Inputs:** Accepts 12 core signals (`point`, coordinates, or street address + parsed names) plus an optional `full_name` column with automatic `"Last, First Middle"`, honorific, suffix, compound/hyphenated surname, and retained maiden middle-name support.
- **Works Within the Infinite Audience Platform:** Delivered through the [Infinite Audience Platform](https://github.com/no-fait/infinite-audience/tree/main/products/infinite-audience-platform), whose independent releases and OpenAPI contract govern API and workflow delivery.
- **First-Party Processor Governance:** Scoped strictly to customer-authorized first-party record scoring while respecting all state privacy laws. Third-party audience distribution, state suppression, and privacy-safe neighborhood cohorts live in the [Infinite Audience Graph](https://github.com/no-fait/infinite-audience/tree/main/products/infinite-audience-graph).

---

*Maintained by **Finn** (<finn@infiniteaudience.ai>) • Infinite Audience*

---

### Downloadable Assets & Specifications
- `origen_contract_v1.0.json`: JSON Schema for Origen v1.0 input and 11-column output records.
- `origen_taxonomy_v1.0.json`: Machine-readable reference catalog of all 16 macro cultural groups, 123 affinities, and 56 cleared languages.
- `SPECIFICATION.md`: Complete standalone v1.0 baseline specification.
