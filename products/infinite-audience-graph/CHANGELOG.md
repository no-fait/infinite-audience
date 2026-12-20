# Changelog — Infinite Audience Graph

All notable releases, schema evolutions, and coverage changes for the Infinite Audience Graph are documented here.

## [Infinite Audience Graph v1.6.5.0] - December 20, 2026

**Release Tag:** `iag-v1.6.5.0` | **Vintage:** December 2026

### 📊 Graph Scale
- **Resolved Individuals:** **247,383,187** verified consumer profiles

### 🆕 Added Attributes (35)
- `cultural_affinity` (`STRING` • *Demographics & Household*): Origen inferred cultural affinity across 148 origins for active consumers. Automatically masked in 21 states with sensitive personal information (SPI) restrictions and governed under California DROP and Limit-SPI controls; available exclusively for compliant, governance-approved use cases.
- `cultural_affinity_group` (`STRING` • *Demographics & Household*): Origen macro cultural affinity group across 16 cultural regions for active consumers. Automatically masked in 21 states with sensitive personal information (SPI) restrictions and governed under California DROP and Limit-SPI controls; available exclusively for compliant, governance-approved use cases.
- `language_preference` (`STRING` • *Demographics & Household*): Origen predicted primary home language preference across all 50 U.S. states.
- `race` (`STRING` • *Demographics & Household*): Origen inferred primary race/ethnicity across 8 categories (White, Hispanic, Black, Asian, AIAN, NHPI, Two or More Races, Other) for active consumers. Automatically masked in 21 states with sensitive personal information (SPI) restrictions and governed under California DROP and Limit-SPI controls; excluded from Housing, Employment, and Credit (HEC) and general-audience ad targeting.
- `acs_bachelors_arts_humanities_rate` (`FLOAT64` • *Census Demographics & Socioeconomic*): P: Bachelor's degree holders in Literature/Languages, Liberal Arts/History, Visual/Performing Arts, Communications, or Other / bachelors_degree_or_higher_pop (ACS B15012_(012..016) / B15012_001E, Block Group w/ Tract fallback)
- `acs_bachelors_business_rate` (`FLOAT64` • *Census Demographics & Socioeconomic*): P: Bachelor's degree holders in Business / bachelors_degree_or_higher_pop (ACS B15012_010E / B15012_001E, Block Group w/ Tract fallback)
- `acs_bachelors_education_rate` (`FLOAT64` • *Census Demographics & Socioeconomic*): P: Bachelor's degree holders in Education / bachelors_degree_or_higher_pop (ACS B15012_011E / B15012_001E, Block Group w/ Tract fallback)
- `acs_bachelors_health_science_related_rate` (`FLOAT64` • *Census Demographics & Socioeconomic*): P: Bachelor's degree holders in Science and Engineering Related Fields (incl. Nursing/Health) / bachelors_degree_or_higher_pop (ACS B15012_009E / B15012_001E, Block Group w/ Tract fallback)
- `acs_bachelors_psychology_social_sci_rate` (`FLOAT64` • *Census Demographics & Socioeconomic*): P: Bachelor's degree holders in Psychology or Social Sciences / bachelors_degree_or_higher_pop (ACS B15012_(005+006) / B15012_001E, Block Group w/ Tract fallback)
- `acs_bachelors_stem_rate` (`FLOAT64` • *Census Demographics & Socioeconomic*): P: Bachelor's degree holders in Computers/Math, Bio/Ag, Physical Sciences, Engineering, or Multidisciplinary / bachelors_degree_or_higher_pop (ACS B15012_(002+003+004+007+008) / B15012_001E, Block Group w/ Tract fallback)
- `acs_broadband_internet_rate` (`FLOAT64` • *Census Demographics & Socioeconomic*): P: Households with broadband internet of any type / households (ACS B28002_004E / B28002_001E, Block Group w/ Tract fallback)
- `acs_cable_fiber_dsl_internet_rate` (`FLOAT64` • *Census Demographics & Socioeconomic*): P: Households with fixed broadband (cable, fiber optic, or DSL) / households (ACS B28002_007E / B28002_001E, Block Group w/ Tract fallback)
- `acs_cellular_only_internet_rate` (`FLOAT64` • *Census Demographics & Socioeconomic*): P: Households with cellular data plan and no other internet subscription / households (ACS B28002_006E / B28002_001E, Block Group w/ Tract fallback)
- `acs_desktop_or_laptop_rate` (`FLOAT64` • *Census Demographics & Socioeconomic*): P: Households with a desktop or laptop computer / households (ACS B28001_003E / B28001_001E, Block Group w/ Tract fallback)
- `acs_foreign_born_pop_rate` (`FLOAT64` • *Census Demographics & Socioeconomic*): P: Foreign-born population / total_pop (ACS B05002_013E / B05002_001E)
- `acs_health_ins_direct_purchase_only_rate` (`FLOAT64` • *Census Demographics & Socioeconomic*): P: Civilian noninstitutionalized population with direct-purchase health insurance only / civilian_noninstitutionalized_pop (ACS B27010_(005+021+037+054) / B27010_001E, Block Group w/ Tract fallback)
- `acs_health_ins_employer_only_rate` (`FLOAT64` • *Census Demographics & Socioeconomic*): P: Civilian noninstitutionalized population with employer-based health insurance only / civilian_noninstitutionalized_pop (ACS B27010_(004+020+036+053) / B27010_001E, Block Group w/ Tract fallback)
- `acs_health_ins_medicaid_means_tested_rate` (`FLOAT64` • *Census Demographics & Socioeconomic*): P: Civilian noninstitutionalized population with Medicaid or Medicare+Medicaid coverage / civilian_noninstitutionalized_pop (ACS B27010_(007+013+023+029+039+046+062) / B27010_001E, Block Group w/ Tract fallback)
- `acs_health_ins_medicare_rate` (`FLOAT64` • *Census Demographics & Socioeconomic*): P: Civilian noninstitutionalized population with Medicare coverage (alone or combined) / civilian_noninstitutionalized_pop (ACS B27010_(006+012+013+022+028+029+038+044+045+046+055+060+061+062) / B27010_001E, Block Group w/ Tract fallback)
- `acs_heating_fuel_electricity_rate` (`FLOAT64` • *Census Demographics & Socioeconomic*): P: Occupied housing units heated primarily by electricity / occupied_housing_units (ACS B25040_004E / B25040_001E, Block Group w/ Tract fallback)
- `acs_heating_fuel_oil_kerosene_rate` (`FLOAT64` • *Census Demographics & Socioeconomic*): P: Occupied housing units heated primarily by fuel oil or kerosene / occupied_housing_units (ACS B25040_005E / B25040_001E, Block Group w/ Tract fallback)
- `acs_heating_fuel_propane_rate` (`FLOAT64` • *Census Demographics & Socioeconomic*): P: Occupied housing units heated primarily by bottled, tank, or LP gas / occupied_housing_units (ACS B25040_003E / B25040_001E, Block Group w/ Tract fallback)
- `acs_heating_fuel_solar_rate` (`FLOAT64` • *Census Demographics & Socioeconomic*): P: Occupied housing units heated primarily by solar energy / occupied_housing_units (ACS B25040_008E / B25040_001E, Block Group w/ Tract fallback)
- `acs_heating_fuel_utility_gas_rate` (`FLOAT64` • *Census Demographics & Socioeconomic*): P: Occupied housing units heated primarily by utility gas / occupied_housing_units (ACS B25040_002E / B25040_001E, Block Group w/ Tract fallback)
- `acs_heating_fuel_wood_rate` (`FLOAT64` • *Census Demographics & Socioeconomic*): P: Occupied housing units heated primarily by wood / occupied_housing_units (ACS B25040_007E / B25040_001E, Block Group w/ Tract fallback)
- `acs_housing_built_2000_to_2009_rate` (`FLOAT64` • *Census Demographics & Socioeconomic*): P: housing_built_2000_to_2009 / housing_units (ACS B25034_004E / B25034_001E, Block Group w/ Tract fallback)
- `acs_housing_built_2010_to_2019_rate` (`FLOAT64` • *Census Demographics & Socioeconomic*): P: housing_built_2010_to_2019 / housing_units (ACS B25034_003E / B25034_001E, Block Group w/ Tract fallback)
- `acs_housing_built_2020_or_later_rate` (`FLOAT64` • *Census Demographics & Socioeconomic*): P: housing_built_2020_or_later / housing_units (ACS B25034_002E / B25034_001E, Block Group w/ Tract fallback)
- `acs_no_computer_rate` (`FLOAT64` • *Census Demographics & Socioeconomic*): P: Households with no computing device / households (ACS B28001_011E / B28001_001E, Block Group w/ Tract fallback)
- `acs_no_internet_access_rate` (`FLOAT64` • *Census Demographics & Socioeconomic*): P: Households with no internet access / households (ACS B28002_013E / B28002_001E, Block Group w/ Tract fallback)
- `acs_satellite_internet_rate` (`FLOAT64` • *Census Demographics & Socioeconomic*): P: Households with satellite internet service / households (ACS B28002_009E / B28002_001E, Block Group w/ Tract fallback)
- `acs_smartphone_only_device_rate` (`FLOAT64` • *Census Demographics & Socioeconomic*): P: Households with a smartphone and no other computing device / households (ACS B28001_006E / B28001_001E, Block Group w/ Tract fallback)
- `acs_smartphone_rate` (`FLOAT64` • *Census Demographics & Socioeconomic*): P: Households with a smartphone / households (ACS B28001_005E / B28001_001E, Block Group w/ Tract fallback)
- `acs_uninsured_pop_rate` (`FLOAT64` • *Census Demographics & Socioeconomic*): P: Civilian noninstitutionalized population with no health insurance coverage / civilian_noninstitutionalized_pop (ACS B27010_(017+033+050+066) / B27010_001E, Block Group w/ Tract fallback)
- `acs_veteran_pop_rate` (`FLOAT64` • *Census Demographics & Socioeconomic*): P: Civilian veterans aged 18+ / civilian_pop_18_over (ACS B21001_002E / B21001_001E, Block Group w/ Tract fallback)

