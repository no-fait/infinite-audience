# Changelog: Origen by Infinite Audience

All notable releases, contract additions, and taxonomy updates for Origen by Infinite Audience are documented here.

## [Origen by Infinite Audience v1.1] - December 28, 2026

**Release Tag:** `origen-v1.1` | **Specification:** v1.1

### Enhancements & Additions
Delivers **Origen by Infinite Audience v1.1** with optional age conditioning, spoken English proficiency tiers, calibrated macro race confidence, expanded language and 50-state geographic coverage, and improved married-name and regional disambiguation.

- **Optional `dob` Input (14th Column):** Accepts full dates (`YYYY-MM-DD`, `MM/DD/YYYY`) or bare 4-digit birth years (`YYYY`) to refine spoken language proficiency and generational heritage priors. Fully backwards-compatible when omitted; sentinel dates are ignored safely.
- **Four-Tier Spoken English Proficiency (`language_proficiency_tier`):** Adds self-documenting Title Case tiers (`English Only`, `English-Dominant Bilingual`, `Non-English Dominant Bilingual`, `Limited English Proficiency`) on customer-authorized first-party processor exports.
- **Calibrated Macro Race Confidence (`race_confidence`):** Publishes a standalone calibrated probability score (`0.0` to `1.0`) alongside `confidence_score`.
- **Gated Secondary Affinity (`cultural_affinity_secondary`):** Eliminates redundant and low-evidence runner-ups by requiring independent secondary evidence above the gating threshold.
- **Expanded Language, Geography & Religion Coverage:** Adds `Haitian Creole` (57 cleared commercial languages / 67 modeled languages), expands spatial coverage across Alaska and Hawaii, adds 11 standardized religion categories (including `Mormon`), and improves married-name, regional sub-origin, and neighborhood enclave accuracy.
- **Damped Multi-Signal Language Fusion:** Prevents rare small-probability languages from overwhelming high-probability primary language signals across multi-signal records.

### Release Assets
- `origen_contract_v1.1.json`: JSON Schema for input (incl. optional `dob`) and 13-column output records.
- `origen_taxonomy_v1.1.json`: Machine-readable catalog of 16 macro groups, 123 commercial affinities, 57 cleared languages, 4 proficiency tiers, and 11 religion categories.
- `SPECIFICATION.md`: Complete standalone v1.1 specification.

---

## [Origen by Infinite Audience v1.0] - December 10, 2026

**Release Tag:** `origen-v1.0` | **Specification:** v1.0 Baseline

### Product Release Baseline
Established the official v1.0 public baseline for **Origen by Infinite Audience**: a standalone first-party cultural affinity and preferred language data processor running within the **[Infinite Audience Platform](../infinite-audience-platform/README.md)**.

- **16 Macro Groups & 123 Cultural Affinities:** Publishes machine-readable taxonomy coverage across 16 macro cultural groups and 123 commercially substantial cultural affinities (across 148 modeled origins).
- **56 Cleared Spoken Languages:** Expands national multilingual readiness with 56 cleared spoken languages (across 66 modeled languages) for in-language creative personalization.
- **Flexible Input Contract (`point`, `zip`, Optional `full_name`):** Supports 3-tier location precedence (`point` -> `latitude`/`longitude` -> street address), parsed name inputs, optional `full_name` automatic parsing fallback, compound/hyphenated surname weighting, and retained maiden middle-name disambiguation.
- **First-Party Processor Scope:** Scopes Origen strictly to customer-authorized first-party record scoring while respecting all state privacy laws, with third-party graph distribution and privacy-safe neighborhood cohorts governed under the **[Infinite Audience Graph](../infinite-audience-graph/README.md)**.

### Release Assets
- `origen_contract_v1.0.json`: JSON Schema for input and output records.
- `origen_taxonomy_v1.0.json`: Machine-readable catalog of 16 macro groups, 123 commercial affinities, and 56 cleared languages.
- `SPECIFICATION.md`: Complete standalone v1.0 specification.

---

*Maintained by **Finn** (<finn@infiniteaudience.ai>) • Infinite Audience*