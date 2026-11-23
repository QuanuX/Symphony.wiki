<!-- Generated from QuanuX/Symphony DeepWiki. Edit the source documentation for lasting changes. -->

# SOV Cloudflare Adapter

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/cloudflare-native.yml](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/cloudflare-native.yml)
- [knowledge/sov/cloudflare/I6-QUALIFICATION.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sov/cloudflare/I6-QUALIFICATION.md)
- [knowledge/sov/cloudflare/SPEC.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sov/cloudflare/SPEC.md)
- [knowledge/sov/cloudflare/VERIFICATION.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sov/cloudflare/VERIFICATION.md)
- [knowledge/sov/cloudflare/c0/README.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sov/cloudflare/c0/README.md)
- [knowledge/sov/cloudflare/c0/cf-package.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sov/cloudflare/c0/cf-package.json)
- [knowledge/sov/cloudflare/c0/cli-captures.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sov/cloudflare/c0/cli-captures.json)
- [knowledge/sov/cloudflare/c0/dependency-licenses.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sov/cloudflare/c0/dependency-licenses.json)
- [knowledge/sov/cloudflare/c0/manifest.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sov/cloudflare/c0/manifest.json)
- [knowledge/sov/cloudflare/c0/package-lock.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sov/cloudflare/c0/package-lock.json)
- [knowledge/sov/cloudflare/c0/retry-auth-delegation.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sov/cloudflare/c0/retry-auth-delegation.json)
- [modules/secure-identity-access-governance/SPEC.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/SPEC.md)
- [modules/sov-cloudflare-adapter/CMakeLists.txt](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/CMakeLists.txt)
- [modules/sov-cloudflare-adapter/INSTALL.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/INSTALL.md)
- [modules/sov-cloudflare-adapter/SPEC.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/SPEC.md)
- [modules/sov-cloudflare-adapter/src/adapter.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/src/adapter.cpp)
- [modules/sov-cloudflare-adapter/src/connector.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/src/connector.cpp)
- [modules/sov-cloudflare-adapter/src/execution.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/src/execution.cpp)
- [modules/sov-cloudflare-adapter/tests/connector.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/tests/connector.cpp)
- [modules/sov-cloudflare-adapter/tests/contract.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/tests/contract.cpp)
- [modules/sov-cloudflare-adapter/tests/execution_fixture.hpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/tests/execution_fixture.hpp)
- [modules/sov-cloudflare-adapter/tests/qualification.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/tests/qualification.cpp)
- [tests/cloudflare-release/README.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/cloudflare-release/README.md)
- [tests/cloudflare-release/gate.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/cloudflare-release/gate.go)
- [tests/cloudflare-release/gate_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/cloudflare-release/gate_test.go)
- [tests/cloudflare-release/support-matrix.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/cloudflare-release/support-matrix.json)

</details>



## Purpose and Scope

