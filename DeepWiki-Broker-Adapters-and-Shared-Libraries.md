<!-- Generated from QuanuX/Symphony DeepWiki. Edit the source documentation for lasting changes. -->

# Broker Adapters and Shared Libraries

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [libraries/knowledge-vector-engine-cpp/tests/native_process_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/libraries/knowledge-vector-engine-cpp/tests/native_process_test.cpp)
- [libraries/knowledge-vector-engine-cpp/tests/support/native_test.hpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/libraries/knowledge-vector-engine-cpp/tests/support/native_test.hpp)
- [modules/scabv-ibkr-client-portal-cpp/CMakeLists.txt](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/scabv-ibkr-client-portal-cpp/CMakeLists.txt)
- [modules/scabv-ibkr-client-portal-cpp/FEATURES.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/scabv-ibkr-client-portal-cpp/FEATURES.md)
- [modules/scabv-ibkr-client-portal-cpp/INSTALL.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/scabv-ibkr-client-portal-cpp/INSTALL.md)
- [modules/scabv-ibkr-client-portal-cpp/MANIFEST.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/scabv-ibkr-client-portal-cpp/MANIFEST.md)
- [modules/scabv-ibkr-client-portal-cpp/SPEC.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/scabv-ibkr-client-portal-cpp/SPEC.md)
- [modules/scabv-ibkr-client-portal-cpp/include/symphony/scabv/client_portal.hpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/scabv-ibkr-client-portal-cpp/include/symphony/scabv/client_portal.hpp)
- [modules/scabv-ibkr-client-portal-cpp/src/session.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/scabv-ibkr-client-portal-cpp/src/session.cpp)
- [modules/scabv-ibkr-client-portal-cpp/tests/sdk-consumer/main.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/scabv-ibkr-client-portal-cpp/tests/sdk-consumer/main.cpp)
- [modules/scabv-ibkr-client-portal-cpp/tests/session.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/scabv-ibkr-client-portal-cpp/tests/session.cpp)
- [modules/scabv-ibkr-tws-cpp/CMakeLists.txt](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/scabv-ibkr-tws-cpp/CMakeLists.txt)
- [modules/scabv-ibkr-tws-cpp/FEATURES.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/scabv-ibkr-tws-cpp/FEATURES.md)
- [modules/secure-identity-access-governance/FEATURES.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/FEATURES.md)
- [modules/sqav-databento-reference-cpp/FEATURES.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-databento-reference-cpp/FEATURES.md)
- [modules/sqav-fred-cpp/FEATURES.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-fred-cpp/FEATURES.md)
- [tests/external-engine/CMakeLists.txt](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/external-engine/CMakeLists.txt)
- [tests/external-engine/README.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/external-engine/README.md)
- [tests/external-engine/calculation.hpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/external-engine/calculation.hpp)
- [tests/external-engine/engine.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/external-engine/engine.cpp)
- [tests/external-engine/fixture.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/external-engine/fixture.cpp)
- [tests/external-engine/fixtures/ATTRIBUTION.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/external-engine/fixtures/ATTRIBUTION.md)
- [tests/external-engine/fixtures/LICENSE.Apache-2.0](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/external-engine/fixtures/LICENSE.Apache-2.0)

</details>



## Purpose and Scope

Section 6.5 details the integration layer for external broker platforms and the shared C++ libraries powering Symphony's native vector engines. This scope encompasses the Interactive Brokers (IBKR) Client Portal REST adapter (`scabv-ibkr-client-portal-cpp`) and the Trader Workstation (TWS) C++ SDK adapter (`scabv-ibkr-tws-cpp`), alongside foundational shared libraries including `knowledge-vector-engine-cpp`, `native-source-support-cpp`, `maestro`, and `authoring-cpp`. These modules enforce strict read-only guarantees, explicit request pacing, thread-safe session serialization, and deterministic process isolation.

