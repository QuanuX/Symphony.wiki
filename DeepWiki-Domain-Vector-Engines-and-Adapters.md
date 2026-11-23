<!-- Generated from QuanuX/Symphony DeepWiki. Edit the source documentation for lasting changes. -->

# Domain Vector Engines and Adapters

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [knowledge/snv/VALIDATION.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/snv/VALIDATION.md)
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
- [modules/snv-local-observer/INSTALL.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/snv-local-observer/INSTALL.md)
- [tests/snv-qualification/README.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/snv-qualification/README.md)
- [tests/snv-qualification/qualification.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/snv-qualification/qualification.go)
- [tests/snv-qualification/qualification_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/snv-qualification/qualification_test.go)
- [tests/snv-qualification/qualify.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/snv-qualification/qualify.cmake)
- [tests/snv-qualification/run.sh](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/snv-qualification/run.sh)
- [tests/snv-qualification/sdk-consumer/CMakeLists.txt](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/snv-qualification/sdk-consumer/CMakeLists.txt)
- [tests/snv-qualification/sdk-consumer/consumer.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/snv-qualification/sdk-consumer/consumer.cpp)

</details>



## Purpose and Scope

This section provides a high-level overview of QuanuX Symphony's native vector engines and domain-specific adapters. These modules handle quantitative data ingestion (SQV), hardware and source knowledge graphs (SHV/SCV), node observers and state engines (SNV), cloud deployment and supervision (SOV), and broker integration adapters (SCABV). 

As a PARENT page, this document summarizes the architectural scope and relationships of these engines. For detailed implementation mechanics, build receipts, and verification harnesses, follow the links to each child page below.

---

## 6.1. SQV: Quantitative Data Vectors

The Quantitative Data Vector (SQV) family manages structured financial time series, alternative datasets, and data capture pipelines. It spans raw ingestion captures (`sqav`), structural metadata definitions (`sqmv`), stream flows (`sqfv`), format conversions (`sqtv`), verifiable delivery mechanisms (`sqdv`), and persistent storage inspection (`sqpv`). These engines support robust research pipelines by enforcing immutable captures and schema validations on Databento, FRED, and news feeds.

