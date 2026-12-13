# Changelog: Origen by Infinite Audience

All notable releases, contract additions, and taxonomy updates for Origen by Infinite Audience are documented here.

## [Origen by Infinite Audience v1.0.1] - December 13, 2026

**Release Tag:** `origen-v1.0.1` | **Specification:** v1.0.1

### First-Party Output Contract Alignment (`11` Columns)
- **Uniform `religion` Output Field Documented:** Added `religion` (`string | null`) directly after `language` in `SPECIFICATION.md` and `origen_contract_v1.0.1.json` so customer-authorized first-party batch processor exports match the public contract 1:1 (`11` output fields including `row_id`).
- **Updated Versioned Schemas:** Published `origen_contract_v1.0.1.json` and `origen_taxonomy_v1.0.1.json` (`16` macro cultural groups, `123` commercial affinities, and `56` cleared languages unchanged).

### Release Assets
- `origen_contract_v1.0.1.json`: JSON Schema for input and 11-column output records.
- `origen_taxonomy_v1.0.1.json`: Machine-readable catalog of 16 macro groups, 123 commercial affinities, and 56 cleared languages.
- `SPECIFICATION.md`: Complete standalone v1.0.1 specification.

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