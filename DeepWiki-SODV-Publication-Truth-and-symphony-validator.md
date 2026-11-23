<!-- Generated from QuanuX/Symphony DeepWiki. Edit the source documentation for lasting changes. -->

# SODV Publication Truth and symphony-validator

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [knowledge/SPEC.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/SPEC.md)
- [knowledge/schemas/v1/MANIFEST.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/schemas/v1/MANIFEST.md)
- [knowledge/schemas/v2/MANIFEST.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/schemas/v2/MANIFEST.md)
- [knowledge/sodv/RELEASES.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sodv/RELEASES.md)
- [modules/accordare-stav-producer/go.mod](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/accordare-stav-producer/go.mod)
- [modules/accordare-stav-producer/go.sum](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/accordare-stav-producer/go.sum)
- [modules/secure-identity-access-governance/internal/lifecycle/lifecycle.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/lifecycle/lifecycle.go)
- [modules/secure-identity-access-governance/internal/lifecycle/ownership_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/lifecycle/ownership_test.go)
- [modules/sodv-engine/tests/process_smoke.sh](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sodv-engine/tests/process_smoke.sh)
- [modules/sodv-engine/tests/sodv_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sodv-engine/tests/sodv_test.cpp)
- [modules/stav-append-authority/internal/lifecycle/enrollment.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/stav-append-authority/internal/lifecycle/enrollment.go)
- [modules/stav-append-authority/internal/lifecycle/ownership_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/stav-append-authority/internal/lifecycle/ownership_test.go)
- [tools/qxctl/cmd/qxctl/lifecycle_execution_scope_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/lifecycle_execution_scope_test.go)
- [tools/symphony-validator/src/artifacts.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/symphony-validator/src/artifacts.cpp)
- [tools/symphony-validator/src/sodv_releases.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/symphony-validator/src/sodv_releases.cpp)
- [tools/symphony-validator/tests/smoke.sh](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/symphony-validator/tests/smoke.sh)
- [tools/symphony-validator/tests/sodv_release_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/symphony-validator/tests/sodv_release_test.cpp)

</details>



## Purpose and Scope

This document specifies the architecture, transaction model, and validation mechanics for **SODV (Symphony Release Publication Truth)** and its associated native execution engine (`sodv-engine`) along with the read-only auditing tool (`tools/symphony-validator`). SODV provides an immutable append-only ledger binding module versions to specific Git commits and public repository artifacts. The `symphony-validator` tool enforces strict schema validation and allowlisted artifact checks across SKVI, SCLV, SACV, SODV, and SSFV surfaces.

---

## 1. SODV Release Publication Ledger Model

The release publication truth for Symphony resides in the append-only ledger defined at `knowledge/sodv/RELEASES.md`. This ledger binds module versions to immutable Git commits prior to publication and records transaction completion only after public artifacts become independently resolvable through public Go proxies and checksum databases.

A release transaction consists of two primary record types:
1. **Authorization**: Names the exact module path, semantic version, source commit, source PR, expected evidence, and completion gates. No tag may be pushed before this record is ratified and merged [knowledge/sodv/RELEASES.md:1-11].
2. **Completion**: Records the actual tag object, public module checksum, clean-cache verification, and consumer consequence [knowledge/sodv/RELEASES.md:12-13].

Correction records (such as `SODV-REL-002`) handle forward recovery when non-canonical metadata (such as repository-root `LICENSE` inclusion in proxy archives) requires checksum corrections without altering the underlying immutable source commits or tags [knowledge/sodv/RELEASES.md:72-117].

