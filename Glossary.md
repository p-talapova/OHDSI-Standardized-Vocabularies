## Glossary

| Term | Definition |
|------|------------|
| **OHDSI Standardized Vocabularies** | A comprehensive and integrated set of terminologies used in OMOP CDM, maintained centrally by OHDSI. They consist of curated and harmonized vocabularies like SNOMED, LOINC, RxNorm, ICD, etc., and are implemented via vocabulary tables in the OMOP CDM. |
| **OHDSI Athena** | OHDSI web interface for browsing and downloading OHDSI Standardized Vocabularies and inspecting concepts, their attributes, synonyms, domains, and relationships. |
| **Vocabulary Schema** | A subset of the OMOP CDM schema dedicated to vocabulary management, including tables such as CONCEPT, CONCEPT_RELATIONSHIP, CONCEPT_ANCESTOR, CONCEPT_SYNONYM, VOCABULARY, DOMAIN, CONCEPT_CLASS, and RELATIONSHIP. |
| **Concept** | In OMOP, the fundamental semantic unit representing any discrete entity in the health data ecosystem. Concepts encompass not only clinical entities (e.g., diagnoses, medications, procedures, laboratory measurements) but also administrative, contextual, and metadata constructs (e.g., visit types, measurement units, provider specialties, value categories). Each concept is uniquely identified by a stable `concept_id` and resides in the `CONCEPT` table. |
| **Mapping** (a map) | A defined link between a concept (term) in one code system or dataset and a concept in another code system (sometimes the same one) that has the same or very similar meaning. In OMOP, mapping is the process of transforming a source concept into a standard concept using `Maps to` and `Maps to value` relationships. |
| **OHDSI Usagi** | OHDSI desktop tool that suggests candidate standard concepts for source terms using string similarity, which is used to build mappings and export them into tables. |
| **Concept ID** | An integer key that uniquely identifies a concept in OHDSI Vocabularies and is used as a reference key in all *_concept_id fields across various OMOP tables. |
| **Source Concept** | Concept that represents the original code from the source system (often non-standard) in its original state (before mapping to a standard concept). |
| **Standard Concept** |Concept designated as Sstandard in OMOP and used to represent clinical facts in CDM tables in standardized way (after mapping from source concepts). |
| **Custom Concept** | Standard concept created/maintained by users when no suitable external standard code exists. They are usually assigned with the concept_id from the 2bil+ range. |
| **Classification Concept** | Concept used for grouping and hierarchy (roll-up) purposes, not typically for recording patient-level data. |
| **Concept Synonym** | Alternative concept name (synonym, abbreviation, translation) linked to a concept_id to support various representations, flexible search, and matching. |
| **Invalid Reason** | Flag on a concept indicating why it is no longer valid (e.g., deprecated or upgraded and replaced). |
| **Source Vocabulary** | Coding system in which the original data are recorded (e.g., ICD10CM, local lab codes). |
| **Target Vocabulary** | Destination vocabulary to which source codes are mapped (e.g., SNOMED for conditions, RxNorm for drugs). |
| **Vocabulary ID** | Short identifier of the vocabulary a concept belongs to (e.g., `ICD10CM`, `SNOMED`, `RxNorm`). |
| **Domain ID** | High-level category (Condition, Drug, Procedure, Measurement, Observation, Device, etc.) that defines which semantics space and set of rules a concept belongs to, and designates the CDM table that should store the concept. |
| **Concept Class ID** | Subtype defined by the external vocabulary authors (e.g., Clinical Finding, Ingredient, Brand Name) and used to organize concepts semantically or structurally. |
| **Relationship ID** | Short identifier of the relationship between two concepts (e.g., Is a, Subsumes, Maps to, Maps to value). |
| **Maps to / Maps to value** | Special relationships used for mapping of source codes to standard concepts: Maps to links to a primary standard concept; Maps to value links it to an additional value/detail concept (e.g., result, historical condition, severity); it is only used for Measurement and Observation concepts, where the second concept populates the value_as_concept_id field. |
| **One-to-one mapping** | An preferred mapping scenario (also called an equivalent mapping) is when the target Standard concept expresses exactly the same clinical meaning as the source term and fully preserves its intent. |
| **One-to-many mapping** | Mapping scenario where a single source code maps to multiple standard concepts (e.g., a combined diagnosis that maps to the two separate SNOMED conditions, multicomponent drugs that maps to several separate RxNorm/RxNorm Extension Ingredients). |
| **Concept Set** | A collection of one or more OMOP concepts (usually standard and/or classification concepts) used to define a clinical idea in phenotyping, cohort definitions, or analyses. Often created in ATLAS. |
