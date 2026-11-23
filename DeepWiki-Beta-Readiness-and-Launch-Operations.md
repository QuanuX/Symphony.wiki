<!-- Generated from QuanuX/Symphony DeepWiki. Edit the source documentation for lasting changes. -->

# Beta Readiness and Launch Operations

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/launch-tasks.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/launch-tasks.json)
- [tests/beta-readiness/README.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/beta-readiness/README.md)
- [tests/launch-operations/README.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-operations/README.md)
- [tests/public-beta/README.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/public-beta/README.md)
- [tests/public-beta/execution/CI-REPAIR-197.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/public-beta/execution/CI-REPAIR-197.md)
- [tests/public-beta/execution/README.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/public-beta/execution/README.md)
- [tests/public-beta/execution/ci-repair-197-integration.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/public-beta/execution/ci-repair-197-integration.json)
- [tests/public-beta/execution/ci-repair-197.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/public-beta/execution/ci-repair-197.json)
- [tests/shv-release-qualification/examples/mvp-hardware/README.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/shv-release-qualification/examples/mvp-hardware/README.md)
- [tests/shv-release-qualification/examples/mvp-hardware/run.sh](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/shv-release-qualification/examples/mvp-hardware/run.sh)

</details>



This page details the implementation, data flows, validation workflows, and operational protocols governing beta readiness and launch operations for QuanuX Symphony. It covers the release preparation harness (`tests/beta-readiness/prepare.go`), task registries (`.github/launch-tasks.json`), public beta execution records (`tests/public-beta/execution/`), and launch-operations authority/retention boundaries (`tests/launch-operations/`).

---

## 1. Beta-Readiness Architecture and Preparation Helper