### 🔄 Modified Attributes (1)
- `behavioral_propensities` (*Media & Behavioral*): updated description

### 🗑️ Removed Attributes (2)
- `acs_housing_built_2000_to_2004_rate` (*Census Demographics & Socioeconomic*)
- `acs_housing_built_2005_or_later_rate` (*Census Demographics & Socioeconomic*)

## 🚀 What's New in v1.6.5.0

### 1. Nationwide Language Preference & Privacy-Governed Cultural Demographics
- **Primary Home Language (`language_preference` • `STRING`)**: Added nationwide predicted primary home language preference across all 50 U.S. states in *Demographics & Household*.
- **Governed Sensitive Demographic Attributes (`race`, `cultural_affinity`, `cultural_affinity_group` • `STRING`)**: Introduced three new sensitive attributes spanning 8 race/ethnicity categories, 148 cultural affinities, and 16 macro cultural regions. These fields are **automatically masked in 21 states** with sensitive personal information (SPI) restrictions and available exclusively for compliant, governance-approved use cases.

### 2. Expanded 2020–2024 Neighborhood Socioeconomic Signals (31 New Attributes)
- **Digital Connectivity & Devices (9 attributes)**: Broadband adoption, fixed cable/fiber/DSL, cellular-only, satellite, no internet access, desktop/laptop ownership, smartphone ownership, smartphone-only households, and no-computer households.
- **Bachelor's Degree Fields of Study (6 attributes)**: Share of degree holders in STEM, Health & Science-Related Fields, Business, Education, Psychology & Social Sciences, and Arts & Humanities.
- **Home Heating & Energy Mix (6 attributes)**: Occupied homes heated primarily by electricity, utility gas, propane, fuel oil/kerosene, wood, or solar energy.
- **Health Insurance Coverage (5 attributes)**: Employer-only, direct-purchase-only, Medicare, Medicaid/means-tested coverage, and uninsured population rates.
- **Updated Housing Construction Decades (3 attributes)**: Homes built **2000–2009**, **2010–2019**, and **2020 or later**, replacing the retired *2000–2004* and *2005 or later* brackets.
- **Population Benchmarks (2 attributes)**: Foreign-born population share and civilian veteran (18+) population share.

