<!-- Generated from QuanuX/Symphony DeepWiki. Edit the source documentation for lasting changes. -->

# SCLV: Change Log Vector Ledger

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [knowledge/sclv/CHANGELOG.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sclv/CHANGELOG.md)
- [modules/sbv-engine/tests/dataset_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/dataset_test.cpp)
- [modules/sbv-engine/tests/execution_partitioned_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/execution_partitioned_test.cpp)
- [modules/sbv-engine/tests/planning_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/planning_test.cpp)
- [modules/sbv-engine/tests/provider_integration_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/provider_integration_test.cpp)
- [modules/sbv-engine/tests/research_partitioned_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/research_partitioned_test.cpp)
- [modules/sbv-engine/tests/research_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/research_test.cpp)
- [modules/sbv-engine/tests/resource_admission_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/resource_admission_test.cpp)
- [modules/sbv-engine/tests/select_view_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/select_view_test.cpp)
- [modules/sbv-engine/tests/split_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/split_test.cpp)

</details>



## Overview and Purpose

The Change Log Vector Ledger (`SCLV`) is the repository-maintained, structured declarative change ledger for QuanuX Symphony `[knowledge/sclv/CHANGELOG.md:1-4](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sclv/CHANGELOG.md?plain=1#L1-L4)`. SCLV records change truth across the repository but does not create source truth, nor does it replace Git history or pull-request review processes `[knowledge/sclv/CHANGELOG.md:4-9]`. Instead, SCLV provides a canonical chronological log of architectural and structural shifts that map against SKVI-indexed surfaces and inform SODV publication governance `[knowledge/sclv/CHANGELOG.md:10-12]`.

SCLV records are checked by deterministic validator rules and may be queried through noncanonical `qxctl` or native engine projections without modifying the underlying ledger truth `[knowledge/sclv/CHANGELOG.md:10-13]`.

