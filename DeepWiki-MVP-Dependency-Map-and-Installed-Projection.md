<!-- Generated from QuanuX/Symphony DeepWiki. Edit the source documentation for lasting changes. -->

# MVP Dependency Map and Installed Projection

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/duckdb-connectors.yml](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/duckdb-connectors.yml)
- [.github/workflows/qxctl-standalone.yml](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/qxctl-standalone.yml)
- [.github/workflows/release-qualification.yml](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/release-qualification.yml)
- [cmake/MVP-DEPENDENCIES.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/MVP-DEPENDENCIES.md)
- [cmake/MVP-RELEASE-IDENTITIES.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/MVP-RELEASE-IDENTITIES.md)
- [cmake/mvp-dependencies.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/mvp-dependencies.json)
- [cmake/mvp-go-owner-closure.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/mvp-go-owner-closure.json)
- [cmake/mvp-release-identities.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/mvp-release-identities.json)
- [go.work](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/go.work)
- [knowledge/LIFECYCLE.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/LIFECYCLE.md)
- [modules/sbv-engine/src/wide_rational.hpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/src/wide_rational.hpp)
- [modules/sbv-engine/tests/queue_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/queue_test.cpp)
- [modules/srrapiv-runtime-cpp/CMakeLists.txt](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/srrapiv-runtime-cpp/CMakeLists.txt)
- [modules/srrapiv-runtime-cpp/INSTALL.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/srrapiv-runtime-cpp/INSTALL.md)
- [tests/launch-acceptance/DELIVERY-ACCEPTANCE.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/DELIVERY-ACCEPTANCE.md)
- [tests/launch-acceptance/DELIVERY-SET.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/DELIVERY-SET.md)
- [tests/launch-acceptance/GO-CANDIDATE-CLOSURE.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/GO-CANDIDATE-CLOSURE.md)
- [tests/launch-acceptance/acceptance-gates.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/acceptance-gates.go)
- [tests/launch-acceptance/check-go-candidate-closure.sh](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/check-go-candidate-closure.sh)
- [tests/launch-acceptance/delivery-acceptance_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/delivery-acceptance_test.go)
- [tests/launch-acceptance/delivery-set.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/delivery-set.go)
- [tests/launch-acceptance/delivery-set_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/delivery-set_test.go)
- [tests/launch-acceptance/go-candidate-closure-main.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/go-candidate-closure-main.go)
- [tests/launch-acceptance/go-candidate-closure.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/go-candidate-closure.go)
- [tests/launch-acceptance/go-candidate-closure_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/go-candidate-closure_test.go)
- [tests/mvp-dependencies/README.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/mvp-dependencies/README.md)
- [tests/mvp-dependencies/driver.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/mvp-dependencies/driver.cmake)
- [tests/mvp-dependencies/proof-regressions.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/mvp-dependencies/proof-regressions.cmake)
- [tests/mvp-dependencies/prove-imports.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/mvp-dependencies/prove-imports.cmake)
- [tests/mvp-dependencies/verify-loader.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/mvp-dependencies/verify-loader.cmake)
- [tests/package-release/run.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/package-release/run.cmake)
- [tests/release-qualification/native.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/native.cmake)
- [tests/release-qualification/require-go-toolchain.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/require-go-toolchain.cmake)
- [tools/qxctl/README.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/README.md)
- [tools/qxctl/go.mod](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/go.mod)
- [tools/qxctl/go.sum](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/go.sum)
- [tools/qxctl/internal/knowledgeengine/srrapiv_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/srrapiv_test.go)
- [tools/qxctl/internal/knowledgelifecycle/executor.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgelifecycle/executor.go)

</details>



### Purpose and Scope
This document details the mechanics of the QuanuX Symphony Minimum Viable Product (MVP) dependency catalog (`cmake/mvp-dependencies.json`), its qualification groups, the verification and driver scripts located in `tests/mvp-dependencies`, and the multi-module Go workspace owner closure defined in `go.work`. This infrastructure ensures deterministic build ordering, strict package boundaries, and reproducible native/Go integration across supported target platforms.