---

## 🛠️ Graph & Platform Improvements

- **Infinite Vectors Recalibration (5×12×36 Taxonomy)**: Recalibrated consumer embeddings and Infinite Vectors assignments across the updated graph while preserving the published hierarchy of **5 macro-dimensions**, **12 lifestyle groups**, and **36 consumer personas**.
- **Updated Neighborhood Demographic Baselines**: Refreshed foundational geographic and community baselines to the latest 2020 decennial and 2020–2024 five-year community estimates for sharper regional calibration.

---

## 🛡️ Data Quality & Outlier Sanitization

- **Young-Adult Household Housing De-Biasing**: Corrected homeownership bleed for young adults residing in a parent's household so co-residing adults retain accurate single-family dwelling context without inheriting parental homeownership status.
- **Sparse & Rural Neighborhood Calibration**: Improved local amenity scoring in low-density and rural areas using adaptive catchments and neutral zero-venue handling to prevent inflated neighborhood attribution.
- **Healthcare Provider Evidence Hygiene**: Removed non-empirical synthetic Medicaid provider attributes and updated telehealth verification labeling to rely strictly on empirically supported licensing and utilization sources.

---
*Maintained by **Finn** (<finn@infiniteaudience.ai>) • Infinite Audience*

---

## [Infinite Audience Graph v1.5.4.0] - November 25, 2026

