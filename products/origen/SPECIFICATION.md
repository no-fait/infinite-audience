# Origen by Infinite Audience: Specification (v1.0)

**Product Specification:** v1.0 Baseline (independent of Platform API and Graph versions; the [Infinite Audience Platform](../infinite-audience-platform/README.md) OpenAPI contract governs API requests and responses)  
**Release Tag:** `origen-v1.0`  
**Product Directory:** `products/origen/`  

---

## 1. Overview & Capabilities

**Origen by Infinite Audience** is a standalone first-party cultural affinity and preferred language data processor built for compliant multicultural marketing, customer experience personalization, and localized creative activation.

Legacy providers collapse diverse communities into coarse top-level labels. Origen combines name intelligence with neighborhood demographic and commercial context (such as cultural restaurants, bakeries, and specialty grocers) to return calibrated primary and secondary cultural affinities, preferred spoken language, and transparent confidence scores.

### Modeling Scale & Signal Depth
- **225K+** scored name and linguistic signals across global naming traditions
- **8M+** U.S. micro-neighborhood profiles
- **100+** cultural commercial venue categories supporting local enclave context
- **123** commercially substantial cultural affinities across **16** macro cultural groups (**148** modeled origins)
- **50+** preferred spoken languages (**56** cleared named languages across **66** modeled languages)

---

## 2. Input & Output Contract

### Input Fields (`input_record`)

Origen accepts 12 core input columns plus an optional 13th `full_name` column, resolving geography and names deterministically:
1. **`point`** (Tier 1 location): Used directly when a pre-geocoded geospatial point is provided (skips street geocoding).
2. **`latitude` + `longitude`** (Tier 2 location): Converted directly when valid coordinates are supplied (ignoring `(0, 0)` and out-of-range values).
3. **Street Address (`address_1`, `address_2`, `city`, `state`, `zip`)** (Tier 3 location): Resolves rooftop or ZIP-level context when coordinates are omitted, falling back cleanly to primary `city` + `state` when `zip` is missing.
4. **Name Precedence (`first_name` / `last_name` -> `full_name`)**: Explicit `first_name` and `last_name` always take precedence. When both are blank or omitted and `full_name` is provided, Origen parses `full_name` automatically (including `"Last, First Middle"`, honorifics like `Dr.` / `Mrs.`, suffixes like `Jr.` / `III`, and compound surnames). Retained maiden middle names and hyphenated surnames are evaluated directly during scoring.

| Field | Description |
| :--- | :--- |
| `row_id` | Required. Your record identifier, echoed unchanged in every output row for deterministic joins. |
| `point` | Pre-geocoded geospatial point (Tier 1 location precedence; bypasses street geocoding when present). |
| `latitude` | WGS84 latitude (Tier 2 location precedence alongside `longitude` when `point` is omitted). |
| `longitude` | WGS84 longitude (Tier 2 location precedence alongside `latitude` when `point` is omitted). |
| `address_1` | Street address line used for Tier 3 neighborhood demographic and commercial context resolution. Pair with `zip` (or `city` + `state`) to geocode reliably. |
| `address_2` | Apartment, unit, or suite line. |
| `city` | City name (paired with `state` as fallback when `zip` is omitted). |
| `state` | Two-letter U.S. state code (for example, `FL`, `TX`, `NY`). Used for Tier 3 address normalization and city/state fallback geolocation. |
| `zip` | 5-digit U.S. ZIP code (normalized automatically across ZIP and ZIP+4 formats). |
| `first_name` | Given name. Normalized automatically across common spelling and punctuation variants. |
| `middle_name` | Middle name, initial, or retained maiden surname used to strengthen disambiguation between overlapping heritage signals. |
| `last_name` | Family surname. Compound and hyphenated surnames are supported. |
| `full_name` | Unparsed full name (optional 13th input column). Parsed automatically when both `first_name` and `last_name` are omitted (supporting `"Last, First Middle"`, honorifics, suffixes, and compound surnames). |

### What Signals Produce Results

Every combination returns a scored row (the engine never drops rows), with `confidence_score` scaling automatically based on which signals were present:

