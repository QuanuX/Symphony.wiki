<!-- Generated from QuanuX/Symphony DeepWiki. Edit the source documentation for lasting changes. -->

# CMake Infrastructure and Install Receipts

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/scripts/prepare-mvp-dependencies.sh](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/scripts/prepare-mvp-dependencies.sh)
- [.github/workflows/ownership-regression.yml](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/ownership-regression.yml)
- [cmake/PACKAGE-HANDOFF.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/PACKAGE-HANDOFF.md)
- [cmake/SymphonyDependencyNotices.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/SymphonyDependencyNotices.cmake)
- [cmake/SymphonyGoCandidateIdentities.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/SymphonyGoCandidateIdentities.cmake)
- [cmake/SymphonyInstallReceiptV2.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/SymphonyInstallReceiptV2.cmake)
- [cmake/SymphonyInstallReceiptV2.cmake.in](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/SymphonyInstallReceiptV2.cmake.in)
- [cmake/SymphonyInstallReceiptV2Preflight.cmake.in](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/SymphonyInstallReceiptV2Preflight.cmake.in)
- [cmake/notices/CaptureExternal.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/notices/CaptureExternal.cmake)
- [cmake/notices/PUBLISHER-REVIEW.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/notices/PUBLISHER-REVIEW.md)
- [cmake/notices/curl-8.7.1.COPYING](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/notices/curl-8.7.1.COPYING)
- [cmake/notices/sources.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/notices/sources.json)
- [cmake/notices/zstd-1.5.7.LICENSE](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/notices/zstd-1.5.7.LICENSE)
- [cmake/release/FinalizeNativePayload.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/release/FinalizeNativePayload.cmake)
- [cmake/release/PrepareCandidate.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/release/PrepareCandidate.cmake)
- [cmake/release/SignCandidate.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/release/SignCandidate.cmake)
- [cmake/release/StrictJSON.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/release/StrictJSON.cmake)
- [cmake/release/Support.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/release/Support.cmake)
- [modules/accordare-stav-producer/tests/release-owner/main.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/accordare-stav-producer/tests/release-owner/main.go)
- [modules/accordare-stav-producer/tests/release-owner/main_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/accordare-stav-producer/tests/release-owner/main_test.go)
- [modules/native-source-support-cpp/CMakeLists.txt](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/native-source-support-cpp/CMakeLists.txt)
- [modules/secure-identity-access-governance/platform/linux-node-keyring/cmake/SymphonyNodeKeyringConfig.cmake.in](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/platform/linux-node-keyring/cmake/SymphonyNodeKeyringConfig.cmake.in)
- [modules/secure-identity-access-governance/platform/linux-node-keyring/cmake/uninstall.cmake.in](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/platform/linux-node-keyring/cmake/uninstall.cmake.in)
- [modules/secure-identity-access-governance/platform/linux-node-keyring/hardware/keyring-daemon.conf](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/platform/linux-node-keyring/hardware/keyring-daemon.conf)
- [modules/secure-identity-access-governance/tests/release-owner/main.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/tests/release-owner/main.go)
- [modules/sqav-databento-dbn-cpp/CMakeLists.txt](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-databento-dbn-cpp/CMakeLists.txt)
- [modules/sqav-databento-reference-cpp/CMakeLists.txt](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-databento-reference-cpp/CMakeLists.txt)
- [modules/sqav-request-engine/CMakeLists.txt](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-request-engine/CMakeLists.txt)
- [modules/stav-append-authority/tests/release-owner/main.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/stav-append-authority/tests/release-owner/main.go)
- [modules/stav-append-authority/tests/release-owner/main_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/stav-append-authority/tests/release-owner/main_test.go)

</details>



## Purpose and Scope

This page documents the CMake build system helpers, packaging infrastructure, and the Install Receipt v2 specification within the QuanuX Symphony codebase. Symphony relies on strict build isolation, immutable receipt sealing for native payloads, pinned dependency notices, generated contract interfaces, and exact candidate build identities to guarantee sovereign infrastructure and reproducible operational environments.

