<!-- Generated from QuanuX/Symphony DeepWiki. Edit the source documentation for lasting changes. -->

# Release Candidates, Delivery Sets and Signing

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [cmake/release/SignDeliverySet.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/release/SignDeliverySet.cmake)
- [cmake/release/delivery-acceptance-v1.schema.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/release/delivery-acceptance-v1.schema.json)
- [cmake/release/delivery-definition-v1.schema.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/release/delivery-definition-v1.schema.json)
- [cmake/release/delivery-selection-v1.schema.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/release/delivery-selection-v1.schema.json)
- [cmake/release/delivery-set-v1.schema.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/release/delivery-set-v1.schema.json)
- [libraries/knowledge-vector-engine-cpp/cmake/uninstall.cmake.in](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/libraries/knowledge-vector-engine-cpp/cmake/uninstall.cmake.in)
- [modules/ssfv-engine/tests/ssfv_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/ssfv-engine/tests/ssfv_test.cpp)
- [modules/ssiag-provider-private-store/tests/sdk-consumer/CMakeLists.txt](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/ssiag-provider-private-store/tests/sdk-consumer/CMakeLists.txt)
- [modules/ssiag-provider-private-store/tests/sdk-consumer/main.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/ssiag-provider-private-store/tests/sdk-consumer/main.cpp)
- [tests/launch-acceptance/acceptance-gates-main.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/acceptance-gates-main.go)
- [tests/launch-acceptance/acceptance-gates_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/acceptance-gates_test.go)
- [tests/native-sdk-distribution/README.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/native-sdk-distribution/README.md)
- [tests/native-sdk-distribution/inspect-uninstaller.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/native-sdk-distribution/inspect-uninstaller.cmake)
- [tests/native-sdk-distribution/main.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/native-sdk-distribution/main.go)
- [tests/native-sdk-distribution/main_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/native-sdk-distribution/main_test.go)
- [tests/native-sdk-distribution/manifest.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/native-sdk-distribution/manifest.json)
- [tests/native-sdk-distribution/mechanics/CMakeLists.txt](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/native-sdk-distribution/mechanics/CMakeLists.txt)
- [tests/native-sdk-distribution/mechanics/main.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/native-sdk-distribution/mechanics/main.cpp)
- [tests/native-sdk-distribution/run.sh](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/native-sdk-distribution/run.sh)
- [tests/package-release/README.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/package-release/README.md)

</details>