Sources: [`modules/scabv-ibkr-client-portal-cpp/FEATURES.md:1-72`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/scabv-ibkr-client-portal-cpp/FEATURES.md?plain=1#L1-L72), [`modules/scabv-ibkr-tws-cpp/FEATURES.md:1-71`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/scabv-ibkr-tws-cpp/FEATURES.md?plain=1#L1-L71)

---

## 1. IBKR Client Portal Read Adapter (`scabv-ibkr-client-portal-cpp`)

The Client Portal adapter interfaces with an already authenticated local IBKR Web API Gateway over HTTPS. It enforces strict separation between host-managed sessions and stateless data planes.

### Core Classes and Data Structures

*   `Binding`: Represents an immutable verified link between an authorized local Gateway endpoint, a specific account identifier (e.g., `U_TEST`), and a private scope reference `[modules/scabv-ibkr-client-portal-cpp/include/symphony/scabv/client_portal.hpp:14-29]`.
*   `Plan`: Construct deterministic read plans for portfolio positions and historical market bars `[modules/scabv-ibkr-client-portal-cpp/include/symphony/scabv/client_portal.hpp:36-52]`.
*   `Page`: Encapsulates raw pagination payloads without binary-float reserialization, retaining exact original JSON bytes, and providing ingestion hooks into `sqav` capture workflows `[modules/scabv-ibkr-client-portal-cpp/include/symphony/scabv/client_portal.hpp:53-69]`.
*   `GatewayTransport` / `HttpsGatewayTransport`: Abstract and concrete transport layers handling secure HTTPS exchanges via `source::fetch` with zero cookie persistence, ambient credential caching, or redirect following `[modules/scabv-ibkr-client-portal-cpp/include/symphony/scabv/client_portal.hpp:73-86]`.
*   `Session`: Manages host-owned session lifecycles, enforcing a strict 5-second pacing cooldown between account discovery requests and validating authentication state `[modules/scabv-ibkr-client-portal-cpp/include/symphony/scabv/client_portal.hpp:96-118]`.

### Session Data Flow and Pacing Control

Before executing any data retrieval, `Session` performs a read-only authentication check against `POST /v1/api/iserver/auth/status` followed by account discovery via `GET /v1/api/portfolio/accounts` `[modules/scabv-ibkr-client-portal-cpp/src/session.cpp:78-130]`. 

```mermaid
sequenceDiagram
    participant Host as "HostApplication"
    participant Sess as "symphony::scabv::client_portal::Session"
    participant Trans as "symphony::scabv::client_portal::HttpsGatewayTransport"
    participant GW as "IBKR Gateway"

    Host->>Sess: "Session::open(config, transport, stop, out)"
    Sess->>Trans: "perform(POST /v1/api/iserver/auth/status)"
    Trans->>GW: "HTTP POST /v1/api/iserver/auth/status"
    GW-->>Trans: "JSON Auth Status"
    Trans-->>Sess: "HttpResponse (authenticated: true)"
    Sess->>Trans: "perform(GET /v1/api/portfolio/accounts)"
    Trans->>GW: "HTTP GET /v1/api/portfolio/accounts"
    GW-->>Trans: "Account List JSON"
    Trans-->>Sess: "HttpResponse"
    Sess->>Sess: "Binding::admit(...) & Set 5s cooldown"
    Sess-->>Host: "Status::ok (Session ready)"
    
    Host->>Sess: "positions(page=0, stop, outPage)"
    Sess->>Sess: "admit() checks cooldown & expiry"
    Sess->>Trans: "perform(GET /portfolio/{account}/positions/0)"
    Trans->>GW: "HTTP GET positions"
    GW-->>Trans: "Position Page JSON"
    Trans-->>Sess: "HttpResponse"
    Sess->>Sess: "Page::admit()"
    Sess-->>Host: "Status::ok (Page populated)"
```

Sources: [`modules/scabv-ibkr-client-portal-cpp/include/symphony/scabv/client_portal.hpp:1-130`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/scabv-ibkr-client-portal-cpp/include/symphony/scabv/client_portal.hpp#L1-L130), [`modules/scabv-ibkr-client-portal-cpp/src/session.cpp:1-175`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/scabv-ibkr-client-portal-cpp/src/session.cpp#L1-L175)

---

## 2. IBKR TWS Stable Read Adapter (`scabv-ibkr-tws-cpp`)

The TWS adapter (`scabv-ibkr-client-portal-cpp` counterpart for TWS) targets the stable external Interactive Brokers C++ SDK (specifically tested against SDK version 10.45). 

### Implementation Boundaries and Safety

*   **Typed External-SDK Template**: `Sdk1045Driver` instantiates against authorized `EClient`, `Contract`, and `TagValueListSPtr` types without bundling or distributing proprietary IBKR code `[modules/scabv-ibkr-tws-cpp/FEATURES.md:31]`.
*   **Restricted Operations**: The adapter exclusively executes `reqPositionsMulti`/`cancelPositionsMulti` and `reqHistoricalData`/`cancelHistoricalData` with fixed parameters (`TRADES`, `useRTH=1`, `formatDate=2`, `keepUpToDate=false`) `[modules/scabv-ibkr-tws-cpp/FEATURES.md:31]`.
*   **Thread Safety and Callbacks**: A host-level `Session` coordinator manages exclusive client-ID ownership, positive signed 32-bit read ID allocation, and Mutex serialization over concurrent callback arrivals. The loopback driver runs synchronously via a caller-driven poll loop with zero hidden background threads `[modules/scabv-ibkr-tws-cpp/FEATURES.md:31]`.

Sources: [`modules/scabv-ibkr-tws-cpp/FEATURES.md:1-71`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/scabv-ibkr-tws-cpp/FEATURES.md?plain=1#L1-L71)

---

## 3. Shared Foundation and Vector Libraries

Symphony's native engines rely on core shared libraries for serialization, process management, and cryptographic validation.

### Native Process Support (`native_test.hpp` & `native_process_test.cpp`)

To guarantee deterministic test execution and secure subprocess invocation, the foundational C++ testing and runtime support library implements rigorous process boundary controls:
*   **Descriptor Sanitization**: Automatically iterates through open file descriptors (`/dev/fd` or `/proc/self/fd`) during fork-exec transitions to prevent leakage of unrelated parent file descriptors `[libraries/knowledge-vector-engine-cpp/tests/support/native_test.hpp:97-135]`.
*   **Process Group Isolation**: Ensures child processes enter their own isolated process groups (`::getpgrp() == ::getpid()`) to facilitate reliable cleanup and signal propagation (`::kill(-child, SIGKILL)`) `[libraries/knowledge-vector-engine-cpp/tests/native_process_test.cpp:13-22]`, `[libraries/knowledge-vector-engine-cpp/tests/support/native_test.hpp:136-145]`.
*   **Cryptographic Sealing**: Leverages tagged SHA-256 digests (`symphony::knowledge::engine::tagged_sha256`) via `native_test::seal()` to ensure structural immutability of configuration and result payloads `[libraries/knowledge-vector-engine-cpp/tests/support/native_test.hpp:44-51]`.

```mermaid
graph TD
    subgraph NaturalLanguageSpace["Natural Language Space"]
        A["Subprocess Isolation & Sandbox"]
        B["Cryptographic Result Sealing"]
        C["API Gateway Session Manager"]
    end

    subgraph CodeEntitySpace["Code Entity Space"]
        D["native_test::run() <br/> libraries/knowledge-vector-engine-cpp/tests/support/native_test.hpp"]
        E["native_test::close_process_descriptors() <br/> libraries/knowledge-vector-engine-cpp/tests/support/native_test.hpp"]
        F["native_test::seal() <br/> libraries/knowledge-vector-engine-cpp/tests/support/native_test.hpp"]
        G["symphony::scabv::client_portal::Session <br/> modules/scabv-ibkr-client-portal-cpp/include/symphony/scabv/client_portal.hpp"]
        H["symphony::scabv::client_portal::HttpsGatewayTransport <br/> modules/scabv-ibkr-client-portal-cpp/include/symphony/scabv/client_portal.hpp"]
    end

    A ==> D
    A ==> E
    B ==> F
    C ==> G
    C ==> H
```

Sources: [`libraries/knowledge-vector-engine-cpp/tests/native_process_test.cpp:1-71`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/libraries/knowledge-vector-engine-cpp/tests/native_process_test.cpp#L1-L71), [`libraries/knowledge-vector-engine-cpp/tests/support/native_test.hpp:44-150`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/libraries/knowledge-vector-engine-cpp/tests/support/native_test.hpp#L44-L150)

---

## 4. Module Dependency and Export Matrix

| Module / Library | C++ Standard | Key Dependencies | Primary Export Targets |
| :--- | :--- | :--- | :--- |
| `scabv-ibkr-client-portal-cpp` | C++26 | `native-source-support-cpp`, `sqav-capture-cpp` | `Symphony::ScabvIbkrClientPortal` |
| `scabv-ibkr-tws-cpp` | C++26 | `native-source-support-cpp`, `sqav-capture-cpp` | `Symphony::ScabvIbkrTws` |
| `knowledge-vector-engine-cpp` | C++26 | Standard Library, nlohmann/json | `Symphony::KnowledgeVectorEngine` |

Sources: [`modules/scabv-ibkr-client-portal-cpp/INSTALL.md:1-16`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/scabv-ibkr-client-portal-cpp/INSTALL.md?plain=1#L1-L16), [`modules/scabv-ibkr-tws-cpp/FEATURES.md:31-41`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/scabv-ibkr-tws-cpp/FEATURES.md?plain=1#L31-L41)