```mermaid
graph TD
    subgraph NaturalLanguageSpace["Natural Language Space"]
      A["Authorization Record"] --> B["Correction Record"]
      B --> C["Completion Record"]
    end

    subgraph CodeEntitySpace["Code Entity Space"]
      D["knowledge/sodv/RELEASES.md"] --> E["modules/sodv-engine/tests/sodv_test.cpp"]
      E --> F["check_sodv_releases() in sodv_releases.cpp"]
    end

    A -.-> D
    C -.-> F

    style NaturalLanguageSpace fill:none,stroke:#000,stroke-width:1px
    style CodeEntitySpace fill:none,stroke:#000,stroke-width:1px
```
*Sources: [`knowledge/sodv/RELEASES.md:1-119`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sodv/RELEASES.md?plain=1#L1-L119), [`tools/symphony-validator/tests/sodv_release_test.cpp:1-67`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/symphony-validator/tests/sodv_release_test.cpp#L1-L67)*

---

## 2. sodv-engine Implementation and Process Model

The `sodv-engine` module (`modules/sodv-engine/`) provides a native C++26 engine that evaluates release ledgers, verifies schema compliance, and manages projection queries. 

As demonstrated in the process smoke scripts and unit tests, the engine exposes specific administrative operations over a standard JSON-RPC-like envelope (`symphony.knowledge.engine-process.v1`):
- `check`: Evaluates the release ledger against expectations and validates digest integrity.
- `project`: Generates structured projections of recorded transactions, states, and release units ([`modules/sodv-engine/tests/process_smoke.sh:35-53`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sodv-engine/tests/process_smoke.sh#L35-L53)).
- `publish`: Explicitly unsupported in the native engine ([`modules/sodv-engine/tests/process_smoke.sh:54-70`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sodv-engine/tests/process_smoke.sh#L54-L70)), returning an `operation.unsupported` error (`[4]`).

```mermaid
graph TD
    subgraph NaturalLanguageSpace["Natural Language Space"]
      G["Process Smoke Verification"] --> H["Ledger Check Operation"]
      H --> I["Unsupported Publish Rejection"]
    end

    subgraph CodeEntitySpace["Code Entity Space"]
      J["modules/sodv-engine/tests/process_smoke.sh"] --> K["symphony-sodv executable"]
      K --> L["sodv::engine_id"]
    end

    G -.-> J
    I -.-> K

    style NaturalLanguageSpace fill:none,stroke:#000,stroke-width:1px
    style CodeEntitySpace fill:none,stroke:#000,stroke-width:1px
```
*Sources: [`modules/sodv-engine/tests/process_smoke.sh:1-72`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sodv-engine/tests/process_smoke.sh#L1-L71), [`modules/sodv-engine/tests/sodv_test.cpp:1-165`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sodv-engine/tests/sodv_test.cpp#L1-L165)*

---

## 3. symphony-validator and Surface Auditing

The read-only validator tool (`tools/symphony-validator`) enforces strict governance over the monorepo by checking SKVI, SCLV, SACV, SODV, and SSFV surfaces. To prevent silent security drift, directory-prefix allowlisting is strictly prohibited; instead, explicit individual files are allowlisted in `tools/symphony-validator/src/artifacts.cpp` [tools/symphony-validator/src/artifacts.cpp:11-13].

The validator inspects protocol artifacts, STAV v1 schemas, fixtures, common schemas, and release ledgers:

| Artifact Category | Representative Paths | Purpose |
|---|---|---|
| **STAV Protocol & Schemas** | `knowledge/stav/schemas/v1/*.json` | Immutable append authority schemas and fixtures [tools/symphony-validator/src/artifacts.cpp:15-41] |
| **Common Schemas** | `knowledge/schemas/v1/*.json`<br>`knowledge/schemas/v2/*.json` | Engine descriptors, qxctl registries, lifecycle apply/boot commands [tools/symphony-validator/src/artifacts.cpp:49-113] |
| **Release Records** | `knowledge/sodv/RELEASES.md` | Immutable release authorization and completion ledgers [knowledge/sodv/RELEASES.md:1-119] |

*Sources: [`tools/symphony-validator/src/artifacts.cpp:11-113`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/symphony-validator/src/artifacts.cpp#L11-L113), [`knowledge/sodv/RELEASES.md:1-119`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sodv/RELEASES.md?plain=1#L1-L119)*

---

## 4. Verification and Test Suite Integration

The validator executes automated test suites (`tools/symphony-validator/tests/sodv_release_test.cpp`) to verify release ledger consistency, v2 completion evidence, and checksum correctness.

```mermaid
graph TD
    subgraph ValidationPipeline["Validation Execution"]
      M[Input Repository] --> N["check_sodv_releases()"]
      N --> O["Parse Authorization Records"]
      O --> P["Verify Correction Matching"]
      P --> Q["Validate Completion Checksums"]
      Q --> R["Emit sodv.releases.scan_complete"]
    end

    style ValidationPipeline fill:none,stroke:#000,stroke-width:1px
```
*Sources: [`tools/symphony-validator/tests/sodv_release_test.cpp:1-146`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/symphony-validator/tests/sodv_release_test.cpp#L1-L146), [`tools/symphony-validator/src/sodv_releases.cpp`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/symphony-validator/src/sodv_releases.cpp)*