For detailed architecture, capture workflows, and research pipeline test suites, see [SQV: Quantitative Data Vectors](https://github.com/QuanuX/Symphony/wiki/DeepWiki-SQV-Quantitative-Data-Vectors).

Sources:
- [`modules/scabv-ibkr-client-portal-cpp/include/symphony/scabv/client_portal.hpp:1-130`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/scabv-ibkr-client-portal-cpp/include/symphony/scabv/client_portal.hpp#L1-L130) ()

---

## 6.2. SHV and SCV: Hardware and Source Knowledge Graphs

The Hardware Knowledge Vector (SHV) and Source Knowledge Vector (SCV) families model the physical deployment topology, hardware profiles, partition strategies, and software sources of a Symphony installation. The `shv-engine` family processes structural partitioning, publication graphs, and PDF documentation adapters, while `scv-engine` connects graph data to DuckDB connectors for structured querying and interface code generation.

For detailed profiles, graph topologies, and DuckDB schema definitions, see [SHV and SCV: Hardware and Source Knowledge Graphs](https://github.com/QuanuX/Symphony/wiki/DeepWiki-SHV-and-SCV-Hardware-and-Source-Knowledge-Graphs).

Sources:
- [`knowledge/snv/VALIDATION.md:1-50`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/snv/VALIDATION.md?plain=1#L1-L50) ()

---

## 6.3. SNV Node Engines and Observers

The Node Vector (SNV) architecture provides modular verification of physical node identities, resource inventories, cluster memberships, and local system metrics. The ecosystem comprises specialized semantic engines (`sniv-engine`, `snrv-engine`, `sciv-engine`, `scnv-engine`), a parent aggregator (`snv-engine`), a local system telemetry observer (`snv-local-observer`), and a neutral support library (`snv-common-cpp`) [knowledge/snv/VALIDATION.md:7-14](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/snv/VALIDATION.md?plain=1#L7-L14).

### SNV Architecture and Code Entity Mapping

The following diagram bridges natural language node-governance concepts to their corresponding C++ class namespaces, binaries, and verification routines within the codebase:

```mermaid
graph TD
    sub5["Natural Language Space"]
    sub6["Code Entity Space"]

    sub5 -->|Physical Node Identity| N1["sniv-engine"]
    sub5 -->|Resource Inventory| N2["snrv-engine"]
    sub5 -->|Fabric Connectivity| N3["sciv-engine"]
    sub5 -->|Name Association| N4["scnv-engine"]
    sub5 -->|Local Telemetry| N5["snv-local-observer"]

    N1 -->|Namespace C++26| C1["Symphony::Sniv"]
    N2 -->|Namespace C++26| C2["Symphony::Snrv"]
    N3 -->|Namespace C++26| C3["Symphony::Sciv"]
    N4 -->|Namespace C++26| C4["Symphony::Scnv"]
    N5 -->|Path & Test Suite| C5["tests/snv-qualification/"]
    
    C1 --> P1["modules/sniv-engine/"]
    C2 --> P2["modules/snrv-engine/"]
    C3 --> P3["modules/sciv-engine/"]
    C4 --> P4["modules/scnv-engine/"]
    C5 --> P5["tests/snv-qualification/qualification.go"]
```
*Figure 1: SNV conceptual domains mapped to C++ packages and test execution scripts.*

For installation guides, qualification harnesses, and failure-closed test boundaries, see [SNV Node Engines and Observers](https://github.com/QuanuX/Symphony/wiki/DeepWiki-SNV-Node-Engines-and-Observers).

Sources:
- [`tests/snv-qualification/run.sh:1-58`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/snv-qualification/run.sh#L1-L57) ()
- [`tests/snv-qualification/README.md:1-84`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/snv-qualification/README.md?plain=1#L1-L83) ()
- [`knowledge/snv/VALIDATION.md:1-50`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/snv/VALIDATION.md?plain=1#L1-L50) ()
- [`tests/snv-qualification/sdk-consumer/CMakeLists.txt:1-17`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/snv-qualification/sdk-consumer/CMakeLists.txt#L1-L17) ()
- [`tests/snv-qualification/qualification.go:1-112`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/snv-qualification/qualification.go#L1-L112) ()

---

## 6.4. SOV Cloudflare Adapter

The Cloudflare Object Vector (SOV) family delivers a C++ adapter process model for remote execution, resource management, connector supervision, and credential sessions. It handles Content-Addressable Storage (CAS) bundles and enforces strict verification requirements and release gates for cloud-edge operations.

For detailed process models, resource execution flows, and verification documentation, see [SOV Cloudflare Adapter](https://github.com/QuanuX/Symphony/wiki/DeepWiki-SOV-Cloudflare-Adapter).

Sources:
- [`knowledge/snv/VALIDATION.md:1-50`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/snv/VALIDATION.md?plain=1#L1-L50) ()

---

## 6.5. Broker Adapters and Shared Libraries

The Broker Adapter Vector (SCABV) provides native client implementations for interacting with financial brokers, notably Interactive Brokers (IBKR) via Client Portal HTTP APIs (`scabv-ibkr-client-portal-cpp`) and TWS socket connections. These modules rely on shared foundational libraries such as `knowledge-vector-engine-cpp`, `native-source-support-cpp`, and `authoring-cpp`.

### Broker Session Architecture and Code Mapping

The following diagram maps the logical IBKR read session and transport interface concepts to their concrete C++ classes and methods in the codebase:

```mermaid
graph TD
    sub7["Natural Language Space"]
    sub8["Code Entity Space"]

    sub7 -->|Client Portal Session| B1["symphony::scabv::client_portal::Session"]
    sub7 -->|Transport Abstraction| B2["symphony::scabv::client_portal::GatewayTransport"]
    sub7 -->|HTTPS Transport Implementation| B3["symphony::scabv::client_portal::HttpsGatewayTransport"]
    sub7 -->|Paginated Record Page| B4["symphony::scabv::client_portal::Page"]

    B1 -->|Method Symbol| M1["Session::open()"]
    B1 -->|Method Symbol| M2["Session::positions()"]
    B1 -->|Method Symbol| M3["Session::historical_bars()"]
    B2 -->|Virtual Interface| V1["GatewayTransport::perform()"]
    B4 -->|Method Symbol| M4["Page::admit()"]

    M1 --> S1["modules/scabv-ibkr-client-portal-cpp/src/session.cpp"]
    V1 --> S2["modules/scabv-ibkr-client-portal-cpp/include/symphony/scabv/client_portal.hpp"]
```
*Figure 2: SCABV domain concepts mapped to concrete C++ classes and source files.*

For full specifications, installation instructions, and local session test suites, see [Broker Adapters and Shared Libraries](https://github.com/QuanuX/Symphony/wiki/DeepWiki-Broker-Adapters-and-Shared-Libraries).

Sources:
- [`modules/scabv-ibkr-client-portal-cpp/FEATURES.md:1-72`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/scabv-ibkr-client-portal-cpp/FEATURES.md?plain=1#L1-L72) ()
- [`modules/scabv-ibkr-client-portal-cpp/SPEC.md:1-26`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/scabv-ibkr-client-portal-cpp/SPEC.md?plain=1#L1-L25) ()
- [`modules/scabv-ibkr-client-portal-cpp/src/session.cpp:1-175`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/scabv-ibkr-client-portal-cpp/src/session.cpp#L1-L175) ()
- [`modules/scabv-ibkr-client-portal-cpp/include/symphony/scabv/client_portal.hpp:1-130`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/scabv-ibkr-client-portal-cpp/include/symphony/scabv/client_portal.hpp#L1-L130) ()
- [`modules/scabv-ibkr-client-portal-cpp/INSTALL.md:1-32`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/scabv-ibkr-client-portal-cpp/INSTALL.md?plain=1#L1-L31) ()
- [`modules/scabv-ibkr-client-portal-cpp/tests/session.cpp:1-161`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/scabv-ibkr-client-portal-cpp/tests/session.cpp#L1-L161) ()