Sources: [`cmake/mvp-dependencies.json:1-25`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/mvp-dependencies.json#L1-L25), [`tests/mvp-dependencies/README.md:1-12`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/mvp-dependencies/README.md?plain=1#L1-L12), [`go.work:1-13`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/go.work#L1-L13)

---

## 1. The `cmake/mvp-dependencies.json` Component Catalog

The component catalog at `cmake/mvp-dependencies.json` acts as the single source of truth for the repository's build layout, module dispositions, and expected baseline commitments [cmake/mvp-dependencies.json:1-25](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/mvp-dependencies.json#L1-L25). It catalogs 73 component roots, breaking them down into modules, libraries, and tools, while tracking their structural dispositions (`native_cmake_root`, `go_module`, or proposal-only states).

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        CatalogBaseline["Catalog Baseline and Scope"]
        NativeComponent["Native Component Root"]
        GoModuleComponent["Go Module Root"]
    end
    subgraph "CodeEntitySpace"
        JSONCatalog["cmake/mvp-dependencies.json"]
        CMakeRoot["modules/sbv-engine/CMakeLists.txt"]
        GoModRoot["modules/secure-identity-access-governance/go.mod"]
    end
    CatalogBaseline --> JSONCatalog
    NativeComponent --> CMakeRoot
    GoModuleComponent --> GoModRoot
```
*Diagram 1: Mapping natural language catalog concepts to code entities within the build repository.*

Sources: [`cmake/mvp-dependencies.json:1-38`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/mvp-dependencies.json#L1-L38), [`tests/mvp-dependencies/README.md:1-11`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/mvp-dependencies/README.md?plain=1#L1-L11)

---

## 2. Qualification Groups and Test Drivers

The validation infrastructure uses group-based qualification scripts to isolate build concerns into logical verticals (`bootstrap`, `knowledge`, `cloud`, `quantitative`, `duckdb`, and `build_support`) [tests/mvp-dependencies/README.md:1-24](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/mvp-dependencies/README.md?plain=1#L1-L24). The verification script `tests/mvp-dependencies/verify.cmake` checks version alignment, literal CMake project versions, Go toolchain bindings, and source schema IDs [tests/mvp-dependencies/README.md:1-11](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/mvp-dependencies/README.md?plain=1#L1-L11).

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        VerificationScript["Dependency Verification Engine"]
        GroupDriver["Native Group Qualification Driver"]
        LoaderVerification["Loader Trace and RPATH Check"]
    end
    subgraph "CodeEntitySpace"
        VerifyScriptCode["tests/mvp-dependencies/verify.cmake"]
        RunScriptCode["tests/mvp-dependencies/run.sh"]
        LoaderVerifyCode["tests/mvp-dependencies/verify-loader.cmake"]
    end
    VerificationScript --> VerifyScriptCode
    GroupDriver --> RunScriptCode
    LoaderVerification --> LoaderVerifyCode
```
*Diagram 2: Bridging test drivers and qualification processes to their corresponding implementation scripts.*

The driver (`tests/mvp-dependencies/run.sh`) configures each component using Release optimization, position-independent code (PIC), disabled package registries, and exact installed-dependency prefix paths [tests/mvp-dependencies/README.md:20-27](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/mvp-dependencies/README.md?plain=1#L20-L27). Following installation, `tests/mvp-dependencies/verify-loader.cmake` executes loader traces (`LD_TRACE_LOADED_OBJECTS` or `DYLD_PRINT_LIBRARIES`) to guarantee that external libraries (such as `curl` and `zstd`) resolve strictly from the isolated prefix rather than ambient system paths [tests/mvp-dependencies/README.md:25-28](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/mvp-dependencies/README.md?plain=1#L25-L28).

Sources: [`tests/mvp-dependencies/README.md:1-30`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/mvp-dependencies/README.md?plain=1#L1-L30), [`tests/release-qualification/native.cmake:1-34`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/native.cmake#L1-L34), [/.github/workflows/release-qualification.yml:57-80](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/release-qualification.yml#L57-L80)

---

## 3. Go Workspaces and Owner Closure (`go.work`)

The Go modules within the repository operate inside a unified multi-module workspace managed by `go.work` [go.work:1-13](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/go.work#L1-L13). This workspace binds core libraries (`sbv-go`, `stav-protocol-go`) and runtime producers/consumers (`accordare-stav-producer`, `secure-identity-access-governance`, `stav-append-authority`, `qxctl`, and the `sov-*` adapters) [go.work:3-13](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/go.work#L3-L13).

```go
go 1.26.5

use (
	./libraries/sbv-go
	./libraries/stav-protocol-go
	./modules/accordare-stav-producer
	./modules/secure-identity-access-governance
	./modules/stav-append-authority
	./tools/qxctl
	./tools/sov-ssh-adapter
	./tools/sov-stdio-adapter
	./tools/sov-transport-profile-admin
)

replace (
	github.com/QuanuX/Symphony/libraries/stav-protocol-go v0.2.0 => ./libraries/stav-protocol-go
	github.com/QuanuX/Symphony/modules/stav-append-authority v0.2.1 => ./modules/stav-append-authority
	github.com/QuanuX/Symphony/tools/sov-ssh-adapter v0.1.0-dev => ./tools/sov-ssh-adapter
)
```

The `go.mod` files of individual tools, such as `tools/qxctl/go.mod`, reference these internal modules under explicit versions [tools/qxctl/go.mod:1-15](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/go.mod#L1-L15). The CI pipelines enforce candidate closure by checking that local module versions and checksums match the checked-in owner closures [/.github/workflows/release-qualification.yml:101-118](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/release-qualification.yml#L101-L118).

Sources: [`go.work:1-22`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/go.work#L1-L21), [`tools/qxctl/go.mod:1-15`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/go.mod#L1-L15), [/.github/workflows/release-qualification.yml:101-118](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/release-qualification.yml#L101-L118)