The `modules/sov-cloudflare-adapter` directory houses the C++26 sovereign vector (SOV) Cloudflare adapter engine (`symphony-sov-cloudflare-adapter`) [modules/sov-cloudflare-adapter/CMakeLists.txt:38-38](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/CMakeLists.txt#L38). This component provides an isolated, highly secure non-root process model, content-addressable storage (CAS) bundle management for Node/Cloudflare distributions, offline execution with restricted permissions, connector supervision via Unix domain sockets, and credentialed resource execution interfacing with the Secure Identity and Access Governance (SSIAG) private store [modules/sov-cloudflare-adapter/SPEC.md:7-37](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/SPEC.md?plain=1#L7-L37).

Sources: [modules/sov-cloudflare-adapter/CMakeLists.txt:38-38](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/CMakeLists.txt#L38), [modules/sov-cloudflare-adapter/SPEC.md:7-37](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/SPEC.md?plain=1#L7-L37)

---

## 1. C++ Adapter Process Model & Lifecycle

The adapter executes as a non-root user process model enforcing strict framing limits, explicit input validation, and exclusive store locking [modules/sov-cloudflare-adapter/src/adapter.cpp:107-122](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/src/adapter.cpp#L107-L122). The core request handling loop consumes bounded JSON payloads over standard input, verifying protocol headers (`symphony.sov.cloudflare-request.v1`), descriptor references, and installation receipts [modules/sov-cloudflare-adapter/src/adapter.cpp:94-102](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/src/adapter.cpp#L94-L102), [modules/sov-cloudflare-adapter/tests/contract.cpp:14-22](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/tests/contract.cpp#L14-L22).

Directory trees and file descriptors are subjected to rigorous permission checks (`::lstat`, UID verification, sticky bit checks on temp parents, and exclusive `::flock` locking) to prevent race conditions and privilege escalation [modules/sov-cloudflare-adapter/src/adapter.cpp:38-124](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/src/adapter.cpp#L38-L124).

```mermaid
graph TD
  subgraph "Natural Language Space"
    NL_Req["CLI / qxctl Request Dispatch"] --> NL_Proc["SOV Cloudflare Adapter Execution"]
  end
  subgraph "Code Entity Space"
    Main["symphony-sov-cloudflare-adapter\n(modules/sov-cloudflare-adapter/src/main.cpp:1-40)"] --> Store["cloudflare::Store\n(modules/sov-cloudflare-adapter/src/adapter.cpp:103-124)"]
    Store --> Lock["Exclusive Flock & Dir Check\n(modules/sov-cloudflare-adapter/src/adapter.cpp:38-48)"]
    Store --> Journal["Attempt Journaling\n(modules/sov-cloudflare-adapter/src/adapter.cpp:94-102)"]
  end
  NL_Req -.-> Main
  NL_Proc -.-> Store
```
*Diagram 1: Bridging natural language process initialization to underlying C++ store locking and journaling functions.*

Sources: [modules/sov-cloudflare-adapter/src/adapter.cpp:38-124](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/src/adapter.cpp#L38-L124), [modules/sov-cloudflare-adapter/tests/contract.cpp:14-22](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/tests/contract.cpp#L14-L22)

---

## 2. Resource Execution & Observation Model

Resource execution and offline inspection logic reside in `modules/sov-cloudflare-adapter/src/execution.cpp` [modules/sov-cloudflare-adapter/src/execution.cpp:1-159](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/src/execution.cpp#L1-L159). The adapter communicates with Node.js running under strict sandboxing flags (`--permission`, read-only access exclusively to the bundle and private working directory, network/write isolation) [modules/sov-cloudflare-adapter/SPEC.md:27-27](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/SPEC.md?plain=1#L27).

Key functions handle pagination (`observe`), parameter templating (`projection`), and journaling attempt validation (`journal_valid`) [modules/sov-cloudflare-adapter/src/execution.cpp:17-40](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/src/execution.cpp#L17-L40), [modules/sov-cloudflare-adapter/src/execution.cpp:114-159](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/src/execution.cpp#L114-L159).

```mermaid
graph TD
  subgraph "Natural Language Space"
    ExecReq["Resource Operation Request"] --> ObsLoop["Bounded Pagination & Observation"]
  end
  subgraph "Code Entity Space"
    ExecCpp["modules/sov-cloudflare-adapter/src/execution.cpp"] --> ObserveFn["cloudflare::observe\n(modules/sov-cloudflare-adapter/src/execution.cpp:114-159)"]
    ObserveFn --> ProjFn["cloudflare::projection\n(modules/sov-cloudflare-adapter/src/execution.cpp:41-79)"]
    ObserveFn --> JournalVal["cloudflare::journal_valid\n(modules/sov-cloudflare-adapter/src/execution.cpp:17-40)"]
  end
  ExecReq -.-> ExecCpp
  ObsLoop -.-> ObserveFn
```
*Diagram 2: Mapping observation workflows to execution C++ modules and validation functions.*

Sources: [modules/sov-cloudflare-adapter/src/execution.cpp:17-159](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/src/execution.cpp#L17-L159), [modules/sov-cloudflare-adapter/SPEC.md:27-27](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/SPEC.md?plain=1#L27)

---

## 3. Connector Supervision & Runtime State

Connector supervision is implemented in `modules/sov-cloudflare-adapter/src/connector.cpp` [modules/sov-cloudflare-adapter/src/connector.cpp:1-166](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/src/connector.cpp#L1-L166). It governs the lifecycle of background `cloudflared` instances via local Unix domain sockets, enforcing runtime state machine transitions (`prepared`, `admitted`, `dispatch_started`, `observed`, `settled`) [modules/sov-cloudflare-adapter/src/connector.cpp:9-64](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/src/connector.cpp#L9-L64), [modules/sov-cloudflare-adapter/src/connector.cpp:125-135](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/src/connector.cpp#L125-L135).

The supervisor relies on cryptographic verification of binary digests and durable startup refusals if preconditions fail [modules/sov-cloudflare-adapter/src/connector.cpp:23-28](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/src/connector.cpp#L23-L28), [modules/sov-cloudflare-adapter/src/connector.cpp:87-103](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/src/connector.cpp#L87-L103).

```mermaid
graph TD
  subgraph "Natural Language Space"
    ConnectorAdmin["Connector Admin Command"] --> Supervision["Process Supervision & Control"]
  end
  subgraph "Code Entity Space"
    ConnectorCpp["modules/sov-cloudflare-adapter/src/connector.cpp"] --> AdminFn["cloudflare::connector_admin\n(modules/sov-cloudflare-adapter/src/connector.cpp:136-166)"]
    AdminFn --> ControlFn["cloudflare::control\n(modules/sov-cloudflare-adapter/src/connector.cpp:45-64)"]
    AdminFn --> BarrierFn["cloudflare::connector_barrier\n(modules/sov-cloudflare-adapter/src/connector.cpp:125-135)"]
  end
  ConnectorAdmin -.-> ConnectorCpp
  Supervision -.-> AdminFn
```
*Diagram 3: Connector administration and supervision call paths.*

Sources: [modules/sov-cloudflare-adapter/src/connector.cpp:9-166](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/src/connector.cpp#L9-L166), [modules/sov-cloudflare-adapter/tests/connector.cpp:1-157](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/tests/connector.cpp#L1-L157)

---

## 4. Credential Sessions & SSIAG Integration

Credentialed operations utilize the Secure Identity and Access Governance (SSIAG) private store provider interface [modules/sov-cloudflare-adapter/SPEC.md:37-37](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/SPEC.md?plain=1#L37). The adapter interacts through secure Unix domain socket connections, submitting intents signed under `symphony.ssiag.cloudflare-use.v1` [modules/sov-cloudflare-adapter/tests/execution_fixture.hpp:63-75](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/tests/execution_fixture.hpp#L63-L75).

Credentials are bound strictly by purpose, target, generation, and expiry, ensuring zero ambient fallback and protecting sensitive access tokens from leakage into logs or administrative surfaces [modules/sov-cloudflare-adapter/SPEC.md:37-37](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/SPEC.md?plain=1#L37), [modules/secure-identity-access-governance/SPEC.md:41-41](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/SPEC.md?plain=1#L41).

| Protocol / Component | Target Surface | Enforcement Mechanism |
| :--- | :--- | :--- |
| `symphony.ssiag.cloudflare-use.v1` | Credential Admission | Unix socket peer authentication & process UID/GID matching [modules/sov-cloudflare-adapter/tests/execution_fixture.hpp:63-75](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/tests/execution_fixture.hpp#L63-L75), [modules/secure-identity-access-governance/SPEC.md:53-53](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/SPEC.md?plain=1#L53) |
| Private Store Vault | Credential Storage | `0600` file permissions, isolated vault directories [modules/sov-cloudflare-adapter/tests/execution_fixture.hpp:142-145](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/tests/execution_fixture.hpp#L142-L145) |
| Policy Pinning | Request Execution | Bounded use and cleanup with committed STAV audit references [modules/sov-cloudflare-adapter/SPEC.md:37-37](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/SPEC.md?plain=1#L37) |

Sources: [modules/sov-cloudflare-adapter/SPEC.md:37-37](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/SPEC.md?plain=1#L37), [modules/secure-identity-access-governance/SPEC.md:41-53](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/SPEC.md?plain=1#L41-L53), [modules/sov-cloudflare-adapter/tests/execution_fixture.hpp:63-145](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/tests/execution_fixture.hpp#L63-L145)

---

## 5. Bundle Content-Addressable Storage (CAS) & Toolchain Lifecycle

The adapter manages offline-prepared toolchain bundles containing verified Node.js distributions and script-disabled Cloudflare CLI packages [modules/sov-cloudflare-adapter/SPEC.md:17-21](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/SPEC.md?plain=1#L17-L21). 

The underlying tooling (`cloudflare-prepare_bundle`) inventories all constituent files, enforcing strict hashing (`n::hash`), regular file checks, mode verification, and absence of symlinks [modules/sov-cloudflare-adapter/SPEC.md:17-21](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/SPEC.md?plain=1#L17-L21), [modules/sov-cloudflare-adapter/CMakeLists.txt:40-44](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/CMakeLists.txt#L40-L44). Supported operations include:
- `install`: Publishes verified bundle copy unselected [modules/sov-cloudflare-adapter/SPEC.md:19-19](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/SPEC.md?plain=1#L19).
- `select`: Binds a retained exact installation [modules/sov-cloudflare-adapter/SPEC.md:19-19](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/SPEC.md?plain=1#L19).
- `update`: Imports and selects a new bundle while retaining historical versions [modules/sov-cloudflare-adapter/SPEC.md:19-19](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/SPEC.md?plain=1#L19).
- `rollback`: Reverts selection to a previously qualified installation [modules/sov-cloudflare-adapter/SPEC.md:19-19](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/SPEC.md?plain=1#L19).
- `remove`: Retires package files and leaves a tombstone, refusing to delete active selections [modules/sov-cloudflare-adapter/SPEC.md:19-21](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/SPEC.md?plain=1#L19-L21).

Sources: [modules/sov-cloudflare-adapter/SPEC.md:17-21](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/SPEC.md?plain=1#L17-L21), [modules/sov-cloudflare-adapter/CMakeLists.txt:40-44](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sov-cloudflare-adapter/CMakeLists.txt#L40-L44)

---

## 6. Verification Documentation and Release Gates

Local verification and qualification evidence are cataloged in `knowledge/sov/cloudflare/VERIFICATION.md` and executed via automated workflows [knowledge/sov/cloudflare/VERIFICATION.md:1-28](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sov/cloudflare/VERIFICATION.md?plain=1#L1-L28), [.github/workflows/cloudflare-native.yml:1-84](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/cloudflare-native.yml#L1-L84). 

The native build pipeline builds foundation vectors, the SSIAG private store provider, and the Cloudflare adapter across multiple operating systems (`ubuntu-24.04`, `ubuntu-24.04-arm`, `macos-15-intel`) using CMake [knowledge/sov/cloudflare/VERIFICATION.md:32-42](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sov/cloudflare/VERIFICATION.md?plain=1#L32-L42), [.github/workflows/cloudflare-native.yml:18-31](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/cloudflare-native.yml#L18-L31), [.github/workflows/cloudflare-native.yml:56-73](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/cloudflare-native.yml#L56-L73).

```mermaid
graph TD
  subgraph "CI Pipeline Workflow"
    Checkout[Actions Checkout] --> SetupGo[Setup Go Environment]
    SetupGo --> BuildKVE[Build Knowledge Vector Engine]
    BuildKVE --> BuildSSIAG[Build SSIAG Private Store]
    BuildSSIAG --> BuildAdapter[Build SOV Cloudflare Adapter]
    BuildAdapter --> RunTests[Execute ctest & go test Suite]
  end
```
*Diagram 4: CI Workflow execution sequence for the Cloudflare native adapter.*

Sources: [knowledge/sov/cloudflare/VERIFICATION.md:1-28](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sov/cloudflare/VERIFICATION.md?plain=1#L1-L28), [.github/workflows/cloudflare-native.yml:1-84](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/cloudflare-native.yml#L1-L84)
