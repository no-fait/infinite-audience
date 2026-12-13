# Origen by Infinite Audience v1.0.1

**Release Tag:** `origen-v1.0.1`  
**Release Date:** December 2026  
**Specification:** v1.0.1 (aligns public output contract to the 11-column first-party export; independent of Graph and Platform API versions, with the [Infinite Audience Platform](https://github.com/no-fait/infinite-audience/tree/main/products/infinite-audience-platform) OpenAPI contract governing API requests and responses)  

---

### Release Highlights
**Origen by Infinite Audience v1.0.1** aligns the public JSON schema and specification with the 11-column customer-authorized first-party batch processor output contract.

- **Uniform `religion` Output Field Added to Schema & Specification:** Documents `religion` (`Predicted religious heritage affinity returned uniformly within customer-authorized first-party processor exports`) directly after `language` in `SPECIFICATION.md` and `origen_contract_v1.0.1.json` (11 total output columns including `row_id`).
- **Maintained Taxonomy & Input Contract:** Preserves the 16 macro cultural groups, 123 commercially substantial cultural affinities (across 148 modeled origins), 56 cleared preferred languages, and 12 core + optional `full_name` input signals from `origen-v1.0`.

---

*Maintained by **Finn** (<finn@infiniteaudience.ai>) • Infinite Audience*

---

### Downloadable Assets & Specifications
- `origen_contract_v1.0.1.json`: JSON Schema for Origen v1.0.1 input and 11-column output records.
- `origen_taxonomy_v1.0.1.json`: Machine-readable reference catalog of all 16 macro cultural groups, 123 affinities, and 56 cleared languages.
- `SPECIFICATION.md`: Complete standalone v1.0.1 specification.