## Purpose and Scope
This page details release candidate preparation, delivery set schemas, cryptographic signing infrastructure, package-release relocation tests, and native SDK distribution validation within QuanuX Symphony. It covers the exact mechanics of candidate workflows, structural JSON schemas for delivery sets and selections (`cmake/release/delivery-set-v1.schema.json` [cmake/release/delivery-set-v1.schema.json:1-82](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/release/delivery-set-v1.schema.json#L1-L82)), detached SSH-signature verification (`cmake/release/SignDeliverySet.cmake` [cmake/release/SignDeliverySet.cmake:1-48](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/release/SignDeliverySet.cmake#L1-L48)), and packaging regression suites (`tests/package-release/README.md` [tests/package-release/README.md:1-74](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/package-release/README.md?plain=1#L1-L74)).

Sources:
- `tests/package-release/README.md` [tests/package-release/README.md:1-74](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/package-release/README.md?plain=1#L1-L74)
- `cmake/release/delivery-set-v1.schema.json` [cmake/release/delivery-set-v1.schema.json:1-82](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/release/delivery-set-v1.schema.json#L1-L82)
- `cmake/release/SignDeliverySet.cmake` [cmake/release/SignDeliverySet.cmake:1-48](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/release/SignDeliverySet.cmake#L1-L48)

---

## Delivery Set Schemas and Cryptographic Signing

The release delivery infrastructure relies on strict structural schemas (`delivery-set-v1.schema.json` [cmake/release/delivery-set-v1.schema.json:1-82](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/release/delivery-set-v1.schema.json#L1-L82), `delivery-selection-v1.schema.json` [cmake/release/delivery-selection-v1.schema.json:1-46](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/release/delivery-selection-v1.schema.json#L1-L46), and `delivery-definition-v1.schema.json` [cmake/release/delivery-definition-v1.schema.json:1-442](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/release/delivery-definition-v1.schema.json#L1-L442)) to govern release artifacts before signature application. 

The signing helper `cmake/release/SignDeliverySet.cmake` [cmake/release/SignDeliverySet.cmake:1-48](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/release/SignDeliverySet.cmake#L1-L48) enforces absolute path requirements, absence of CMake delimiters or line breaks [cmake/release/SignDeliverySet.cmake:4-12](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/release/SignDeliverySet.cmake#L4-L12), and regular file status [cmake/release/SignDeliverySet.cmake:13-15](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/release/SignDeliverySet.cmake#L13-L15) for the delivery tool, delivery root, selection manifest, allowed signers, and sign key.

Diagram: Delivery Signing and Validation Flow
```mermaid
graph TD
    A["PrepareCandidate"] -->|Generates| B["delivery-set.json"]
    B -->|Validated by| C["delivery-set-v1.schema.json"]
    B -->|Processed by| D["SignDeliverySet.cmake"]
    D -->|Executes| E["ssh-keygen -Y sign"]
    E -->|Produces| F["delivery-set.json.sig"]
    F -->|Verified by| G["VerifyCandidate / delivery-tool"]
    
    classDef default stroke:#333,stroke-width:2px;
```
Sources:
- `cmake/release/SignDeliverySet.cmake` [cmake/release/SignDeliverySet.cmake:1-48](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/release/SignDeliverySet.cmake#L1-L48)
- `cmake/release/delivery-set-v1.schema.json` [cmake/release/delivery-set-v1.schema.json:1-82](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/release/delivery-set-v1.schema.json#L1-L82)
- `cmake/release/delivery-selection-v1.schema.json` [cmake/release/delivery-selection-v1.schema.json:1-46](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/release/delivery-selection-v1.schema.json#L1-L46)

---

## Package-Release Relocation Tests and Lifecycle Regressions

The package-release test harness (`tests/package-release/README.md` [tests/package-release/README.md:1-74](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/package-release/README.md?plain=1#L1-L74)) exercises candidate finalization, immutable receipt hashing, side-by-side installation, relocation, native execution, and managed-root ownership fences.

Key properties verified by the harness include:
- Rejection of receipt/platform OS and architecture mismatches prior to candidate output generation [tests/package-release/README.md:27-28](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/package-release/README.md?plain=1#L27-L28).
- Detached signature verification binding archive and evidence bytes [tests/package-release/README.md:28-29](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/package-release/README.md?plain=1#L28-L29).
- Extraction of verified archives into fresh directories, relocation, inventory checks, and probe execution [tests/package-release/README.md:29-30](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/package-release/README.md?plain=1#L29-L30).
- Negative test cases covering wrong signers, altered signed manifests, damaged payload bytes, and unmapped target claims [tests/package-release/README.md:30-33](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/package-release/README.md?plain=1#L30-L33).

Diagram: Package Candidate Lifecycle and Relocation Flow
```mermaid
graph TD
    H["run.cmake / package-release"] -->|Invokes| I["Candidate Staging"]
    I -->|Builds & hashes| J["Immutable Receipt Inventory"]
    J -->|Extracts to| K["Fresh Private Prefix"]
    K -->|Runs relocation check| L["Unpacked Inventory Verification"]
    L -->|Executes probes| M["Package-Release Relocation Test Pass"]
    
    classDef default stroke:#333,stroke-width:2px;
```
Sources:
- `tests/package-release/README.md` [tests/package-release/README.md:1-74](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/package-release/README.md?plain=1#L1-L74)

---

## Native SDK Distribution and Unmanaged Prefix Contracts

The native SDK distribution harness (`tests/native-sdk-distribution/README.md` [tests/native-sdk-distribution/README.md:1-74](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/native-sdk-distribution/README.md?plain=1#L1-L74)) and its test suite (`tests/native-sdk-distribution/main_test.go` [tests/native-sdk-distribution/main_test.go:1-181](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/native-sdk-distribution/main_test.go#L1-L181)) validate the installation and removal of 24 native SDK producers declared in `tests/native-sdk-distribution/manifest.json` [tests/native-sdk-distribution/manifest.json:1-195](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/native-sdk-distribution/manifest.json#L1-L195).

The test suite exercises:
- Runtime closure validation (`TestRuntimeClosureRejectsMissingOrMisorderedDependency`) ensuring missing, ordered, or cyclic dependencies fail correctly [tests/native-sdk-distribution/main_test.go:16-43](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/native-sdk-distribution/main_test.go#L16-L43).
- Exact inventory header matching (`TestConfiguredFileSetRejectsOmittedAndDuplicateHeaders`) preventing missing or duplicate owned headers [tests/native-sdk-distribution/main_test.go:44-54](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/native-sdk-distribution/main_test.go#L44-L54).
- Bounded process group cleanup (`TestBoundedOutputCleansDescendants` and `boundedOutput`) ensuring subprocess hygiene under cancellation or timeout [tests/native-sdk-distribution/main_test.go:58-133](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/native-sdk-distribution/main_test.go#L58-L133).

Diagram: Native SDK Distribution Verification Architecture
```mermaid
graph TD
    N["mvp-dependencies.json"] -->|Evaluated by| O["TestRuntimeClosureRejectsMissingOrMisorderedDependency"]
    P["tests/native-sdk-distribution/manifest.json"] -->|Parsed by| Q["TestCanonicalSDKCoverage"]
    Q -->|Drains output via| R["boundedOutput"]
    R -->|Validates uninstallation| S["inspect-uninstaller.cmake"]
    
    classDef default stroke:#333,stroke-width:2px;
```
Sources:
- `tests/native-sdk-distribution/README.md` [tests/native-sdk-distribution/README.md:1-74](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/native-sdk-distribution/README.md?plain=1#L1-L74)
- `tests/native-sdk-distribution/main_test.go` [tests/native-sdk-distribution/main_test.go:1-181](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/native-sdk-distribution/main_test.go#L1-L181)
- `tests/native-sdk-distribution/manifest.json` [tests/native-sdk-distribution/manifest.json:1-195](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/native-sdk-distribution/manifest.json#L1-L195)
