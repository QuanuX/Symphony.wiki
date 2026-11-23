<!-- Generated from QuanuX/Symphony DeepWiki. Edit the source documentation for lasting changes. -->

# SSFV Feature Registry and Feature Administration Profile

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [knowledge/FEATURE-ADMINISTRATION-PROFILE.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/FEATURE-ADMINISTRATION-PROFILE.json)
- [knowledge/ssfv/REGISTRY.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/ssfv/REGISTRY.md)
- [modules/sbv-engine/CMakeLists.txt](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/CMakeLists.txt)
- [modules/sbv-engine/FEATURES.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/FEATURES.md)
- [modules/sbv-engine/SPEC.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/SPEC.md)
- [modules/sbv-engine/schemas/v1/admin.schema.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/schemas/v1/admin.schema.json)
- [modules/sbv-engine/schemas/v1/admin.templates.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/schemas/v1/admin.templates.json)
- [modules/sbv-engine/src/experiment.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/src/experiment.cpp)
- [modules/sbv-engine/src/result.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/src/result.cpp)
- [modules/scabv-ibkr-tws-cpp/FEATURES.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/scabv-ibkr-tws-cpp/FEATURES.md)
- [modules/secure-identity-access-governance/FEATURES.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/FEATURES.md)
- [modules/sqav-databento-reference-cpp/FEATURES.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-databento-reference-cpp/FEATURES.md)
- [modules/sqav-fred-cpp/FEATURES.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-fred-cpp/FEATURES.md)
- [tools/qxctl/internal/knowledgeengine/sbv.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv.go)
- [tools/qxctl/internal/knowledgeengine/sbv_interface_generated.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv_interface_generated.go)

</details>



## Purpose and Scope

This page covers the Symphony Semantic Feature Vector (SSFV) architecture, which provides decentralized feature tracking, semantic identification, and administrative profiling across the monorepo. It details the canonical feature registry (`knowledge/ssfv/REGISTRY.md`), module-level feature manifests (`FEATURES.md`), and the global feature administration profile (`knowledge/FEATURE-ADMINISTRATION-PROFILE.json`). These components bind natural-language system requirements to concrete code entities, test files, and administrative commands (`qxctl`).

Sources: `[knowledge/ssfv/REGISTRY.md:1-29](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/ssfv/REGISTRY.md?plain=1#L1-L29), [knowledge/FEATURE-ADMINISTRATION-PROFILE.json:1-61](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/FEATURE-ADMINISTRATION-PROFILE.json#L1-L61)`

---

## Semantic Feature Identifiers and the SSFV Registry

The SSFV system assigns globally unique semantic identifiers (e.g., `ssfv:symphony:sbv-engine`) to functional capabilities within the platform. Each entry maps an identifier to a canonical distributed owner record without duplicating feature semantics [knowledge/ssfv/REGISTRY.md:7-10].

### Entry Model and Markdown Grammar

The canonical registry located at `knowledge/ssfv/REGISTRY.md` maintains a strict Markdown grammar where each entry is a contiguous ordered block of list items [knowledge/ssfv/REGISTRY.md:24-26]. The fields required for every entry are:

- `feature_id`: Globally unique stable SSFV identity [knowledge/ssfv/REGISTRY.md:15].
- `feature_file`: Repository-relative canonical `FEATURES.md` path [knowledge/ssfv/REGISTRY.md:16].
- `owner_contract`: Repository-relative owning Contract Quad file (e.g., `SPEC.md`) [knowledge/ssfv/REGISTRY.md:17].
- `source_scope`: Explicit repository-relative source scope (or `.` for root) [knowledge/ssfv/REGISTRY.md:18].
- `status`: Lifecycle state (`experimental`, `implemented`, `deprecated`, or `retired`) [knowledge/ssfv/REGISTRY.md:19].
- `parent_feature_id`: Parent SSFV identity or `none` [knowledge/ssfv/REGISTRY.md:20].
- `record_digest`: Lowercase `sha256:` hash of the normalized feature record [knowledge/ssfv/REGISTRY.md:21].
- `notes`: Safe routing context and structural constraints [knowledge/ssfv/REGISTRY.md:22].

