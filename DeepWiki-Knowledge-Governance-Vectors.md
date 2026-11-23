<!-- Generated from QuanuX/Symphony DeepWiki. Edit the source documentation for lasting changes. -->

# Knowledge Governance Vectors

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [knowledge/sclv/CHANGELOG.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sclv/CHANGELOG.md)
- [knowledge/skvi/INDEX.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/INDEX.md)
- [knowledge/sov/SSH-CARRIER.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sov/SSH-CARRIER.md)
- [modules/sbv-engine/M2-M3-READINESS.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/M2-M3-READINESS.json)
- [modules/sbv-engine/M3-QUALIFICATION.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/M3-QUALIFICATION.md)
- [modules/sbv-engine/tests/dataset_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/dataset_test.cpp)
- [modules/sbv-engine/tests/execution_partitioned_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/execution_partitioned_test.cpp)
- [modules/sbv-engine/tests/planning_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/planning_test.cpp)
- [modules/sbv-engine/tests/provider_integration_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/provider_integration_test.cpp)
- [modules/sbv-engine/tests/research_partitioned_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/research_partitioned_test.cpp)
- [modules/sbv-engine/tests/research_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/research_test.cpp)
- [modules/sbv-engine/tests/resource_admission_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/resource_admission_test.cpp)
- [modules/sbv-engine/tests/select_view_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/select_view_test.cpp)
- [modules/sbv-engine/tests/split_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/split_test.cpp)
- [tools/qxctl/COMMANDS.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/COMMANDS.json)
- [tools/qxctl/FEATURES.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/FEATURES.md)
- [tools/qxctl/MANIFEST.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/MANIFEST.md)
- [tools/qxctl/cmd/qxctl/command_manifest_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/command_manifest_test.go)

</details>



## Purpose and Scope

The Knowledge Governance Vectors subsystem establishes declarative authority, audit tracking, semantic feature registration, and publication boundaries across the Symphony monorepo. Rather than relying on implicit conventions or distributed configuration, the platform uses structured vector registries under the `knowledge/` tree and module paths to declare truth roles, track provenance, and enforce deterministic validation.