Sources: [cmake/PACKAGE-HANDOFF.md:1-15](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/PACKAGE-HANDOFF.md?plain=1#L1-L15), [cmake/SymphonyGoCandidateIdentities.cmake:1-30](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/SymphonyGoCandidateIdentities.cmake#L1-L30)

---

## Install Receipt v2 and Preflight Architecture

The Install Receipt v2 framework enforces immutable payload tracking, precise file ownership, and cryptographic integrity verification for all native binaries, libraries, schemas, and documentation installed by Symphony modules. 

Before installation scripts write files to a target prefix, `symphony_install_receipt_v2_preflight` (defined in `cmake/SymphonyInstallReceiptV2.cmake`) executes preflight checks. It validates the stage root, ensures strict isolation against path redirections, and verifies that the preflight receipt path matches expected layouts (`libexec/` and `share/`) as demonstrated in `modules/sqav-request-engine/CMakeLists.txt` [modules/sqav-request-engine/CMakeLists.txt:6-12](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-request-engine/CMakeLists.txt#L6-L12).

```mermaid
graph TD
    subgraph "Natural Language Space"
        A["Preflight Stage Verification"] --> B["Payload File Ownership"]
        B --> C["Install Receipt v2 Sealing"]
    end
    subgraph "Code Entity Space"
        D["symphony_install_receipt_v2_preflight"] --> E["install(TARGETS ...)"]
        E --> F["symphony_install_receipt_v2"]
    end
    A --> D
    B --> E
    C --> F
```
Sources: [cmake/PACKAGE-HANDOFF.md:17-35](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/PACKAGE-HANDOFF.md?plain=1#L17-L35), [modules/sqav-request-engine/CMakeLists.txt:1-87](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-request-engine/CMakeLists.txt#L1-L87)

The `symphony_install_receipt_v2` macro serializes metadata into `install-receipt.json`, recording component IDs, vector identifiers, version stamps, SHA-256 file hashes, and entry point bindings.

Sources: [modules/sqav-request-engine/CMakeLists.txt:86-87](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-request-engine/CMakeLists.txt#L86-L87)

---

## Dependency Notices and Capture Mechanisms

External dependencies such as `curl` and `zstd` are managed via pinned source downloads, local build trees, and strict checksum validation. The script `.github/scripts/prepare-mvp-dependencies.sh` downloads exact tarballs, validates SHA-256 digests against publisher release assets, builds static/shared libraries with platform-specific TLS options, and invokes `CaptureExternal.cmake` to bundle versioned licenses and notices [.github/scripts/prepare-mvp-dependencies.sh:1-53](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/scripts/prepare-mvp-dependencies.sh#L1-L53).

The CMake helper `SymphonyDependencyNotices.cmake` exposes `symphony_dependency_notice()`, which matches external dependency names to their verified license files, ensuring that redistributed binaries maintain complete legal and provenance records without relying on unmanaged system packages [modules/sqav-request-engine/CMakeLists.txt:78-82](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-request-engine/CMakeLists.txt#L78-L82).

```mermaid
graph TD
    subgraph "Natural Language Space"
        G["External Source Download"] --> H["SHA256 Checksum Validation"]
        H --> I["License Capture and Notice Binding"]
    end
    subgraph "Code Entity Space"
        J["prepare-mvp-dependencies.sh"] --> K["shasum -a 256 --check"]
        K --> L["symphony_dependency_notice"]
    end
    G --> J
    H --> K
    I --> L
```
Sources: [.github/scripts/prepare-mvp-dependencies.sh:1-53](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/scripts/prepare-mvp-dependencies.sh#L1-L53), [cmake/SymphonyDependencyNotices.cmake:1-29](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/SymphonyDependencyNotices.cmake#L1-L29), [modules/sqav-request-engine/CMakeLists.txt:78-82](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-request-engine/CMakeLists.txt#L78-L82)

---

## Generated Interfaces and Go Candidate Identities

Symphony utilizes automated interface code generation and isolated Go build recipes to construct verifiable binaries. `cmake/SymphonyGoCandidateIdentities.cmake` manages isolated builds for Go commands. It enforces clean Git checkouts (`git status --porcelain`), fixes `SOURCE_DATE_EPOCH` from commit timestamps, isolates `GOMODCACHE` and `GOTMPDIR`, and verifies exact Go toolchain requirements (Go `v1.26.5`) [cmake/SymphonyGoCandidateIdentities.cmake:1-75](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/SymphonyGoCandidateIdentities.cmake#L1-L75).

The script parses `mvp-release-identities.json` to inspect component paths, entry points, package versions, and linker version symbols (e.g., `github.com/QuanuX/Symphony/.../internal/version.Version`) [cmake/SymphonyGoCandidateIdentities.cmake:79-125](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/SymphonyGoCandidateIdentities.cmake#L79-L125).

Sources: [cmake/SymphonyGoCandidateIdentities.cmake:1-139](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/SymphonyGoCandidateIdentities.cmake#L1-L139)

---

## Uninstallers and Payload Finalization

Modules generate custom uninstall targets using templates like `cmake/uninstall.cmake.in` [modules/sqav-request-engine/CMakeLists.txt:88-89](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-request-engine/CMakeLists.txt#L88-L89). Uninstallers strictly remove files tracked by the install manifest, preserving foreign or user-owned state.

For native payloads requiring post-build transformation, `SYMPHONY_PACKAGE_FINALIZER` scripts (such as `FinalizeNativePayload.cmake`) run after loader-path edits and before receipt sealing. They strip executable/shared-library symbols and optionally apply cryptographic code-signing on macOS via `SYMPHONY_CODESIGN_IDENTITY` [cmake/PACKAGE-HANDOFF.md:17-37](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/PACKAGE-HANDOFF.md?plain=1#L17-L37).

Release candidates are assembled using `PrepareCandidate.cmake`, which packages the exact file closure into `candidate.tar` along with `candidate.json` inventories [cmake/PACKAGE-HANDOFF.md:38-51](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/PACKAGE-HANDOFF.md?plain=1#L38-L51). Candidates are signed using SSHSIG with namespace `symphony-release` via `SignCandidate.cmake` and independently verified using `VerifyCandidate.cmake` [cmake/PACKAGE-HANDOFF.md:52-74](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/PACKAGE-HANDOFF.md?plain=1#L52-L74).

Sources: [cmake/PACKAGE-HANDOFF.md:17-75](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/PACKAGE-HANDOFF.md?plain=1#L17-L75), [modules/sqav-request-engine/CMakeLists.txt:88-89](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-request-engine/CMakeLists.txt#L88-L89)
