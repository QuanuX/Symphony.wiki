<!-- Generated from QuanuX/Symphony DeepWiki. Edit the source documentation for lasting changes. -->

# Getting Started and First Run

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/FIRST-RUN.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/FIRST-RUN.md)
- [.github/ISSUE_TEMPLATE/bug.yml](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/ISSUE_TEMPLATE/bug.yml)
- [SECURITY.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/SECURITY.md)
- [cmake/MVP-DEPENDENCIES.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/MVP-DEPENDENCIES.md)
- [cmake/MVP-RELEASE-IDENTITIES.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/MVP-RELEASE-IDENTITIES.md)
- [cmake/mvp-go-owner-closure.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/mvp-go-owner-closure.json)
- [cmake/mvp-release-identities.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/mvp-release-identities.json)
- [go.work](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/go.work)
- [knowledge/LIFECYCLE.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/LIFECYCLE.md)
- [modules/knowledge-session-coordinator/INSTALL.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/knowledge-session-coordinator/INSTALL.md)
- [modules/sacv-engine/tests/fixtures/README.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sacv-engine/tests/fixtures/README.md)
- [modules/sacv-engine/tests/fixtures/mvp-example.openapi.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sacv-engine/tests/fixtures/mvp-example.openapi.json)
- [modules/sacv-engine/tests/sacv_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sacv-engine/tests/sacv_test.cpp)
- [modules/sqdv-delivery-cpp/INSTALL.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqdv-delivery-cpp/INSTALL.md)
- [modules/sqpv-local-store-cpp/INSTALL.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqpv-local-store-cpp/INSTALL.md)
- [modules/srrapiv-runtime-cpp/CMakeLists.txt](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/srrapiv-runtime-cpp/CMakeLists.txt)
- [modules/srrapiv-runtime-cpp/INSTALL.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/srrapiv-runtime-cpp/INSTALL.md)
- [tests/launch-acceptance/GO-CANDIDATE-CLOSURE.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/GO-CANDIDATE-CLOSURE.md)
- [tests/launch-acceptance/check-go-candidate-closure.sh](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/check-go-candidate-closure.sh)
- [tests/launch-acceptance/go-candidate-closure-main.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/go-candidate-closure-main.go)
- [tests/launch-acceptance/go-candidate-closure.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/go-candidate-closure.go)
- [tests/launch-acceptance/go-candidate-closure_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/go-candidate-closure_test.go)
- [tests/launch-operations/AUTHORIZATION.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-operations/AUTHORIZATION.md)
- [tests/launch-operations/RETENTION.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-operations/RETENTION.md)
- [tools/qxctl/README.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/README.md)
- [tools/qxctl/go.mod](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/go.mod)
- [tools/qxctl/go.sum](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/go.sum)
- [tools/qxctl/internal/knowledgeengine/srrapiv_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/srrapiv_test.go)
- [tools/qxctl/internal/knowledgelifecycle/executor.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgelifecycle/executor.go)

</details>



This page details the procedures, dependency topologies, workspace configurations, and security policies required to build, initialize, and execute QuanuX Symphony from source. It covers environment preparation, the multi-module Go workspace (`go.work`), CMake dependency resolution maps, and first-run validation flows.

---

### 1.2.1 Environment Prerequisites and Source Bootstrapping