**Release Tag:** `iag-v1.5.4.0` | **Vintage:** November 2026

### 📊 Graph Scale
- **Resolved Individuals:** **243,393,313** verified consumer profiles

### 🆕 Added Attributes (3)
- `infinite_vector` (`STRING` • *Audiences & Segments*): Specific consumer persona (36 Infinite Vectors segments) summarizing who the individual is across demographics, home and neighborhood context, and everyday interests.
- `infinite_vector_group` (`STRING` • *Audiences & Segments*): Broad consumer lifestyle group (12 parent cohorts) organizing individuals by life stage, household makeup, and neighborhood setting.
- `has_adult_children` (`BOOL` • *Demographics & Household*): Indicates whether the individual is a parent of grown adult children (age 18+), either living at home or living independently.

### 🔄 Modified Attributes (2)
- `number_of_children` (*Demographics & Household*): updated description
- `behavioral_propensities` (*Media & Behavioral*): updated description

## 🚀 What's New in v1.5.4.0

### 1. Nationwide Infinite Vectors Segmentation (5×12×36 Taxonomy)
- **Full-Graph Persona & Lifestyle Coverage**: Launched Infinite Vectors nationwide across all active U.S. consumer profiles, organizing consumers into a structured three-tier hierarchy of **5 life-stage macro-dimensions**, **12 broad lifestyle groups**, and **36 specific consumer personas** grounded in demographics, household wealth, home and neighborhood context, and everyday interests.
- **2 New Customer-Facing *Audiences & Segments* Attributes**:
  - **Infinite Vector Group** (`infinite_vector_group` • `STRING`): Assigns each consumer to one of **12 parent lifestyle cohorts** across five life-stage macro-dimensions (*Early Career & Urban Singles*, *Young & Growing Families*, *Midlife Family Years*, *Midlife Independents*, and *Empty Nesters & Retirees*)—spanning *Young Suburban Starters*, *City Neighborhood Singles*, *Young Suburban Families*, *Urban Young Households*, *Affluent Suburban Estates*, *Town & Country Families*, *Established Suburban Families*, *Suburban Midlife Singles*, *Established Working-Class Households*, *City Apartment Singles*, *Country & Hometown Empty Nesters*, and *Legacy Seniors & Retirees*.
  - **Infinite Vector** (`infinite_vector` • `STRING`): Assigns each consumer to one of **36 distinct leaf personas** (such as *Cap & Gown Suburbia*, *Metro Mavens*, *Playdates & Paychecks*, *Skyline Climbers*, and *Home Office & Homework*) for immediate audience profiling, lookalike storytelling, and campaign activation.

### 2. New Trending Audience: Resort-Nest Estate Parent
- **Ready-to-Activate Pre-Built Cohort**: Expanded the `infinite_audiences` catalog with **`Household: Resort-Nest Estate Parent`**, isolating high-net-worth homeowners (ages 48–74) with grown adult children who own luxury single-family homes and resort-amenity estates (pools, waterfront, golf course or golf community properties, or prime high-value residences).

