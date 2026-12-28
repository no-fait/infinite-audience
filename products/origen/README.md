# Origen by Infinite Audience

[![Specification](https://img.shields.io/badge/Specification-v1.1-blue.svg)](SPECIFICATION.md)
[![Macro Groups](https://img.shields.io/badge/Macro_Groups-16-green.svg)](#-taxonomy-scale)
[![Cultural Affinities](https://img.shields.io/badge/Cultural_Affinities-123-purple.svg)](#-taxonomy-scale)
[![Languages](https://img.shields.io/badge/Languages-57-cyan.svg)](#-taxonomy-scale)

Official public specification, machine-readable schemas, taxonomy catalog, and release notes for **Origen by Infinite Audience**: the standalone first-party cultural affinity and preferred spoken language data processor running within the **[Infinite Audience Platform](../infinite-audience-platform/README.md)**.

---

## Engine Highlights

- **Beyond Coarse Buckets:** Resolves **123** commercially substantial cultural affinities across **16** macro cultural groups (with **148** modeled origins) instead of broad monolithic labels.
- **Linguistic & Proficiency Intelligence:** Combines calibrated name intelligence with 50-state neighborhood demographic and commercial context (such as cultural restaurants, bakeries, and specialty grocers) plus **57** cleared preferred spoken languages (**67** modeled, including `Haitian Creole`) and **4** spoken English proficiency tiers.
- **Calibrated Confidence & Optional Age Context:** Returns `race_confidence`, gated `cultural_affinity_secondary`, and supports an optional `dob` input (full date or bare 4-digit birth year) without breaking existing schemas.
- **First-Party Processor Scope:** Scores customer-supplied records under customer authorization while respecting all state privacy laws and customer opt-out/deletion workflows. Third-party audience distribution, automated state suppression, and privacy-safe neighborhood cohorts live in the **[Infinite Audience Graph](../infinite-audience-graph/README.md)**.
- **Works Within the Platform:** API endpoints, asynchronous batch execution, authentication, and agent transport are governed independently by the **[Infinite Audience Platform](../infinite-audience-platform/README.md)**.

---

## Taxonomy Scale

- **16** Macro Cultural Groups
- **123** Commercially Substantial Cultural Affinities (from 148 modeled origins)
- **57** Cleared Spoken Languages (67 modeled languages, including `Haitian Creole`)
- **4** Spoken English Proficiency Tiers
- **11** Standardized Religious Heritage Categories (first-party processor exports only)

---

## Documentation & Reference

- **[Product Page](https://infiniteaudience.ai/origen)**: Origen by Infinite Audience product overview and governance architecture.
- **[Cultural Affinities Catalog](https://infiniteaudience.ai/audiences/cultural-affinities)**: Browse all 16 macro groups, 123 cultural affinities, and 50+ preferred languages.
- **[Specification](SPECIFICATION.md)**: Complete v1.1 specification covering input/output contracts, optional `dob` support, proficiency tiers, and first-party privacy governance.
- **[Infinite Audience Platform](../infinite-audience-platform/README.md)**: Independent API specification and delivery platform governing Origen execution workflows.
- **[Infinite Audience Graph](../infinite-audience-graph/README.md)**: Third-party U.S. consumer identity graph, state-suppressed attributes, and privacy-safe neighborhood audience cohorts.
- **[Changelog](CHANGELOG.md)**: Running version history across Origen releases.
- **[Latest Release Notes](releases/origen-v1.1.md)**: Official release notes for `origen-v1.1`.

---

## Downloadable Assets & Schemas

Every release publishes machine-readable assets attached to GitHub Releases:
- [`origen_contract_v1.1.json`](origen_contract_v1.1.json): JSON Schema documenting accepted input fields (including optional `dob`) and 13 enriched output fields.
- [`origen_taxonomy_v1.1.json`](origen_taxonomy_v1.1.json): Complete machine-readable catalog of the 16 macro cultural groups, 123 cultural affinities, 57 cleared languages, 4 proficiency tiers, and 11 religion categories.
- [`SPECIFICATION.md`](SPECIFICATION.md): Standalone v1.1 specification export.

---

## Subscribing to Release Updates

To receive notifications when new Origen specifications and taxonomy updates are published:
1. Click **Watch** at the top of this repository -> select **Custom** -> check **Releases**.
2. Or subscribe to the Atom feed in Slack or an RSS reader:
   ```text
   https://github.com/no-fait/infinite-audience/releases.atom
   ```

---

*Maintained by **Finn** (<finn@infiniteaudience.ai>) • Infinite Audience*