Building Symphony requires an immutable source revision and a strict toolchain profile [.github/FIRST-RUN.md:1-3](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/FIRST-RUN.md?plain=1#L1-L3). Supported release profiles include macOS 15 ARM64, Ubuntu 24.04 (amd64/ARM64), and Ubuntu 26.04 (amd64) [.github/FIRST-RUN.md:3](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/FIRST-RUN.md?plain=1#L3). 

Required toolchain components:
- **Go Version:** Exactly Go `1.26.5`, specified in `tools/qxctl/go.mod` [.github/FIRST-RUN.md:5](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/FIRST-RUN.md?plain=1#L5).
- **CMake:** Version `3.31+` [.github/FIRST-RUN.md:5](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/FIRST-RUN.md?plain=1#L5).
- **Compiler:** C++26 compliant compiler (Xcode 26.3 Apple compiler on macOS, Clang 18 on Ubuntu 24.04, or Clang 21 on Ubuntu 26.04) [.github/FIRST-RUN.md:5](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/FIRST-RUN.md?plain=1#L5).
- **Build Utilities:** Git and platform-specific SDKs [.github/FIRST-RUN.md:5](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/FIRST-RUN.md?plain=1#L5).

To perform a bounded source run, bootstrap the administrative CLI (`qxctl`) outside the checkout directory [.github/FIRST-RUN.md:7-17](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/FIRST-RUN.md?plain=1#L7-L17):

```sh
repo=$(pwd -P)
work=$(mktemp -d "${TMPDIR:-/tmp}/symphony-first-run.XXXXXX")
umask 077
(cd tools/qxctl && GOWORK=off GOTOOLCHAIN=local GOENV=off \
  GOPROXY=https://proxy.golang.org GOSUMDB=sum.golang.org \
  go build -mod=readonly -trimpath -o "$work/qxctl" ./cmd/qxctl)
sh tests/launch-acceptance/source-smoke.sh "$work/qxctl" "$repo" "$work/evidence"
```

```mermaid
graph TD
    A["UserWorkspace"] -->|CreatesPrivateDir| B["mktempDir"]
    B -->|InvokesGoBuild| C["tools/qxctl/cmd/qxctl"]
    C -->|CompilesBinary| D["qxctlExecutable"]
    D -->|ExecutesSmokeScript| E["tests/launch-acceptance/source-smoke.sh"]
    E -->|ValidatesIdentity| F["EvidenceDirectory"]

    classDef default fill:#fff,stroke:#333,stroke-width:2px;
```
*Figure 1.2.1: Source Bootstrapping and Smoke Verification Flow linking natural language execution steps to codebase shell scripts and entry points.*

Sources: [.github/FIRST-RUN.md:1-31](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/FIRST-RUN.md?plain=1#L1-L31), [tools/qxctl/go.mod:1-15](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/go.mod#L1-L15)

---

### 1.2.2 CMake Dependency Map and Component Projections

Symphony uses a centralized component catalog defined in `cmake/mvp-dependencies.json` and summarized in `cmake/MVP-DEPENDENCIES.md` [cmake/MVP-DEPENDENCIES.md:1-3](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/MVP-DEPENDENCIES.md?plain=1#L1-L3). The projection maps 70 current component roots, comprising 59 modules, 4 libraries, and 7 tools [cmake/MVP-DEPENDENCIES.md:3](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/MVP-DEPENDENCIES.md?plain=1#L3). 

The build infrastructure enforces explicit version pinning across native packages:
- **CMake Project Versions:** Determine SDK interface contracts and build-time configurations [cmake/MVP-DEPENDENCIES.md:7](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/MVP-DEPENDENCIES.md?plain=1#L7).
- **Receipt Package Releases:** Track installable artifact sets [cmake/MVP-DEPENDENCIES.md:7](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/MVP-DEPENDENCIES.md?plain=1#L7).
- **Owner Interfaces:** Define runtime behavioral admission [cmake/MVP-DEPENDENCIES.md:7](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/MVP-DEPENDENCIES.md?plain=1#L7).

```mermaid
graph TD
    subgraph "CMake Build Engine"
        A["cmake/mvp-dependencies.json"] -->|ResolvesCatalog| B["CMakeLists.txt"]
        B -->|EnforcesPins| C["SymphonyKnowledgeVectorEngine"]
        B -->|BuildsRoots| D["NativeComponentRoots"]
    end
    subgraph "Go Workspace Engine"
        E["go.work"] -->|BindsModules| F["libraries/stav-protocol-go"]
        E -->|BindsModules| G["modules/stav-append-authority"]
        E -->|BindsModules| H["tools/qxctl"]
    end

    classDef default fill:#fff,stroke:#333,stroke-width:2px;
```
*Figure 1.2.2: Dependency Resolution Map bridging the CMake native package graph (`cmake/mvp-dependencies.json`) and the Go multi-module workspace (`go.work`).*

Sources: [cmake/MVP-DEPENDENCIES.md:1-12](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/MVP-DEPENDENCIES.md?plain=1#L1-L12), [cmake/mvp-dependencies.json:1-20](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/mvp-dependencies.json#L1-L20)

---

### 1.2.3 Go Multi-Module Workspace (`go.work`)

Go modules within the repository are unified via a workspace file (`go.work`) located at the source root [go.work:1-13](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/go.work#L1-L13). This workspace binds libraries, modules, and administrative tools together for local development and deterministic dependency closure.

The `go.work` configuration explicitly declares the active workspace paths:
- `libraries/sbv-go` [go.work:4](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/go.work#L4)
- `libraries/stav-protocol-go` [go.work:5](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/go.work#L5)
- `modules/accordare-stav-producer` [go.work:6](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/go.work#L6)
- `modules/secure-identity-access-governance` [go.work:7](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/go.work#L7)
- `modules/stav-append-authority` [go.work:8](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/go.work#L8)
- `tools/qxctl` [go.work:9](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/go.work#L9)
- `tools/sov-ssh-adapter` [go.work:10](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/go.work#L10)
- `tools/sov-stdio-adapter` [go.work:11](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/go.work#L11)
- `tools/sov-transport-profile-admin` [go.work:12](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/go.work#L12)

Local replacements map exact local source trees to module dependencies, ensuring atomic multi-module updates without requiring immediate public registry publication [go.work:15-21](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/go.work#L15-L21).

Sources: [go.work:1-21](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/go.work#L1-L21), [tools/qxctl/go.mod:1-15](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/go.mod#L1-L15)

---

### 1.2.4 First-Run Execution Flows and Smoke Validation

Once `qxctl` is compiled, running the smoke test suite executes non-destructive verification checks:
1. **Executable Identity Verification:** Asserts that `qxctl --version` responds with the development identity `0.1.0-dev` [.github/FIRST-RUN.md:19](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/FIRST-RUN.md?plain=1#L19).
2. **Repository Invariant Inspection:** Reads the invariant registry without requiring pre-installed native engines [.github/FIRST-RUN.md:19](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/FIRST-RUN.md?plain=1#L19).
3. **Refusal Enforcement:** Verifies that operations against missing repositories fail cleanly [.github/FIRST-RUN.md:19](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/FIRST-RUN.md?plain=1#L19).

For deeper native foundation runs, administrators follow the bootstrap recipes in `tests/mvp-dependencies/README.md` to deploy the quantitative DAG [.github/FIRST-RUN.md:21](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/FIRST-RUN.md?plain=1#L21).

Sources: [.github/FIRST-RUN.md:19-22](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/FIRST-RUN.md?plain=1#L19-L22), [tools/qxctl/README.md:38-51](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/README.md?plain=1#L38-L51)

---

### 1.2.5 Upgrade, Rollback, and Security Policy

#### Upgrade and Rollback
- **Prefix Isolation:** Maintain old and new versions in separate private prefixes until verification completes [.github/FIRST-RUN.md:25](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/FIRST-RUN.md?plain=1#L25).
- **Receipt Preservation:** Never overwrite an immutable same-version receipt [.github/FIRST-RUN.md:25](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/FIRST-RUN.md?plain=1#L25). Always save generated uninstallers and identity sidecars [.github/FIRST-RUN.md:25](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/FIRST-RUN.md?plain=1#L25).
- **Rollback Execution:** Select the previous verified executable or prefix explicitly. Rollback does not automatically downgrade retained data stores; verify owner retained-version admissions first [.github/FIRST-RUN.md:27](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/FIRST-RUN.md?plain=1#L27).

#### Security Policy
Vulnerabilities, credentials, account identifiers, or exploit details must never be posted in public issues [SECURITY.md:3](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/SECURITY.md?plain=1#L3). Security reports must be submitted privately via `support.quanux.org` [SECURITY.md:3](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/SECURITY.md?plain=1#L3).

Sources: [.github/FIRST-RUN.md:23-31](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/FIRST-RUN.md?plain=1#L23-L31), [SECURITY.md:1-3](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/SECURITY.md?plain=1#L1-L3)