### 3. Parenting & Multi-Generational Lifecycle Intelligence
- **Grown Children Indicator (`has_adult_children` • `BOOL`)**: Added a dedicated attribute in *Demographics & Household* identifying parents of grown adult children (age 18+), whether living independently or co-residing at home.
- **Active Minor Child Clarity**: Refined `number_of_children` (`1 - 2`, `3 - 5`, `6+`) and `has_children` so active minor-child households are cleanly separated from parents whose children have aged into adulthood.

---

## 🛠️ Graph & Platform Improvements

- **Unified Household & Marital Status Modeling**: Improved cross-surname co-resident couple unification in single-family residences and strengthened marital status modeling so verified solo residents, unpartnered seniors, and co-residing couples reflect accurate household sizes and relationship states.

---

## 🛡️ Data Quality & Outlier Sanitization

- **Multi-Signal Identity Coherence & Conflict Prevention**: Deployed identity coherence auditing to detect cross-record profile splicing, demographic contradictions, and feature-level inconsistencies, paired with age-, generational suffix-, and gender-concordance gates during profile consolidation to prevent parent/child and Sr./Jr. attribute contamination.
- **Biological Parent-Age Bounds & Junior-Adult Isolation**: Applied biological parent-age checks to retire legacy minor-child flags on senior profiles while preserving young-parent child signals in multi-generational households, and blocked parcel-level homeownership and household wealth attributes from bleeding onto young adults living in a parent's home.

---
*Maintained by **Finn** (<finn@infiniteaudience.ai>) • Infinite Audience*

## [Infinite Audience Graph v1.4.3.0] - October 28, 2026

**Release Tag:** `iag-v1.4.3.0` | **Vintage:** October 2026

### 📊 Graph Scale
- **Resolved Individuals:** **243,824,319** verified consumer profiles

### 🆕 Added Attributes (5)
- `professional_tier` (`STRING` • *Professional*): Universal 9-tier career seniority and organizational standing across the workforce.
- `professional_specialty` (`STRING` • *Professional*): Primary professional focus area, industry specialization, or functional discipline (e.g., Software, IT & Cloud Services, Management & Business Consulting, Real Estate Brokerage & Leasing, Architecture, Engineering & Surveying).
- `professional_specialties` (`ARRAY<STRING>` • *Professional*): All professional focus areas, industry specializations, and functional disciplines associated with the person (e.g., Software, IT & Cloud Services, Management & Business Consulting, Real Estate Brokerage & Leasing, Architecture, Engineering & Surveying).
- `professional_title` (`STRING` • *Professional*): Primary job title or role (e.g., Chief Executive Officer, Software Engineer, Managing Partner).
- `professional_titles` (`ARRAY<STRING>` • *Professional*): All job titles and roles held by the person (e.g., Chief Executive Officer, Board Director, Managing Partner).

### 🚀 What's New in v1.4.3.0

#### 1. National Identity Graph Expansion (`243.8M` Verified Consumer Profiles)
- **Expanded Consumer Footprint (`+28.1M` Resolved Individuals)**: Increased verified US adult coverage from `215,677,380` to **243,824,319** resolved individuals (`+28,146,939` / `+13.1%`).
- **Verification-Driven Survivor Selection**: Upgraded entity resolution prioritization so multi-source verified identity anchors take precedence during record consolidation while preserving full contact, household, and professional linkage across merged records.

#### 2. New 15th Core Category: `Professional`
- **Dedicated `Professional` Enrichment Dimension**: Introduced `Professional` as the 15th canonical category in the Infinite Audience Graph, linking verified professional credentials, specializations, and job roles directly to personal household identity.
- **5 New Customer-Facing `Professional` Attributes**:
  - **Professional Tier** (`professional_tier` • `STRING`): Universal 9-tier career seniority and organizational standing across the workforce (`Business Owner & Principal`, `C-Suite & Executive`, `VP & Department Head`, `Director & Senior Manager`, `Manager & Supervisor`, `Senior Practitioner & Principal Specialist`, `Mid-Level & Licensed Professional`, `Skilled Trade & Technical`, `Administrative, Support & Entry-Level`).
  - **Professional Specialty** (`professional_specialty` • `STRING`): Primary professional focus area, industry specialization, or functional discipline (e.g., Software, IT & Cloud Services, Management & Business Consulting, Real Estate Brokerage & Leasing, Architecture, Engineering & Surveying).
  - **Professional Specialties** (`professional_specialties` • `ARRAY<STRING>`): All professional focus areas, industry specializations, and functional disciplines associated with the person (e.g., Software, IT & Cloud Services, Management & Business Consulting, Real Estate Brokerage & Leasing, Architecture, Engineering & Surveying).
  - **Professional Title** (`professional_title` • `STRING`): Primary job title or role (e.g., Chief Executive Officer, Software Engineer, Managing Partner).
  - **Professional Titles** (`professional_titles` • `ARRAY<STRING>`): All job titles and roles held by the person (e.g., Chief Executive Officer, Board Director, Managing Partner).

