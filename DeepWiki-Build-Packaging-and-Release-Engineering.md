<!-- Generated from QuanuX/Symphony DeepWiki. Edit the source documentation for lasting changes. -->

# Build, Packaging and Release Engineering

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/qxctl-standalone.yml](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/qxctl-standalone.yml)
- [.github/workflows/release-qualification.yml](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/release-qualification.yml)
- [cmake/PACKAGE-HANDOFF.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/PACKAGE-HANDOFF.md)
- [cmake/SymphonyInstallReceiptV2.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/SymphonyInstallReceiptV2.cmake)
- [cmake/SymphonyInstallReceiptV2.cmake.in](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/SymphonyInstallReceiptV2.cmake.in)
- [cmake/SymphonyInstallReceiptV2Preflight.cmake.in](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/SymphonyInstallReceiptV2Preflight.cmake.in)
- [cmake/mvp-dependencies.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/mvp-dependencies.json)
- [cmake/release/FinalizeNativePayload.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/release/FinalizeNativePayload.cmake)
- [cmake/release/PrepareCandidate.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/release/PrepareCandidate.cmake)
- [cmake/release/SignCandidate.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/release/SignCandidate.cmake)
- [cmake/release/StrictJSON.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/release/StrictJSON.cmake)
- [cmake/release/Support.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/release/Support.cmake)
- [tests/launch-acceptance/DELIVERY-ACCEPTANCE.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/DELIVERY-ACCEPTANCE.md)
- [tests/launch-acceptance/DELIVERY-SET.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/DELIVERY-SET.md)
- [tests/launch-acceptance/acceptance-gates.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/acceptance-gates.go)
- [tests/launch-acceptance/delivery-acceptance_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/delivery-acceptance_test.go)
- [tests/launch-acceptance/delivery-set.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/delivery-set.go)
- [tests/launch-acceptance/delivery-set_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/delivery-set_test.go)
- [tests/package-release/run.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/package-release/run.cmake)

</details>



## Purpose and Scope

The build, packaging, and release engineering subsystem governs how QuanuX Symphony translates its multi-module C++, Go, and Swift codebase into reproducible, verifiable artifacts. It relies on a custom CMake infrastructure [cmake/SymphonyInstallReceiptV2.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/SymphonyInstallReceiptV2.cmake), declarative dependency catalogs [cmake/mvp-dependencies.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/mvp-dependencies.json), strict JSON parsing schemas [cmake/release/StrictJSON.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/release/StrictJSON.cmake), and cryptographic signing via SSHSIG (`symphony-release` and `symphony-delivery-set` namespaces) [tests/launch-acceptance/DELIVERY-SET.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/DELIVERY-SET.md). 