The beta-readiness system is anchored by the release-only preparation helper located at `tests/beta-readiness/prepare.go` [tests/beta-readiness/README.md:1-18](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/beta-readiness/README.md?plain=1#L1-L18). Its purpose is to compile reviewable construction and campaign worklists, reconcile native/Go engineering selections, verify dependency order, and retain separate complete receipt recipes without granting publication authority or modifying source code.

The tool executes under strict isolation rules using Go 1.26.5 (`GOWORK=off GOENV=off GOTOOLCHAIN=local`) and writes output into an absolute private directory outside the checkout [tests/beta-readiness/README.md:10-24](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/beta-readiness/README.md?plain=1#L10-L24). It verifies dependency maps, reconciles 51 native units and six Go commands across four core profiles, and enforces strict exit semantics: Exit `2` indicates successful preparation of an *incomplete* review (due to absent final artifacts/evidence), while Exit `1` indicates a failure or refusal [tests/beta-readiness/README.md:25-41](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/beta-readiness/README.md?plain=1#L25-L41).

```mermaid
graph TD
    A["CleanCheckout"] --> B["prepare.go"]
    B --> C["construction.json"]
    B --> D["workorders.json"]
    B --> E["core-packet.json"]
    B --> F["requirements.json"]
    B --> G["review.json"]
    
    subgraph "Go Execution Engine"
    B
    end
    
    subgraph "Retained Private Work Directory"
    C
    D
    E
    F
    G
    end

    classDef default stroke:#000,fill:#fff;
```
*Figure 1: Beta Readiness Preparation Flow from `prepare.go` to Retained Dossier Artifacts.*

Sources: [`tests/beta-readiness/README.md:1-84`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/beta-readiness/README.md?plain=1#L1-L83) [tests/beta-readiness/README.md:1-83](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/beta-readiness/README.md?plain=1#L1-L83)

---

## 2. Launch Tasks and Release Governance (`launch-tasks.json`)

Release governance is governed by `.github/launch-tasks.json`, an enumerated machine-readable manifest tracking launch tasks (L01 through L09 and beyond) [.github/launch-tasks.json:1-86](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/launch-tasks.json#L1-L86). Each task defines an explicit scope, role, maintainer, dependencies, and rigid completion criteria.

```mermaid
graph TD
    L01["L01: First-Release Capability Manifest"] --> L03["L03: Go Dependency & Checksums"]
    L01 --> L04["L04: Linux Store & Checkpoint Inspection"]
    L01 --> L05["L05: Matrix Freeze & Component Roots"]
    L05 --> L06["L06: Binary Identity & Prerelease Versions"]
    L01 --> L07["L07: Reproducible Build & Test Gates"]
    L07 --> L08["L08: Native OS/Arch Qualification"]
    L08 --> L09["L09: DuckDB Connector Recipes"]
    L02["L02: Ownership ID Verification"] --> L03

    classDef default stroke:#000,fill:#fff;
```
*Figure 2: Launch Tasks Dependency Topology (`.github/launch-tasks.json`).*

The following table summarizes key launch tasks defined in `.github/launch-tasks.json`:

| Task ID | Scope | Role | Completion Summary |
| :--- | :--- | :--- | :--- |
| **L01** | All launch packages [.github/launch-tasks.json:11](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/launch-tasks.json#L11) | Release lead [.github/launch-tasks.json:12](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/launch-tasks.json#L12) | Approve shipped modules, independent versions, and supported platforms (macOS ARM64, Ubuntu x86_64/ARM64) [.github/launch-tasks.json:15](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/launch-tasks.json#L15) |
| **L02** | STAV, SSIAG, qxctl [.github/launch-tasks.json:20](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/launch-tasks.json#L20) | Identity & Audit Owners [.github/launch-tasks.json:21](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/launch-tasks.json#L21) | Reject reserved UID/GID (`4294967295`), enforce directory ownership helpers, resolve alerts #1/#2 [.github/launch-tasks.json:24](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/launch-tasks.json#L24) |
| **L03** | Standalone `qxctl` [.github/launch-tasks.json:29](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/launch-tasks.json#L29) | Go Module & Release Owners [.github/launch-tasks.json:30](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/launch-tasks.json#L30) | Replace missing Accordare/SSH coordinates, verify proxy checksums with `GOWORK=off` [.github/launch-tasks.json:33](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/launch-tasks.json#L33) |
| **L04** | Linux retained state [.github/launch-tasks.json:38](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/launch-tasks.json#L38) | SQPV/SQAV/SQDV Owners [.github/launch-tasks.json:39](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/launch-tasks.json#L39) | Enable read-only Linux reader, preserve no-follow paths, shared locking, and identity fences [.github/launch-tasks.json:42](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/launch-tasks.json#L42) |
| **L05** | Packaged modules & qxctl [.github/launch-tasks.json:47](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/launch-tasks.json#L47) | Build & Module Owners [.github/launch-tasks.json:48](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/launch-tasks.json#L48) | Record 69 component roots, reconcile foundation 0.1/0.2 consumers, qualify 54 native packages [.github/launch-tasks.json:51](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/launch-tasks.json#L51) |

Sources: [`.github/launch-tasks.json:1-86`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/launch-tasks.json#L1-L86) [.github/launch-tasks.json:1-86](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/launch-tasks.json#L1-L86)

---

## 3. Public Beta Execution Records and Increments

The execution history of the public beta is structured into successive verified increments W01–W12, documented under [`tests/public-beta/execution/README.md:1-111`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/public-beta/execution/README.md?plain=1#L1-L111). 

### Incremental Campaign Structure
* **Increment 1**: Delivery index and signature boundary (`delivery-set -mode`) enforcing strict inventory, size, hash, mode accounting, and SSHSIG verification [tests/public-beta/execution/README.md:24-34](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/public-beta/execution/README.md?plain=1#L24-L34).
* **Increment 2**: Actual Go owner readers reusing SSIAG, STAV, and Accordare receipt readers (`inspect-owner`) [tests/public-beta/execution/README.md:36-53](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/public-beta/execution/README.md?plain=1#L36-L53).
* **Increment 3**: Native candidate owner verification (`inspect-native`) binding CMake receipt verifiers and manifest sources [tests/public-beta/execution/README.md:54-68](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/public-beta/execution/README.md?plain=1#L54-L68).
* **Increment 4**: Core executable identities verifying `qxctl` and plain SOV binaries, Go build info, and version queries [tests/public-beta/execution/README.md:69-82](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/public-beta/execution/README.md?plain=1#L69-L82).
* **Increment 5**: Multi-artifact acceptance companion calling v1 checks across all 36 core profile/scenario cells and 58 paper criteria [tests/public-beta/execution/README.md:83-97](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/public-beta/execution/README.md?plain=1#L83-L97).
* **Increment 6**: Existing authority, provider, and recovery boundaries recording 209 credential/authority cases and Swift protocol tests [tests/public-beta/execution/README.md:98-111](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/public-beta/execution/README.md?plain=1#L98-L111).

```mermaid
sequenceDiagram
    participant CLI as "qxctl / delivery-set"
    participant INC as "Increment Harness"
    participant SSIAG as "ssiagclient"
    participant STAV as "stav-protocol-go"
    
    CLI->>INC: "Run inspect-owner"
    INC->>SSIAG: "Verify signed receipt & peer auth"
    SSIAG-->>INC: "Receipt valid"
    INC->>STAV: "Check append authority ledger"
    STAV-->>INC: "Ledger integrity verified"
    INC-->>CLI: "157 focused cases passed (Exit 0/2)"

    %% classDef default stroke:#000,fill:#fff;
```
*Figure 3: Owner Inspection Data Flow across Increments 2 and 6.*

Sources: [`tests/public-beta/execution/README.md:1-111`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/public-beta/execution/README.md?plain=1#L1-L111) [tests/public-beta/execution/README.md:1-111](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/public-beta/execution/README.md?plain=1#L1-L111), [`tests/public-beta/README.md:1-60`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/public-beta/README.md?plain=1#L1-L60) [tests/public-beta/README.md:1-60](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/public-beta/README.md?plain=1#L1-L60)

---

## 4. Launch Operations, Retention, and Authorization

Operator qualification (L27–L30) handles store capacity, quiescent backup/restore, local user boundaries, and execution verification [tests/launch-operations/README.md:1-27](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-operations/README.md?plain=1#L1-L27). 

### Key Verification Commands
To validate store and authority behaviors, operators execute isolated Go test suites from `tools/qxctl` with race detection enabled [tests/launch-operations/README.md:12-20](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-operations/README.md?plain=1#L12-L20):

```sh
GOWORK=off GOTOOLCHAIN=local go test -count=1 -race -json \
  ./internal/snvstate ./internal/scvstate ./internal/scvcorpus \
  ./internal/shvstate ./internal/shvpublicationstate \
  ./internal/scvtransfer ./internal/shvtransfer ./internal/ssiagclient
```

These tests verify quiescent copy/reopen, retained operation reconciliation, adjacent recovery, and malformed evidence handling without claiming kernel-crash durability or live-service deployment [tests/launch-operations/README.md:20-27](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-operations/README.md?plain=1#L20-L27).

Sources: [`tests/launch-operations/README.md:1-28`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-operations/README.md?plain=1#L1-L27) [tests/launch-operations/README.md:1-27](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-operations/README.md?plain=1#L1-L27)

---

## 5. CI Repairs, Repository Policy, and Python-to-Go Migration

As documented in [`tests/public-beta/execution/CI-REPAIR-197.md:1-62`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/public-beta/execution/CI-REPAIR-197.md?plain=1#L1-L61), pull request 197 addressed repository policy violations where first-party Python implementation helpers conflicted with the root repository contract (which excludes first-party Python implementations and dependencies) [tests/public-beta/execution/CI-REPAIR-197.md:1-8](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/public-beta/execution/CI-REPAIR-197.md?plain=1#L1-L8).

All impacted Python helpers and build workflows were refactored to use Go 1.26.5 and its standard library [tests/public-beta/execution/CI-REPAIR-197.md:9-15](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/public-beta/execution/CI-REPAIR-197.md?plain=1#L9-L15). Machine-readable metrics are preserved in `tests/public-beta/execution/ci-repair-197-integration.json` [tests/public-beta/execution/ci-repair-197-integration.json:1-59](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/public-beta/execution/ci-repair-197-integration.json#L1-L59), confirming exact counts for core cells (36), Go commands per core (6), native units (51), and paper criteria (58).

Sources: [`tests/public-beta/execution/CI-REPAIR-197.md:1-62`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/public-beta/execution/CI-REPAIR-197.md?plain=1#L1-L61) [tests/public-beta/execution/CI-REPAIR-197.md:1-61](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/public-beta/execution/CI-REPAIR-197.md?plain=1#L1-L61), [`tests/public-beta/execution/ci-repair-197-integration.json:1-60`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/public-beta/execution/ci-repair-197-integration.json#L1-L59) [tests/public-beta/execution/ci-repair-197-integration.json:1-59](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/public-beta/execution/ci-repair-197-integration.json#L1-L59)