The governance vector architecture comprises five primary components:
- **SKVI** (Source Knowledge Vector Index): Routes canonical files and maps semantic ownership [knowledge/skvi/INDEX.md:1-22](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/INDEX.md?plain=1#L1-L22).
- **SCLV** (Change Log Vector Ledger): Records structured historical changes against indexed surfaces [knowledge/sclv/CHANGELOG.md:1-13](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sclv/CHANGELOG.md?plain=1#L1-L13).
- **SSFV** (Semantic Feature Registry): Declares system capabilities, cross-vector references, and module ownership [tools/qxctl/FEATURES.md:1-47](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/FEATURES.md?plain=1#L1-L47).
- **SODV** (Publication Truth): Governs release documentation evidence and public projections [knowledge/sclv/CHANGELOG.md:17-23](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sclv/CHANGELOG.md?plain=1#L17-L23).
- **SACV/SAV/SEV**: Additional validation, versioning, and evolution vectors that maintain platform integrity.

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
      SKVI["SKVI Routing Table"] -->|Indexes| CanonicalDocs["Canonical Markdown & Schemas"]
      SCLV["SCLV Change Ledger"] -->|Records| ChangeTruth["Structured Change Records"]
      SSFV["SSFV Feature Registry"] -->|Declares| FeatureContracts["Semantic Features & Profiles"]
      SODV["SODV Publication Truth"] -->|Governs| PublicProjections["Release Documentation & Evidence"]
    end
    subgraph "CodeEntitySpace"
      Validator["tools/symphony-validator"] -->|Checks| SKVI
      Validator -->|Checks| SCLV
      QxctlCmd["tools/qxctl/cmd/qxctl"] -->|Invokes| FeatureBindings["Command Registry & Schemas"]
      EngineCore["internal/knowledgeengine"] -->|Executes| BoundedOperations["Deterministic Vector Operations"]
    end
    SKVI -.-> Validator
    SCLV -.-> Validator
    SSFV -.-> QxctlCmd
    SODV -.-> EngineCore
```
Sources: [`knowledge/skvi/INDEX.md:1-32`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/INDEX.md?plain=1#L1-L32), [`knowledge/sclv/CHANGELOG.md:1-57`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sclv/CHANGELOG.md?plain=1#L1-L57), [`tools/qxctl/FEATURES.md:1-47`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/FEATURES.md?plain=1#L1-L47)

---

## 2.1 SKVI: Source Knowledge Vector Index

The Source Knowledge Vector Index (`SKVI`) serves as the repository-maintained declarative knowledge routing table [knowledge/skvi/INDEX.md:1-10](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/INDEX.md?plain=1#L1-L10). It indexes source truth across the monorepo, mapping canonical knowledge surfaces, truth roles, ownership boundaries, and relationship edges without acting as a generated database or search engine [knowledge/skvi/INDEX.md:11-31](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/INDEX.md?plain=1#L11-L31).

For detailed information on routing table doctrine, v2 schemas, generated projections, and the `skvi-engine` module, see [SKVI: Source Knowledge Vector Index](https://github.com/QuanuX/Symphony/wiki/DeepWiki-SKVI-Source-Knowledge-Vector-Index).

Sources: [`knowledge/skvi/INDEX.md:1-126`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/INDEX.md?plain=1#L1-L126)

---

## 2.2 SCLV: Change Log Vector Ledger

The Change Log Vector Ledger (`SCLV`) records structured change truth under `knowledge/sclv/CHANGELOG.md` [knowledge/sclv/CHANGELOG.md:1-13](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sclv/CHANGELOG.md?plain=1#L1-L13). SCLV entries do not replace Git history or pull-request review records; instead, they provide a repository-maintained structured ledger that references SKVI-indexed surfaces, declares compatibility consequences, and informs SODV publication governance [knowledge/sclv/CHANGELOG.md:3-12](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sclv/CHANGELOG.md?plain=1#L3-L12).

For detailed information on record schema v3, status and change_type vocabulary fields, tool boundary doctrine, and `sclv-engine`, see [SCLV: Change Log Vector Ledger](https://github.com/QuanuX/Symphony/wiki/DeepWiki-SCLV-Change-Log-Vector-Ledger).

Sources: [`knowledge/sclv/CHANGELOG.md:1-116`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sclv/CHANGELOG.md?plain=1#L1-L116)

---

## 2.3 SSFV Feature Registry and Feature Administration Profile

The Semantic Feature Vector (`SSFV`) registry establishes semantic feature identifiers, module contracts (`FEATURES.md`), and administrative profiles [tools/qxctl/FEATURES.md:1-8](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/FEATURES.md?plain=1#L1-L8). Each feature record links monorepo implementations to explicit interface contracts, cross-vector references, and non-claims [tools/qxctl/FEATURES.md:10-90](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/FEATURES.md?plain=1#L10-L90).

For detailed information on semantic feature identifiers, `REGISTRY.md`, `FEATURE-ADMINISTRATION-PROFILE.json`, `ssfv-engine`, and module-level `FEATURES.md` files, see [SSFV Feature Registry and Feature Administration Profile](https://github.com/QuanuX/Symphony/wiki/DeepWiki-SSFV-Feature-Registry-and-Feature-Administration-Profile).

Sources: [`tools/qxctl/FEATURES.md:1-124`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/FEATURES.md?plain=1#L1-L124)

---

## 2.4 SODV Publication Truth and symphony-validator

Source-of-Documentation Vector (`SODV`) governs publication truth and release documentation evidence [knowledge/sclv/CHANGELOG.md:17-23](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sclv/CHANGELOG.md?plain=1#L17-L23). It establishes boundaries for generated public projections such as Mintlify configurations or public wiki pages. The read-only validator tool (`tools/symphony-validator`) inspects SKVI, SCLV, SACV, SODV, and SSFV surfaces to ensure strict structural compliance.

```mermaid
graph TD
    subgraph "GovernanceSurfaces"
      SKVIFile["knowledge/skvi/INDEX.md"]
      SCLVFile["knowledge/sclv/CHANGELOG.md"]
      SSFVFile["tools/qxctl/FEATURES.md"]
      SODVFile["knowledge/sodv/SPEC.md"]
    end
    subgraph "ValidationEngine"
      Validator["tools/symphony-validator"]
      EngineModule["sodv-engine & validator rules"]
    end
    SKVIFile -->|Indexed Routes| Validator
    SCLVFile -->|Change Records| Validator
    SSFVFile -->|Feature Identifiers| Validator
    SODVFile -->|Publication Rules| Validator
    Validator --> EngineModule
    EngineModule -->|Emits Evidence| ReadOnlyOutput["Deterministic Read-Only Findings"]
```
Sources: [`knowledge/skvi/INDEX.md:65-79`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/INDEX.md?plain=1#L65-L79), [`knowledge/sclv/CHANGELOG.md:42-57`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sclv/CHANGELOG.md?plain=1#L42-L57), [`tools/qxctl/FEATURES.md:1-60`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/FEATURES.md?plain=1#L1-L60)

For detailed information on release documentation evidence, `sodv-engine`, and the read-only validator tool checking governance surfaces, see [SODV Publication Truth and symphony-validator](https://github.com/QuanuX/Symphony/wiki/DeepWiki-SODV-Publication-Truth-and-symphony-validator).

Sources: [`knowledge/skvi/INDEX.md:65-79`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/INDEX.md?plain=1#L65-L79), [`knowledge/sclv/CHANGELOG.md:42-57`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sclv/CHANGELOG.md?plain=1#L42-L57), [`tools/qxctl/FEATURES.md:1-60`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/FEATURES.md?plain=1#L1-L60)