#### 3. Expanded `Infinite Audiences` Catalog (`166` Ready-to-Activate Cohorts)
- **166 Ready-to-Activate Pre-Built Cohorts**: Expanded the `infinite_audiences` catalog to **166** ready-to-activate cohorts across 9 governed domains (`HCP`, `SBO`, `Interests`, `Corporate`, `Wealth`, `Aviation`, `Civic`, `Household`, `Finance`).
- **Healthcare Professionals (`HCP:`) (`121` Cohorts)**: Added comprehensive clinical targeting across Physicians & Surgeons (`MD / DO`), Nurses (`RN`, `NP`, `CRNA`, `LPN`), Dentists (`DDS / DMD`), Pharmacists, Behavioral & Mental Health Clinicians (`LCSW`, `LPC`, `LMFT`, `BCBA`), Physical & Occupational Therapists (`PT`, `OT`, `SLP`), Private Practice Owners, High-Volume Medicare Prescribers, Key Opinion Leaders (`KOL`), and 70+ medical, surgical, and allied health subspecialties.
- **Small Business Owners (`SBO:`) (`21` Cohorts)**: Added verified business ownership cohorts including Small Business Employers (`2+ Employees`), High-Capitalization Commercial Enterprises (`$250k+ Loan`), Construction & Specialty Trade Contractors, Real Estate Brokers & Property Management Owners, Legal Practice & Law Firm Partners, Accounting, Tax & Financial Practice Owners, Restaurant, Hospitality & Craft Beverage Owners, Commercial Trucking & Fleet Operators, Agricultural Producers, Federal Contractors, and Veteran-, Woman-, and Minority-Owned Small Businesses.
- **Corporate Leadership (`Corporate:`), Institutional Finance (`Finance:`), & Civic (`Civic:`) (`8` Cohorts)**: Added C-Suite Public Insiders, Public Company Board Directors & Principal Shareholders, 401(k) & Benefit Plan Fiduciaries, Foreign Principal & Sovereign Representatives, PE / VC General Partners, Nonprofit & Institutional Executives, Foundation Trustees, and Labor Union Executives.
- **Patented Inventors & Technical (`Interests:`), Aviation (`Aviation:`), & Ultra-High-Net-Worth (`Wealth:`) (`14` Cohorts)**: Added Patented Inventors, Serial Patented Inventors (`3+ Patents`), AI & Machine Learning Inventors, Biotech & Life Sciences Inventors, Clean Energy & Climate Tech Inventors, Commercial Airline Captains, Certified Flight Instructors, Commercial Remote Drone Pilots, Private Aviators, Amateur Radio Operators, Private Jet Owners, Private Aircraft Owners, Superyacht Owners, and Luxury Yacht & Cruiser Owners.

---
*Maintained by **Finn** (<finn@infiniteaudience.ai>) • Infinite Audience*

## [Infinite Audience Graph v1.3.2.1] - September 30, 2026

**Release Tag:** `iag-v1.3.2.1` | **Vintage:** September 2026

### 📊 Graph Scale
- **Resolved Individuals:** **215,677,380** verified consumer profiles

### 🆕 Added Attributes (1)
- `infinite_audiences` (`ARRAY<STRING>` • *Audiences & Segments*): Array of active Infinite Audience cohorts

### 🗑️ Removed Attributes (5)
- `acs_female_female_households_rate` (*Census Demographics & Socioeconomic*)
- `acs_male_male_households_rate` (*Census Demographics & Socioeconomic*)
- `acs_speak_only_english_at_home_rate` (*Census Demographics & Socioeconomic*)
- `acs_speak_spanish_at_home_low_english_rate` (*Census Demographics & Socioeconomic*)
- `acs_speak_spanish_at_home_rate` (*Census Demographics & Socioeconomic*)

