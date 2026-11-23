<!-- Generated from QuanuX/Symphony DeepWiki. Edit the source documentation for lasting changes. -->

# Launch Acceptance and Delivery Verification

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/LAUNCH.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/LAUNCH.md)
- [.github/RELEASE-GATES.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/RELEASE-GATES.md)
- [.github/workflows/package-release.yml](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/package-release.yml)
- [.github/workflows/qxctl-standalone.yml](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/qxctl-standalone.yml)
- [.github/workflows/release-qualification.yml](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/release-qualification.yml)
- [README.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/README.md)
- [assets/symphony-formal-specs.svg](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/assets/symphony-formal-specs.svg)
- [assets/symphony-hero-terminal.svg](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/assets/symphony-hero-terminal.svg)
- [assets/symphony-pillars-matrix.svg](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/assets/symphony-pillars-matrix.svg)
- [cmake/mvp-dependencies.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/mvp-dependencies.json)
- [modules/secure-identity-access-governance/tests/release-owner/main_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/tests/release-owner/main_test.go)
- [tests/launch-acceptance/DELIVERY-ACCEPTANCE.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/DELIVERY-ACCEPTANCE.md)
- [tests/launch-acceptance/DELIVERY-SET.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/DELIVERY-SET.md)
- [tests/launch-acceptance/README.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/README.md)
- [tests/launch-acceptance/acceptance-gates.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/acceptance-gates.go)
- [tests/launch-acceptance/delivery-acceptance_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/delivery-acceptance_test.go)
- [tests/launch-acceptance/delivery-set.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/delivery-set.go)
- [tests/launch-acceptance/delivery-set_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/delivery-set_test.go)
- [tests/launch-acceptance/plan.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/plan.json)
- [tests/launch-acceptance/prepare-review.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/prepare-review.cmake)
- [tests/launch-acceptance/qualify-go-owners.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/qualify-go-owners.go)
- [tests/launch-acceptance/qualify-go-owners_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/qualify-go-owners_test.go)
- [tests/package-release/run.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/package-release/run.cmake)

</details>



## Purpose and Scope

This page covers the technical implementation, validation doctrines, and execution workflows for launch acceptance and multi-artifact delivery verification in QuanuX Symphony. It details the operation of the standard-library Go release utility `tests/launch-acceptance/delivery-set.go`, its operating modes, strict JSON parsing bounds, cryptographic signature validation under the `symphony-delivery-set` namespace, candidate-host extraction mechanics, `plan.json` acceptance scenarios, review preparation via `prepare-review.cmake`, and the public beta release gates doctrine.

---

## 1. Delivery Set Architecture and `delivery-set.go` Modes