This page serves as the parent overview for Symphony's build and packaging pipeline. For in-depth technical references, consult the following child pages:
- [CMake Infrastructure and Install Receipts](https://github.com/QuanuX/Symphony/wiki/DeepWiki-CMake-Infrastructure-and-Install-Receipts)
- [MVP Dependency Map and Installed Projection](https://github.com/QuanuX/Symphony/wiki/DeepWiki-MVP-Dependency-Map-and-Installed-Projection)
- [Release Candidates, Delivery Sets and Signing](https://github.com/QuanuX/Symphony/wiki/DeepWiki-Release-Candidates-Delivery-Sets-and-Signing)

---

## Build and Packaging Architecture

The following diagram maps the high-level build and release engineering pipeline from source components to signed delivery sets, utilizing specific codebase paths and script entities.

```mermaid
graph TD
    subgraph "Source Space"
        S1["cmake/mvp-dependencies.json"]
        S2["modules/*/CMakeLists.txt"]
    end

    subgraph "CMake Build and Packaging"
        B1["cmake/release/PrepareCandidate.cmake"]
        B2["cmake/release/FinalizeNativePayload.cmake"]
        B3["cmake/release/SignCandidate.cmake"]
    end

    subgraph "Verification and Delivery"
        V1["tests/launch-acceptance/delivery-set.go"]
        V2["cmake/release/VerifyCandidate.cmake"]
    end

    S1 --> B1
    S2 --> B2
    B2 --> B1
    B1 --> B3
    B3 --> V2
    V1 --> V2
```
*Sources: [cmake/mvp-dependencies.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/mvp-dependencies.json), [cmake/release/PrepareCandidate.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/release/PrepareCandidate.cmake), [cmake/release/FinalizeNativePayload.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/release/FinalizeNativePayload.cmake), [cmake/release/SignCandidate.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/release/SignCandidate.cmake), [tests/launch-acceptance/delivery-set.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/delivery-set.go), [cmake/release/VerifyCandidate.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/release/VerifyCandidate.cmake)*

---

## 7.1 CMake Infrastructure and Install Receipts

The CMake infrastructure provides custom helpers for building native modules, generating interfaces, and sealing exact-byte Install Receipts (v2). It enforces strict separation between build directories, packaging stages, and managed root installations [cmake/PACKAGE-HANDOFF.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/PACKAGE-HANDOFF.md).

Key capabilities include:
- **Install Receipt v2 Preflight & Sealing**: Ensures atomic creation of receipt metadata, tracking installed file hashes, sizes, and permissions without allowing unmanaged overwrites [cmake/SymphonyInstallReceiptV2.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/SymphonyInstallReceiptV2.cmake).
- **Dependency Notices & Generated Interfaces**: Automates the generation of header interfaces and packaging manifests across C++ components [cmake/PACKAGE-HANDOFF.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/PACKAGE-HANDOFF.md).
- **Go Candidate Identities & Uninstallers**: Binds Go module binaries to immutable packaging descriptors and generates reliable clean-up logic [tests/launch-acceptance/delivery-set.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/delivery-set.go).

For details, see [CMake Infrastructure and Install Receipts](https://github.com/QuanuX/Symphony/wiki/DeepWiki-CMake-Infrastructure-and-Install-Receipts).

Sources:
- [cmake/PACKAGE-HANDOFF.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/PACKAGE-HANDOFF.md)
- [cmake/SymphonyInstallReceiptV2.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/SymphonyInstallReceiptV2.cmake)
- [tests/package-release/run.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/package-release/run.cmake)

---

## 7.2 MVP Dependency Map and Installed Projection

Symphony maintains a centralized declarative catalog of all components, modules, libraries, and tools in `cmake/mvp-dependencies.json` [cmake/mvp-dependencies.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/mvp-dependencies.json). This catalog defines the baseline ancestry, required platform matrices, and qualification boundaries across Linux (Ubuntu LTS x86_64, ARM64, DGX Spark) and Apple Silicon macOS [cmake/mvp-dependencies.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/mvp-dependencies.json).

```mermaid
graph TD
    subgraph "Catalog & Verification"
        D1["cmake/mvp-dependencies.json"]
        D2["cmake/VerifyMVPReleaseIdentities.cmake"]
        D3["tests/launch-acceptance/go-candidate-closure.sh"]
    end

    subgraph "Workspace & Closure"
        W1["go.work"]
        W2["modules/accordare-stav-producer"]
    end

    D1 --> D2
    D1 --> D3
    W1 --> W2
    D3 --> W2
```
*Sources: [cmake/mvp-dependencies.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/mvp-dependencies.json), [.github/workflows/release-qualification.yml](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/release-qualification.yml)*

Highlights of the dependency projection system include:
- **Catalog Management**: Tracks 73 component roots, native packages, and Go modules with explicit disposition labels [cmake/mvp-dependencies.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/mvp-dependencies.json).
- **Verification Scripts**: Automated driver scripts (`VerifyMVPReleaseIdentities.cmake`, `check-go-candidate-closure.sh`) confirm that component ancestry and dependency closures remain unbroken during CI [-.github/workflows/release-qualification.yml](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/release-qualification.yml).
- **`go.work` Owner Closure**: Multi-module Go workspaces manage inter-module dependencies while preventing drift from public module releases [-.github/workflows/release-qualification.yml](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/release-qualification.yml).

For details, see [MVP Dependency Map and Installed Projection](https://github.com/QuanuX/Symphony/wiki/DeepWiki-MVP-Dependency-Map-and-Installed-Projection).

Sources:
- [cmake/mvp-dependencies.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/mvp-dependencies.json)
- [.github/workflows/release-qualification.yml](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/release-qualification.yml)

---

## 7.3 Release Candidates, Delivery Sets and Signing

Releasing Symphony artifacts involves preparing candidate bundles, aggregating multi-artifact delivery sets, and performing cryptographic validation via SSHSIG [tests/launch-acceptance/DELIVERY-SET.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/DELIVERY-SET.md). 

The release preparation lifecycle follows these distinct operational phases:
1. **Preparation**: `PrepareCandidate.cmake` gathers the exact receipt closure, platform evidence, and build digests into an immutable archive (`candidate.tar`) and metadata manifest (`candidate.json`) [cmake/PACKAGE-HANDOFF.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/PACKAGE-HANDOFF.md).
2. **Signing**: `SignCandidate.cmake` and `SignDeliverySet.cmake` apply SSH signatures over inventory and delivery set files using explicit private keys under the `symphony-release` or `symphony-delivery-set` namespaces [tests/launch-acceptance/DELIVERY-SET.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/DELIVERY-SET.md), [cmake/PACKAGE-HANDOFF.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/PACKAGE-HANDOFF.md).
3. **Verification**: `VerifyCandidate.cmake` and `delivery-set.go` validate multi-artifact selections, byte sizes, file modes, and cryptographic signatures before local unpacking or distribution [tests/launch-acceptance/DELIVERY-SET.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/DELIVERY-SET.md), [cmake/PACKAGE-HANDOFF.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/PACKAGE-HANDOFF.md).

For details, see [Release Candidates, Delivery Sets and Signing](https://github.com/QuanuX/Symphony/wiki/DeepWiki-Release-Candidates-Delivery-Sets-and-Signing).

Sources:
- [tests/launch-acceptance/DELIVERY-SET.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/DELIVERY-SET.md)
- [cmake/PACKAGE-HANDOFF.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/PACKAGE-HANDOFF.md)
- [.github/workflows/release-qualification.yml](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/release-qualification.yml)
- [cmake/release/Support.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/release/Support.cmake)