```mermaid
graph TD
  Registry["knowledge/ssfv/REGISTRY.md"] -->|"Routes Entry"| FeatureID["ssfv:symphony:sbv-engine"]
  FeatureID -->|"References File"| FeatureFile["modules/sbv-engine/FEATURES.md"]
  FeatureFile -->|"Governed By Contract"| Spec["modules/sbv-engine/SPEC.md"]
  FeatureFile -->|"Backed By Implementation"| Impl["modules/sbv-engine/src/run.cpp"]
  FeatureFile -->|"Validated By Tests"| Tests["modules/sbv-engine/tests/sbv_test.cpp"]

  subgraph "Code Entity Space"
    Impl
    Tests
  end

  subgraph "Natural Language & Contract Space"
    Registry
    FeatureID
    FeatureFile
    Spec
  end
```
*(Diagram 1: Natural Language Space to Code Entity Space mapping for `ssfv:symphony:sbv-engine`)*

Sources: `[knowledge/ssfv/REGISTRY.md:1-42](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/ssfv/REGISTRY.md?plain=1#L1-L42), [modules/sbv-engine/FEATURES.md:1-80](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/FEATURES.md?plain=1#L1-L80)`

---

## Module FEATURES.md Files and the Contract Quad

Every functional module in Symphony contains a local `FEATURES.md` file structured under the `symphony.ssfv.feature-file.v1` protocol [modules/sbv-engine/FEATURES.md:1-8]. These files declare the granular features implemented within that module's source tree.

### Structure of Module Feature Manifests

A module's `FEATURES.md` file embeds a JSON block containing:
- `owner_contract`: Path to the module's specification (part of the Contract Quad: `INTENT.md`, `MANIFEST.md`, `SKILL.md`, `SPEC.md`) [modules/sbv-engine/FEATURES.md:6].
- `protocol`: Versioned protocol string (`symphony.ssfv.feature-file.v1`) [modules/sbv-engine/FEATURES.md:7].
- `records`: An array of feature definitions detailing:
  - `feature_id`: The unique SSFV string [modules/sbv-engine/FEATURES.md:79].
  - `what`, `how`, `when`: Natural-language functional descriptions [modules/scabv-ibkr-tws-cpp/FEATURES.md:70-73].
  - `implementation_paths`: List of source files implementing the feature [modules/sbv-engine/FEATURES.md:91-133].
  - `implementation_languages`: Languages and roles (e.g., C++26, CMake) [modules/sbv-engine/FEATURES.md:81-90].
  - `evidence`: Unit tests and verification binaries proving correctness [modules/sbv-engine/FEATURES.md:25-78].
  - `cross_vector_references`: Links to other governance vectors such as `skvi` and `sclv` [modules/sbv-engine/FEATURES.md:10-23].

Sources: `[modules/sbv-engine/FEATURES.md:1-80](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/FEATURES.md?plain=1#L1-L80), [modules/scabv-ibkr-tws-cpp/FEATURES.md:1-73](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/scabv-ibkr-tws-cpp/FEATURES.md?plain=1#L1-L73)`

---

## Feature Administration Profile (`FEATURE-ADMINISTRATION-PROFILE.json`)

The global administration profile located at `knowledge/FEATURE-ADMINISTRATION-PROFILE.json` aggregates feature expectations, administrative command bindings, and operational constraints across the platform [knowledge/FEATURE-ADMINISTRATION-PROFILE.json:1-15].

### Expectation Mapping Model

Each feature entry in `FEATURE-ADMINISTRATION-PROFILE.json` lists a set of expectations that define how the feature is interacted with via administrative tooling like `qxctl` [knowledge/FEATURE-ADMINISTRATION-PROFILE.json:4-13]:

- `feature_id`: Target SSFV identifier [knowledge/FEATURE-ADMINISTRATION-PROFILE.json:60].
- `expectations`: Array of operational rules containing:
  - `command_ids`: Array of associated CLI command identifiers (e.g., `qxcmd:symphony:sav.named-version.propose`) [knowledge/FEATURE-ADMINISTRATION-PROFILE.json:8-13].
  - `delivery`: Delivery mechanism (`direct` or `composed`) [knowledge/FEATURE-ADMINISTRATION-PROFILE.json:14].
  - `interaction`: Interaction type (`invoke`, `query`, `recover`, `apply`, `inspect`) [knowledge/FEATURE-ADMINISTRATION-PROFILE.json:23-39].
  - `requirement`: Compliance level (`required`) [knowledge/FEATURE-ADMINISTRATION-PROFILE.json:25].
  - `rationale`: Architectural justification for the command-to-feature mapping [knowledge/FEATURE-ADMINISTRATION-PROFILE.json:24].
  - `evidence`: File paths proving implementation coverage (such as `tools/qxctl/COMMANDS.json` and module `FEATURES.md`) [knowledge/FEATURE-ADMINISTRATION-PROFILE.json:16-21].

Sources: `[knowledge/FEATURE-ADMINISTRATION-PROFILE.json:1-84](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/FEATURE-ADMINISTRATION-PROFILE.json#L1-L84)`

---

## SSFV Engine and Validation Workflow

The SSFV subsystem integrates with the broader knowledge governance vectors (`skvi`, `sclv`, `sav`) to ensure that every declared feature has a traceable implementation, test suite, and administrative interface.

```mermaid
graph TD
  AdminProfile["knowledge/FEATURE-ADMINISTRATION-PROFILE.json"] -->|"Binds Commands"| QxctlCmd["tools/qxctl/COMMANDS.json"]
  Registry["knowledge/ssfv/REGISTRY.md"] -->|"Indexes Records"| ModFeatures["modules/sbv-engine/FEATURES.md"]
  ModFeatures -->|"Validates Via"| Validator["tools/symphony-validator"]
  QxctlCmd -->|"Invokes Engine"| EngineBinary["libexec/symphony/sbv-engine/symphony-sbv"]
  ModFeatures -->|"Points To Spec"| Spec["modules/sbv-engine/SPEC.md"]

  subgraph "Code Entity Space"
    EngineBinary
    Validator
  end

  subgraph "Governance Space"
    AdminProfile
    Registry
    ModFeatures
    QxctlCmd
  end
```
*(Diagram 2: SSFV Administration and Verification Pipeline connecting configuration profiles to executable binaries)*

### Validation Rules

During build and release verification (managed by `tools/symphony-validator` and CMake integration scripts), the following invariants are enforced:
1. Every `feature_id` declared in `knowledge/ssfv/REGISTRY.md` must resolve to an existing `FEATURES.md` file within the specified `source_scope` [knowledge/ssfv/REGISTRY.md:28].
2. Record digests (`record_digest`) must match the SHA-256 hash of the normalized feature record [knowledge/ssfv/REGISTRY.md:21].
3. Command IDs referenced in `FEATURE-ADMINISTRATION-PROFILE.json` must exist in `tools/qxctl/COMMANDS.json` [knowledge/FEATURE-ADMINISTRATION-PROFILE.json:8-20].
4. Implementation paths listed in feature records must point to valid files within the monorepo [modules/sbv-engine/FEATURES.md:91-133].

Sources: `[knowledge/ssfv/REGISTRY.md:24-29](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/ssfv/REGISTRY.md?plain=1#L24-L29), [knowledge/FEATURE-ADMINISTRATION-PROFILE.json:8-21](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/FEATURE-ADMINISTRATION-PROFILE.json#L8-L21), [modules/sbv-engine/FEATURES.md:79-133](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/FEATURES.md?plain=1#L79-L133)`