```mermaid
graph TD
    subgraph "Natural Language Space"
        A["SCLV Canonical Change Truth"]
        B["SKVI Source Truth Index"]
        C["SODV Publication Truth"]
    end

    subgraph "Code Entity Space"
        D["knowledge/sclv/CHANGELOG.md"]
        E["tools/symphony-validator"]
        F["internal/knowledgeengine"]
    end

    A -->|"Governed by"| D
    B -->|"References"| D
    C -->|"Informed by"| D
    D -->|"Checked by"| E
    D -->|"Queried via"| F
```
*Sources: [knowledge/sclv/CHANGELOG.md:1-16](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sclv/CHANGELOG.md?plain=1#L1-L16)*

---

## Source-Truth and Projection Doctrines

Symphony maintains strict boundaries between source truth, change truth, publication truth, and derived projections `[knowledge/sclv/CHANGELOG.md:17-28]`:

- **Canonical Markdown** is source truth; **SCLV Markdown records** are canonical change truth `[knowledge/sclv/CHANGELOG.md:19-20]`.
- **SKVI** indexes source truth, whereas **SCLV** records changes against those surfaces `[knowledge/sclv/CHANGELOG.md:21-22]`.
- **SODV** governs publication truth, and **MANIFEST.md** declares contract truth `[knowledge/sclv/CHANGELOG.md:23-24]`.
- **Code** represents implementation truth, while generated JSON files are derived, disposable, and rebuildable projections `[knowledge/sclv/CHANGELOG.md:25-26, 37-38]`.
- **Local drafts** and `.git/symphony/sclv/pending/` session journals are transition evidence only and are never considered canonical until explicitly ratified `[knowledge/sclv/CHANGELOG.md:29-30]`.

```mermaid
graph TD
    subgraph "Natural Language Space"
        G["Source Truth"] --> H["Change Truth SCLV"]
        H --> I["Publication Truth SODV"]
    end

    subgraph "Code Entity Space"
        J["knowledge/sclv/CHANGELOG.md"] --> K["tools/symphony-validator"]
        K --> L["Derived Projections DuckDB"]
    end

    H -.->|"maps to"| J
    J -->|"validated by"| K
    K -->|"builds"| L
```
*Sources: [knowledge/sclv/CHANGELOG.md:17-41](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sclv/CHANGELOG.md?plain=1#L17-L41)*

---

## Record Schema v3 Specification

GitHub pull-request numbers are sparse identifiers rather than SCLV sequence numbers, and physical record order determines immutable recording order `[knowledge/sclv/CHANGELOG.md:90]`. Records lacking `record_version` are treated as legacy version 1, and existing version-2 records remain immutable `[knowledge/sclv/CHANGELOG.md:90]`. New records utilize the provider-neutral version-3 template `[knowledge/sclv/CHANGELOG.md:90]`.

### Field Schema

| Field Name | Type | Requirement | Purpose & Shape Description |
| :--- | :--- | :--- | :--- |
| `record_id` | String | Required | Unique identifier (e.g., `SCLV-PR-010`) for deterministic identification `[knowledge/sclv/CHANGELOG.md:92]` |
| `record_version` | Integer | Required for new | Contract version (`3` for provider-neutral records) `[knowledge/sclv/CHANGELOG.md:93]` |
| `title` | String | Required | Short human-readable summary `[knowledge/sclv/CHANGELOG.md:94]` |
| `status` | String | Required | Current state tracking of the change `[knowledge/sclv/CHANGELOG.md:95]` |
| `date` | ISO 8601 String | Required | Date of canonical record addition for chronological sorting `[knowledge/sclv/CHANGELOG.md:96]` |
| `change_started_at` | Timestamp | Required (v2+) | Strict UTC timestamp marking source operation start `[knowledge/sclv/CHANGELOG.md:97]` |
| `change_completed_at` | Timestamp | Required (v2+) | Strict UTC timestamp marking source operation completion `[knowledge/sclv/CHANGELOG.md:98]` |
| `recorded_at` | Timestamp | Required (v2+) | Closure or recovery authoring time; non-decreasing in file order `[knowledge/sclv/CHANGELOG.md:99]` |
| `recording_disposition` | Enum String | Required (v2+) | Disposition type: `post_merge` or `late_recovery` `[knowledge/sclv/CHANGELOG.md:100]` |
| `recovery_reason` | String | Conditional | Factual interruption explanation (required only for `late_recovery`) `[knowledge/sclv/CHANGELOG.md:101]` |
| `change_type` | Vocabulary String | Required | Categorization of the action `[knowledge/sclv/CHANGELOG.md:102]` |
| `related_pr` | URL String | Optional | URL to supporting PR review evidence `[knowledge/sclv/CHANGELOG.md:103]` |
| `merge_commit` | SHA String | Optional | Git merge commit SHA code state traceability `[knowledge/sclv/CHANGELOG.md:104]` |
| `affected_surfaces` | List of Strings | Required | List of mutated canonical paths `[knowledge/sclv/CHANGELOG.md:105]` |
| `skvi_references` | List of Strings | Required | Canonical paths mapped to SKVI surface list `[knowledge/sclv/CHANGELOG.md:106]` |
| `change_summary` | Multi-line String | Required | Detailed human-readable explanation of delta `[knowledge/sclv/CHANGELOG.md:107]` |
| `relationship_changes` | Multi-line String | Optional | Notes on new or modified relationships `[knowledge/sclv/CHANGELOG.md:108]` |
| `doctrine_changes` | Multi-line String | Optional | Architectural shift tracking `[knowledge/sclv/CHANGELOG.md:109]` |
| `compatibility_consequences`| Multi-line String | Optional | Declared compatibility bounds seeding SSCG interpretation `[knowledge/sclv/CHANGELOG.md:110]` |
| `publication_consequences` | Multi-line String | Optional | Notes for SODV publication governance `[knowledge/sclv/CHANGELOG.md:111]` |
| `projection_consequences` | Multi-line String | Optional | Deferred projection eligibility notes for downstream projectors `[knowledge/sclv/CHANGELOG.md:112]` |
| `evidence` | List of Strings/URLs | Optional | General traceability links `[knowledge/sclv/CHANGELOG.md:113]` |
| `non_authorizations` | List of Strings | Optional | Explicit exclusions for doctrine preservation `[knowledge/sclv/CHANGELOG.md:114]` |
| `notes` | Multi-line String | Optional | Miscellaneous context and human notes `[knowledge/sclv/CHANGELOG.md:115]` |

*Sources: [knowledge/sclv/CHANGELOG.md:88-115](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sclv/CHANGELOG.md?plain=1#L88-L115)*

---

## Tool Boundary Doctrine

The SCLV subsystem adheres to a strict division of responsibilities between natural language documentation and native engine implementations `[knowledge/sclv/CHANGELOG.md:42-57]`:

- **Markdown declares** architectural constraints and change records `[knowledge/sclv/CHANGELOG.md:44]`
- **C++ detects and checks** structural continuity, schema compliance, and temporal ordering `[knowledge/sclv/CHANGELOG.md:45-46]`
- **C++ projects** derived analytical views without establishing canonical authority `[knowledge/sclv/CHANGELOG.md:47, 51-54]`
- **Permission holders ratify** changes, while authority-free tools and callers assist `[knowledge/sclv/CHANGELOG.md:48-49]`

C++ tooling and the `symphony-validator` tool verify SCLV v1, v2, and v3 structures, temporal continuity, provider-neutral fields, and SKVI cross-references `[knowledge/sclv/CHANGELOG.md:51, 56]`. The `qxctl` CLI may invoke the exact installed SCLV engine for bounded checks, recovery reconciliation, and derived projections `[knowledge/sclv/CHANGELOG.md:55]`.

*Sources: [knowledge/sclv/CHANGELOG.md:42-57](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sclv/CHANGELOG.md?plain=1#L42-L57)*

---

## Inter-Vector Relationships

SCLV interacts with surrounding knowledge governance and version control vectors:

1. **SKVI (Source Knowledge Vector Index):** SCLV records changes against SKVI-indexed surfaces. Records must use canonical paths aligned with SKVI entries and cannot introduce unindexed surfaces without marking them as absent or deferred `[knowledge/sclv/CHANGELOG.md:58-64]`.
2. **SODV (Publication Truth):** SCLV records inform future public documentation updates, but do not authorize publication. Mintlify and other publication surfaces are treated purely as derived outputs `[knowledge/sclv/CHANGELOG.md:66-73]`.
3. **SSCG (Compatibility Interpretation):** SCLV records compatibility consequences, but the SSCG state remains the primary compatibility interpretation authority `[knowledge/sclv/CHANGELOG.md:74-80]`.
4. **Git and PR History:** Version-control logs, merge commits, and pull-request metadata serve as supporting review evidence but do not replace the canonical SCLV change ledger `[knowledge/sclv/CHANGELOG.md:81-87]`.

*Sources: [knowledge/sclv/CHANGELOG.md:58-87](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sclv/CHANGELOG.md?plain=1#L58-L87)*
