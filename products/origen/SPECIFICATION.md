# Origen by Infinite Audience: Specification (v1.1)

**Product Specification:** v1.1 (independent of Platform API and Graph versions; the [Infinite Audience Platform](../infinite-audience-platform/README.md) OpenAPI contract governs API requests and responses)  
**Release Tag:** `origen-v1.1`  
**Product Directory:** `products/origen/`  

---

## 1. Overview & Capabilities

**Origen by Infinite Audience** is a standalone first-party cultural affinity and preferred spoken language data processor built for compliant multicultural marketing, customer experience personalization, and localized creative activation.

Legacy providers collapse diverse communities into coarse top-level labels. Origen combines calibrated name intelligence with neighborhood demographic and commercial context (such as cultural restaurants, bakeries, and specialty grocers) to return primary and gated secondary cultural affinities, preferred spoken language, spoken English proficiency tier, and transparent confidence scores.

### What Is New in v1.1
- **Optional `dob` Input (14th Column):** Accepts full dates (`YYYY-MM-DD`, `MM/DD/YYYY`) or bare 4-digit birth years (`YYYY`) to refine spoken language proficiency and generational heritage priors while remaining 100% backwards-compatible when omitted.
- **Language Proficiency Tier (`language_proficiency_tier`):** Adds a four-value Title Case classification (`English Only`, `English-Dominant Bilingual`, `Non-English Dominant Bilingual`, `Limited English Proficiency`) on first-party processor exports.
- **Calibrated Macro Race Confidence (`race_confidence`):** Returns a standalone calibrated probability score (`0.0` to `1.0`) for the assigned federal OMB macro `race` category.
- **Gated Secondary Affinity (`cultural_affinity_secondary`):** Suppresses low-evidence or redundant runner-ups so downstream teams only see meaningful dual-heritage signals.
- **Expanded Language & Regional Coverage:** Adds `Haitian Creole` (57 cleared commercial languages across 67 modeled languages), expands geographic boundary coverage to all 50 states including Alaska and Hawaii, adds 11 standardized religious heritage categories (including `Mormon`), and improves disambiguation for married surnames, regional sub-origins, and multi-syllable East Asian given names.

### Modeling Scale & Signal Depth
- **280K+** scored name and linguistic signals across global naming traditions
- **26M+** multi-resolution U.S. micro-neighborhood profiles covering all 50 states (including Alaska and Hawaii)
- **100+** cultural commercial venue categories supporting local enclave context
- **123** commercially substantial cultural affinities across **16** macro cultural groups (**148** modeled origins)
- **57** cleared preferred spoken languages across **67** modeled languages
- **4** standardized spoken English proficiency tiers

---

## 2. Input & Output Contract

### Input Fields (`input_record`)

Origen accepts 12 core input columns plus optional `full_name` (13th) and optional `dob` (14th), resolving geography and names deterministically:
1. **`point`** (Tier 1 location): Used directly when a pre-geocoded geospatial point is provided (skips street geocoding).
2. **`latitude` + `longitude`** (Tier 2 location): Converted directly when valid coordinates are supplied (ignoring `(0, 0)` and out-of-range values).
3. **Street Address (`address_1`, `address_2`, `city`, `state`, `zip`)** (Tier 3 location): Resolves rooftop or ZIP-level context when coordinates are omitted, falling back cleanly to primary `city` + `state` when `zip` is missing.
4. **Name Precedence (`first_name` / `last_name` -> `full_name`)**: Explicit `first_name` and `last_name` always take precedence. When both are blank or omitted and `full_name` is provided, Origen parses `full_name` automatically (including `"Last, First Middle"`, honorifics like `Dr.` / `Mrs.`, suffixes like `Jr.` / `III`, and compound surnames). Retained maiden middle names and hyphenated surnames are evaluated directly during scoring.
5. **Optional Age Context (`dob`)**: When supplied, birth year refines language proficiency tier and generational heritage calibration. Sentinel dates (such as `1900-01-01`) and blank values are ignored cleanly with zero scoring penalty.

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
| `full_name` | Optional 13th input column. Parsed automatically when both `first_name` and `last_name` are omitted. |
| `dob` | Optional 14th input column. Full date (`YYYY-MM-DD`, `MM/DD/YYYY`) or bare 4-digit birth year (`YYYY`). |

### What Signals Produce Results

Every combination returns a scored row (the engine never drops rows), with `confidence_score` and `race_confidence` scaling automatically based on which signals were present:

| Signal Combination | What Happens | Relative Confidence |
| :--- | :--- | :---: |
| **Name + `point`, `latitude`/`longitude`, or `address_1` + `zip`** *(or `address_1` + `city` + `state`)* | Full scoring: name priors combined with exact micro-neighborhood demographic and commercial venue context. | **Highest** |
| **Name + `zip` (or `city` + `state` alone)** | Resolves to the ZIP centroid and combines with name priors. | **High** |
| **Name only (`first_name` + `last_name`, or `full_name`)** | Skips geography cleanly and scores from name priors alone (optional `middle_name` strengthens disambiguation). | **Moderate** |
| **Location only (`point`, coordinates, address + `zip`, or `zip`)** | Scores from the neighborhood demographic and commercial venue profile alone (no individual name signal). | **Lower** |
| **No name and no resolvable location** | Does not error; returns national baseline with `confidence_score = 0.0500` and `race_confidence = 0.0500` so callers can filter out unscorable rows cleanly. | **Floor (`0.05`)** |

### Output Fields (`output_record`)

| Field | Type | Description |
| :--- | :--- | :--- |
| `row_id` | `string` | Caller correlation identifier echoed unchanged. |
| `race` | `string` | Assigned federal OMB macro category (`White`, `Black`, `Hispanic`, `Asian`, `AIAN`, `NHPI`, `Two or More Races`, `Other`). |
| `race_confidence` | `number` | Calibrated probability estimate (`0.0` to `1.0`) for the assigned macro `race` category (`0.05` floor on unscorable rows). |
| `cultural_affinity_group` | `string` | Macro cultural group across the 16 heritage categories. |
| `cultural_affinity` | `string` | Primary cultural affinity prediction (across 123 commercial affinities / 148 origins). |
| `cultural_affinity_secondary` | `string` | Gated secondary ranked affinity candidate when independent runner-up evidence clears the threshold; otherwise `null`. |
| `country_of_origin` | `string` | Heritage country or territory corresponding to the primary affinity. |
| `language` | `string` | Preferred spoken language (`57` cleared commercial languages across `67` modeled languages, including `Haitian Creole`). |
| `language_proficiency_tier` | `string` | Four-tier English proficiency classification: `English Only`, `English-Dominant Bilingual`, `Non-English Dominant Bilingual`, or `Limited English Proficiency`. |
| `religion` | `string` | Predicted religious heritage affinity across 11 standardized categories (including `Mormon`) returned uniformly within customer-authorized first-party processor exports. |
| `top1_prob` | `number` | Estimated likelihood (`0.0` to `1.0`) that the primary `cultural_affinity` is the best match. |
| `top2_prob` | `number` | Estimated likelihood (`0.0` to `1.0`) for the gated runner-up `cultural_affinity_secondary` (`0.0` when suppressed). |
| `confidence_score` | `number` | Overall reliability score (`0.0` to `1.0`) for filtering and ranking records, reflecting input completeness, top-1 margin, and signal agreement. |

---

## 3. Cultural Affinity & Language Taxonomy

All 16 macro cultural groups, 123 commercially substantial cultural affinities, 57 cleared preferred languages, 4 spoken English proficiency tiers, and 11 religion categories are enumerated in [`origen_taxonomy_v1.1.json`](origen_taxonomy_v1.1.json).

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

Origen v1.1 runs natively within the **[Infinite Audience Platform](../infinite-audience-platform/README.md)**. Request transport, asynchronous file batch execution, MCP tool schemas, authentication, and endpoints are governed independently by the [Infinite Audience Platform OpenAPI specification](../infinite-audience-platform/openapi.yaml) and [Platform Documentation](https://docs.infiniteaudience.ai/).

---

## 5. Privacy & Data Processor Governance

- **First-Party Data Processor Scope:** Origen v1.1 operates strictly as a first-party data processor, scoring customer-supplied records under customer instruction and authorization.
- **State Privacy Law Compliance:** We respect all state privacy laws covering sensitive personal information (SPI) and support customer opt-out, suppression, and deletion workflows.
- **Third-Party Audiences & Ad-Platform Neighborhood Cohorts:** For third-party graph distribution, automated state-level suppression, and advertising-platform-compliant aggregated neighborhood affinities, see **[Infinite Audience Graph](../infinite-audience-graph/README.md)**.

---

*Maintained by **Finn** (<finn@infiniteaudience.ai>) • Infinite Audience*