| Signal Combination | What Happens | Relative Confidence |
| :--- | :--- | :---: |
| **Name + `point`, `latitude`/`longitude`, or `address_1` + `zip`** *(or `address_1` + `city` + `state`)* | Full scoring: name priors combined with exact micro-neighborhood demographic and commercial venue context. | **Highest** |
| **Name + `zip` (or `city` + `state` alone)** | Resolves to the ZIP centroid and combines with name priors. | **High** |
| **Name only (`first_name` + `last_name`, or `full_name`)** | Skips geography cleanly and scores from name priors alone (optional `middle_name` strengthens disambiguation). | **Moderate** |
| **Location only (`point`, coordinates, address + `zip`, or `zip`)** | Scores from the neighborhood demographic and commercial venue profile alone (no individual name signal). | **Lower** |
| **No name and no resolvable location** | Does not error; returns national baseline with `confidence_score = 0.0500` so callers can filter out unscorable rows cleanly. | **Floor (`0.05`)** |

### Output Fields (`output_record`)

| Field | Type | Description |
| :--- | :--- | :--- |
| `row_id` | `string` | Caller correlation identifier echoed unchanged. |
| `race` | `string` | Assigned federal OMB macro category (`White`, `Black`, `Hispanic`, `Asian`, `AIAN`, `NHPI`, `Two or More Races`, `Other`). |
| `cultural_affinity_group` | `string` | Macro cultural group across the 16 heritage categories. |
| `cultural_affinity` | `string` | Primary cultural affinity prediction (across 123 commercial affinities / 148 origins). |
| `cultural_affinity_secondary` | `string` | Secondary ranked affinity candidate when secondary evidence is present. |
| `country_of_origin` | `string` | Heritage country or territory corresponding to the primary affinity. |
| `language` | `string` | Preferred spoken language (`56` cleared commercial languages across `66` modeled languages). |
| `religion` | `string` | Predicted religious heritage affinity returned uniformly within customer-authorized first-party processor exports. |
| `top1_prob` | `number` | Estimated likelihood (`0.0` to `1.0`) that the primary `cultural_affinity` is the best match (for example, `0.78` = 78% likelihood). |
| `top2_prob` | `number` | Estimated likelihood (`0.0` to `1.0`) for the runner-up `cultural_affinity_secondary`. Useful alongside `top1_prob` to tell a clear winner from a close call. |
| `confidence_score` | `number` | Overall reliability score (`0.0` to `1.0`) for filtering and ranking records, reflecting how complete the input was, how strongly the #1 pick leads #2, and whether name and neighborhood signals agreed. |

---

## 3. Cultural Affinity & Language Taxonomy

All 16 macro cultural groups and 123 commercially substantial cultural affinities (plus 56 cleared preferred languages) are enumerated in [`origen_taxonomy_v1.0.json`](origen_taxonomy_v1.0.json).

| Group # | Macro Cultural Group | Commercial Affinities |
| :---: | :--- | :---: |
| 1 | British Isles & Anglo-Celtic | 5 |
| 2 | Western & Alpine Europe | 8 |
| 3 | Nordic & Scandinavian | 6 |
| 4 | Southern & Mediterranean Europe | 5 |
| 5 | Central, Eastern & Baltic Europe | 10 |
| 6 | Balkan & Adriatic | 7 |
| 7 | Jewish Heritage | 3 |
| 8 | Middle East & North Africa (MENA) | 12 |
| 9 | Mexican & Central American | 7 |
| 10 | Caribbean & Island Latin America | 9 |
| 11 | South American | 8 |
| 12 | South Asian | 8 |
| 13 | East Asian | 6 |
| 14 | Southeast Asian & Pacific Islander | 12 |
| 15 | African American & African Diaspora | 16 |
| 16 | Indigenous Americas | 1 |

---

## 4. Platform Integration & Delivery

Origen v1.0 runs natively within the **[Infinite Audience Platform](../infinite-audience-platform/README.md)**. Request transport, asynchronous file batch execution, MCP tool schemas, authentication, and endpoints are governed independently by the [Infinite Audience Platform OpenAPI specification](../infinite-audience-platform/openapi.yaml) and [Platform Documentation](https://docs.infiniteaudience.ai/).

---

## 5. Privacy & Data Processor Governance

- **First-Party Data Processor Scope:** Origen v1.0 operates strictly as a first-party data processor, scoring customer-supplied records under customer instruction and authorization.
- **State Privacy Law Compliance:** We respect all state privacy laws covering sensitive personal information (SPI) and support customer opt-out, suppression, and deletion workflows.
- **Third-Party Audiences & Ad-Platform Neighborhood Cohorts:** For third-party graph distribution, automated state-level suppression, and advertising-platform-compliant aggregated neighborhood affinities, see **[Infinite Audience Graph](../infinite-audience-graph/README.md)**.

---

*Maintained by **Finn** (<finn@infiniteaudience.ai>) • Infinite Audience*