## 🚀 What's New in v1.3.2.1

### 1. Trending Audience Vectors: Multi-Generational Living
- **Boomerang Post-Grad Adult Cohort**: Synthesizes individual age brackets, highest educational attainment, and household co-residency signals to identify young adult graduates living with parents. Provides high-affinity reach for early-career financial services, personal mobility, and technology products.
- **Interrupted Empty Nester Parent Cohort**: Identifies mature homeowners and family heads with adult children remaining at or returning to the primary residence. Surfaces actionable signals for multi-generational household spend, delayed downsizing, and shared subscription services.

---
*Maintained by **Finn** (<finn@infiniteaudience.ai>) • Infinite Audience*

## [Infinite Audience Graph v1.2.2.0] - September 23, 2026

**Release Tag:** `iag-v1.2.2.0` | **Vintage:** September 2026

### 📊 Graph Scale
- **Resolved Individuals:** **215,677,380** verified consumer profiles

### 🆕 Added Attributes (21)
- `wildfire_risk_national_rank` (`FLOAT64` • *Environment & Risk*): Wildfire risk to homes percentile rank nationally.
- `wildfire_risk_state_rank` (`FLOAT64` • *Environment & Risk*): Wildfire risk to homes percentile rank within the state.
- `epa_pct_auto_ownership_0` (`FLOAT64` • *Transportation & Mobility*): Percentage of zero-car households.
- `epa_pct_auto_ownership_1` (`FLOAT64` • *Transportation & Mobility*): Percentage of one-car households.
- `epa_pct_auto_ownership_2p` (`FLOAT64` • *Transportation & Mobility*): Percentage of two-or-more car households.
- `epa_street_intersection_density` (`FLOAT64` • *Transportation & Mobility*): Density of multi-modal street intersections per square mile.
- `epa_transit_frequency` (`FLOAT64` • *Transportation & Mobility*): Aggregate peak transit service frequency per square mile.
- `epa_walkability_index` (`FLOAT64` • *Transportation & Mobility*): National Walkability Index score (1-20 scale) based on built environment characteristics.
- `county_subdivision_name` (`STRING` • *Geography*): Census Minor Civil Division (MCD) or Census County Division (CCD) legal/statistical name.
- `hud_fmr_1bed` (`FLOAT64` • *Economic Indicators*): HUD Fair Market Rent for a one-bedroom housing unit.
- `hud_fmr_2bed` (`FLOAT64` • *Economic Indicators*): HUD Fair Market Rent for a two-bedroom housing unit.
- `hud_fmr_3bed` (`FLOAT64` • *Economic Indicators*): HUD Fair Market Rent for a three-bedroom housing unit.
- `hud_fmr_4bed` (`FLOAT64` • *Economic Indicators*): HUD Fair Market Rent for a four-bedroom housing unit.
- `hud_fmr_studio` (`FLOAT64` • *Economic Indicators*): HUD Fair Market Rent for a studio or zero-bedroom housing unit.
- `is_gamer` (`BOOL` • *Media & Behavioral*): Video game enthusiast.
- `is_single_parent` (`BOOL` • *Demographics & Household*): Indicates whether the household is led by a single parent.
- `municipality_name` (`STRING` • *Geography*): Primary municipal government jurisdiction name (City, Borough, Township, or Town).
- `usda_convenience_stores_per_1k` (`FLOAT64` • *Census Demographics & Socioeconomic*): Number of convenience stores per 1,000 residents.
- `usda_grocery_stores_per_1k` (`FLOAT64` • *Census Demographics & Socioeconomic*): Number of grocery stores per 1,000 residents.
- `usda_recreation_facilities_per_1k` (`FLOAT64` • *Census Demographics & Socioeconomic*): Number of recreation and fitness facilities per 1,000 residents.
- `usda_snap_percentage` (`FLOAT64` • *Census Demographics & Socioeconomic*): Percentage of households participating in the Supplemental Nutrition Assistance Program (SNAP).