The multi-artifact delivery set orchestrator `tests/launch-acceptance/delivery-set.go` binds an explicitly selected set of native, Go, Swift, vendor, and corresponding-source artifacts into an immutable index (`delivery-set.json`) [tests/launch-acceptance/DELIVERY-SET.md:3-6](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/DELIVERY-SET.md?plain=1#L3-L6). 

### Data Structures and Parser Bounds

The tool enforces rigid parsing rules to prevent supply chain tampering or malformed structural state:
- `dsSelection`: Declares the protocol `symphony.release.delivery-selection.v1`, source commit/tree hashes, target execution profile, capability/dependency/identity manifest digests, and artifact choices [tests/launch-acceptance/delivery-set.go:55-63](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/delivery-set.go#L55-L63).
- `dsDefinition`: Associates the set ID, a strict sorted list of relative file paths, and detailed artifact descriptions [tests/launch-acceptance/delivery-set.go:92-96](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/delivery-set.go#L92-L96).
- `dsIndex`: The sealed output index containing policy digests, file inventory hashes, size, POSIX modes, and publication flags [tests/launch-acceptance/delivery-set.go:97-110](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/delivery-set.go#L97-L110).
- `dsResult`: Reports verification telemetry including verified files/bytes, signature validity, and pending owner adapters [tests/launch-acceptance/delivery-set.go:111-127](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/delivery-set.go#L111-L127).

JSON payloads are bounded to 16 MiB (`dsMetadataLimit`), a recursion depth of 32, and a maximum of 200,000 nodes [tests/launch-acceptance/DELIVERY-SET.md:40](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/DELIVERY-SET.md?plain=1#L40). Payload sizes cannot exceed 16 GiB (`dsPayloadLimit`) across at most 4,096 artifacts and 65,536 files [tests/launch-acceptance/DELIVERY-SET.md:42-43](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/DELIVERY-SET.md?plain=1#L42-L43).

### Operating Modes

The utility operates via discrete, non-overlapping execution modes defined in `tests/launch-acceptance/delivery-set.go`:
- `prepare`: Hashes all admitted files within the delivery root and generates `delivery-set.json` exclusively. It refuses execution if an index or signature already exists [tests/launch-acceptance/DELIVERY-SET.md:86-88](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/DELIVERY-SET.md?plain=1#L86-L88).
- `validate`: Checks file existence, SHA-256 hashes, sizes, and permissions against the index without evaluating cryptographic signatures [tests/launch-acceptance/DELIVERY-SET.md:81-84](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/DELIVERY-SET.md?plain=1#L81-L84).
- `verify`: Performs byte verification and verifies an SSH signature (`delivery-set.json.sig`) under the `symphony-delivery-set` namespace using an independently supplied allowed-signers policy [tests/launch-acceptance/DELIVERY-SET.md:101-104](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/DELIVERY-SET.md?plain=1#L101-L104).
- `inspect-owner`: Invokes read-only receipt readers for core modules (`SSIAG`, `STAV`, and `Accordare`) on specific artifacts [tests/launch-acceptance/DELIVERY-SET.md:19-22](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/DELIVERY-SET.md?plain=1#L19-L22).
- `inspect-executable`: Runs an authenticated command's fixed version query in an isolated empty home directory only after complete signature and byte verification [tests/launch-acceptance/delivery-set.go:3-5](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/delivery-set.go#L3-L5).

Title: Delivery Set Verification Flow
```mermaid
flowchart TD
    Sel["dsSelection\n(delivery-selection-v1.schema.json)"] --> Prep["dsRun(prepare)\nHash & Build Index"]
    Def["dsDefinition\n(delivery-definition-v1.schema.json)"] --> Prep
    Prep --> Index["delivery-set.json\n(Sealed Index)"]
    Index --> Val["dsRun(validate)\nByte & Hash Verification"]
    Policy["Allowed-Signers Policy"] --> Ver["dsRun(verify)\nSSH Signature Check"]
    Index --> Ver
    Ver --> Res["dsResult\n(SignatureValid, VerifiedBytes)"]
    Res --> Owner["inspect-owner / inspect-executable\nRead-Only Receipt Reader"]

    subgraph CodeSpace ["Code Entity Space"]
        Prep
        Val
        Ver
        Owner
    end
    
    subgraph DocSpace ["Natural Language Space"]
        Sel
        Def
        Index
        Policy
    end
```
Sources: [`tests/launch-acceptance/delivery-set.go`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/delivery-set.go), [`tests/launch-acceptance/DELIVERY-SET.md`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/DELIVERY-SET.md), [`tests/launch-acceptance/delivery-set_test.go`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/delivery-set_test.go)

---

## 2. Candidate-Host Extraction and Byte Verification

Candidate packages are unpacked and verified on isolated reference hosts using standalone verification tooling [tests/launch-acceptance/README.md:16-18](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/README.md?plain=1#L16-L18).

### Candidate Host Extraction Utility

The `candidate-host.go` tool extracts and validates candidate archives into a private working directory outside the source tree [tests/launch-acceptance/README.md:46-51](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/README.md?plain=1#L46-L51). Operators invoke the tool specifying absolute filesystem paths for the repository, candidate root, allowed-signers file, signer identity, target profile, and work directory [tests/launch-acceptance/README.md:57-63](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/README.md?plain=1#L57-L63).

### Cryptographic Assurance and Policy Isolation

Verification enforces strict separation between developer build caches and production distribution:
- Archives must contain the exact eight candidate files: `candidate.tar`, `candidate.json`, `candidate.json.sig`, `platform-evidence.json`, `build-evidence.json`, `dependency-map.json`, `identity-catalog.json`, and `SHA256SUMS` [tests/launch-acceptance/DELIVERY-SET.md:55-58](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/DELIVERY-SET.md?plain=1#L55-L58).
- Fixture signing keys are restricted to disposable test runs and cannot authorize production releases [tests/launch-acceptance/README.md:17](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/README.md?plain=1#L17).
- Loader resolution and receipt validation are executed in pristine target prefixes without relying on developer system directories [tests/launch-acceptance/README.md:17-18](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/README.md?plain=1#L17-L18).

Title: Candidate Host Extraction & Verification Architecture
```mermaid
flowchart TD
    CandidateFiles["Candidate Archive Bundle\n(candidate.tar, SHA256SUMS)"] --> VerifyCandidate["VerifyCandidate.cmake\nSHA-256 & Signature Check"]
    Policy["Independent Allowed-Signers Policy"] --> VerifyCandidate
    VerifyCandidate --> Extract["candidate-host.go\nClean-Host Extraction"]
    Extract --> WorkDir["Private Working Prefix\n(Isolate from Developer Cache)"]
    WorkDir --> ReceiptVal["symphony_install_receipt_v2\nPreflight & Receipt Seal"]

    subgraph CodeSpace ["Code Entity Space"]
        VerifyCandidate --> Extract
        Extract --> WorkDir
        ReceiptVal
    end

    subgraph DocSpace ["Natural Language Space"]
        CandidateFiles
        Policy
    end
```
Sources: [`tests/launch-acceptance/README.md`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/README.md), [`tests/launch-acceptance/DELIVERY-SET.md`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/DELIVERY-SET.md), [`tests/package-release/run.cmake`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/package-release/run.cmake)

---

## 3. Acceptance Gates and `plan.json` Execution

The candidate acceptance plan (`tests/launch-acceptance/plan.json`) outlines required test profiles, system images, and structured scenarios [tests/launch-acceptance/README.md:14-19](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/README.md?plain=1#L14-L19).

### Required Operating Profiles

Platform verification targets four primary profiles [tests/launch-acceptance/README.md:14](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/README.md?plain=1#L14):
- `macos-15` (ARM64 Apple Silicon)
- `ubuntu-24.04` (AMD64)
- `ubuntu-24.04-arm` (ARM64)
- `ubuntu-26.04` (AMD64 with optional C++ node keyring)

### Scenario Execution Doctrine

Executing acceptance scenarios follows a strict operational sequence:
1. **Pristine Environment**: Start from a host with no inherited Symphony installation or build cache [tests/launch-acceptance/README.md:16](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/README.md?plain=1#L16).
2. **Provenance Check**: Verify signed manifests and signer policies before ingestion [tests/launch-acceptance/README.md:17](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/README.md?plain=1#L17).
3. **Structured Ingestion**: Unpack payload bundles via the reviewed package recipe and verify archive-to-extracted-byte correspondence [tests/launch-acceptance/README.md:18](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/README.md?plain=1#L18).
4. **Provider Simulation & Refusal**: Exercise provider paths (such as IBKR TWS or market data feeds) under bounded read-only conditions, validating entitlement refusals, disconnections, and cancellation recovery [tests/launch-acceptance/README.md:19-20](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/README.md?plain=1#L19-L20).
5. **Lifecycle Resilience**: Test side-by-side upgrades, compatible rollbacks, interrupted operations, and clean removal while verifying that user stores and sentinel files remain untouched [tests/launch-acceptance/README.md:21](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/README.md?plain=1#L21).

Sources: [`tests/launch-acceptance/README.md`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/README.md), [`.github/workflows/release-qualification.yml`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/release-qualification.yml), [`.github/RELEASE-GATES.md`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/RELEASE-GATES.md)

---

## 4. Review Preparation (`prepare-review.cmake`) and Release Gates Doctrine

Before candidate selection and package distribution, release engineers conduct review preparations to establish frozen source inventories and verify structural dependencies [.github/RELEASE-GATES.md:5-13](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/RELEASE-GATES.md?plain=1#L5-L13).

### Review Preparation Workflow

The review process utilizes helper scripts and CMake configurations to generate component inventories:
- `prepare-review.cmake` inventories all components, versions, and unfilled acceptance inputs against the active source commit [tests/launch-acceptance/README.md:40-42](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/README.md?plain=1#L40-L42).
- `.github/workflows/release-qualification.yml` executes Go module race suites across all supported OS matrices and validates MVP release identities via `cmake -P cmake/VerifyMVPReleaseIdentities.cmake` [.github/workflows/release-qualification.yml:57-77](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/release-qualification.yml#L57-L77).
- Candidate closures are verified using `tests/launch-acceptance/check-go-candidate-closure.sh` to ensure strict correspondence between repository sources and published Go binaries [.github/workflows/release-qualification.yml:111-117](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/release-qualification.yml#L111-L117).

### Public Beta Feature Freeze

The public beta release adheres to a strict feature freeze doctrine [.github/RELEASE-GATES.md:5](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/RELEASE-GATES.md?plain=1#L5). New product and provider features are deferred while stabilization fixes, targeted regressions, packaging improvements, and credential-status documentation proceed [.github/RELEASE-GATES.md:5-10](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/RELEASE-GATES.md?plain=1#L5-L10). Retained promises requiring missing implementation are formally cataloged as open responsibilities rather than silent omissions [.github/RELEASE-GATES.md:10-13](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/RELEASE-GATES.md?plain=1#L10-L13).

Sources: [`.github/RELEASE-GATES.md`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/RELEASE-GATES.md), [`.github/workflows/release-qualification.yml`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/release-qualification.yml), [`tests/launch-acceptance/README.md`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/README.md)