### 🔄 Modified Attributes (5)
- `emails` (*Identity*): type: `ARRAY<STRUCT<priority INT64, match_level STRING, email STRING>>` -> `ARRAY<STRUCT<priority INT64, match_level STRING, confidence_score FLOAT64, email STRING, email_domain_type STRING>>`, updated description
- `phones` (*Identity*): type: `ARRAY<STRUCT<priority INT64, match_level STRING, phone_type STRING, phone STRING>>` -> `ARRAY<STRUCT<priority INT64, match_level STRING, confidence_score FLOAT64, phone STRING, phone_type STRING>>`, updated description
- `household_size` (*Demographics & Household*): type: `NUMERIC` -> `INT64`, updated description
- `has_children` (*Demographics & Household*): type: `STRING` -> `BOOL`, updated description
- `home_has_pool` (*Financial & Property*): type: `STRING` -> `BOOL`, updated description

## 🚀 What's New in v1.2.2.0

### 1. Municipal Geography & Minor Civil Divisions (MCDs)
- **Township & Municipal Resolution**: Added `county_subdivision_name` to core geography, enabling sub-county targeting across 35,629 Minor Civil Divisions (MCDs), towns, and incorporated municipalities from US Census TIGER 2026.
- **Sub-County Granularity**: Marketers can now target local government jurisdictions, New England towns, and Midwestern townships with legal administrative boundaries.

### 2. Behavioral & Lifestyle Profiles
- **Gamer Profile**: Added the `is_gamer` boolean attribute within the Media & Behavioral category, identifying active video game and interactive media enthusiasts.

### 3. Contact Point Intelligence & Ranked Priority
- **Harmonized Contact STRUCTs**: Standardized `phones` and `emails` contact point arrays to symmetrical STRUCT schemas (`priority`, `match_level`, `confidence_score`, `value`, `domain_type`/`phone_type`).
- **Email Domain Classification**: Enriched emails with `email_domain_type` classification (`government`, `education`, `military`, `corporate`, `personal`) via deterministic rule engine.
- **Dynamic Priority & Confidence Ranking**: Applied confidence scoring and dynamic priority ordering so primary reachability points appear first in candidate arrays.

### 4. Environmental, Housing & Walkability Insights
- **EPA Smart Location & Mobility**: Integrated the EPA Smart Location Database into neighborhood metrics, featuring `epa_walkability_index`, `epa_transit_frequency`, `epa_street_intersection_density`, and auto-ownership distributions.
- **USDA Food Environment & Community**: Added grocery store density, convenience store density, recreation facility density, and SNAP participation rates.
- **HUD Fair Market Rents**: Integrated Section 8 50th percentile Fair Market Rents across Studio, 1-Bed, 2-Bed, 3-Bed, and 4-Bed units for local rental affordability modeling.
- **Wildfire Risk**: Enriched with national and state wildfire hazard risk percentiles (`wildfire_risk_national_rank`, `wildfire_risk_state_rank`).

---

## 🛠️ Graph & Platform Improvements

- **Unit-Gated Household Clustering**: Remediated commercial drop-point overclustering by gating household grouping on secondary unit numbers (`unit_norm`) and capping household clusters at 8 members.
- **Child Attribute Harmonization**: Harmonized child count, age bracket ranges, and presence flags across consumer profiles, converting boolean vendor fields to native SQL booleans.

---

## 🛡️ Data Quality & Outlier Sanitization

- **Census Rate Denominators**: Corrected ACS labor-force participation and vehicle ownership rate denominators to prevent sentinel division-by-zero or values $>1.0$.
- **FEMA NRI & DOE LEAD Outliers**: Sanitized FEMA National Risk Index sentinels (`-9999`) and DOE LEAD energy-burden ratio outliers.

---
*Maintained by **Finn** (<finn@infiniteaudience.ai>) • Infinite Audience*
## [Infinite Audience Graph v1.0.1.0] - August 31, 2026

**Release Tag:** `iag-v1.0.1.0` | **Vintage:** August 2026

### 🚀 Product Release Baseline
- **Active Schema**: 525 customer-facing attributes across 12 core categories.
- **National Linkage Graph**: Complete nation-wide US consumer graph connecting individual, household, and property insights.

---
*Maintained by **Finn** (<finn@infiniteaudience.ai>) • Infinite Audience*
