<!-- Generated from QuanuX/Symphony DeepWiki. Edit the source documentation for lasting changes. -->

# SQV: Quantitative Data Vectors

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/scripts/prepare-mvp-dependencies.sh](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/scripts/prepare-mvp-dependencies.sh)
- [cmake/SymphonyDependencyNotices.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/SymphonyDependencyNotices.cmake)
- [cmake/notices/CaptureExternal.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/notices/CaptureExternal.cmake)
- [cmake/notices/PUBLISHER-REVIEW.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/notices/PUBLISHER-REVIEW.md)
- [cmake/notices/curl-8.7.1.COPYING](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/notices/curl-8.7.1.COPYING)
- [cmake/notices/sources.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/notices/sources.json)
- [cmake/notices/zstd-1.5.7.LICENSE](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/notices/zstd-1.5.7.LICENSE)
- [modules/native-source-support-cpp/CMakeLists.txt](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/native-source-support-cpp/CMakeLists.txt)
- [modules/sqav-databento-dbn-cpp/CMakeLists.txt](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-databento-dbn-cpp/CMakeLists.txt)
- [modules/sqav-databento-dbn-cpp/tests/package_lifecycle_test.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-databento-dbn-cpp/tests/package_lifecycle_test.cmake)
- [modules/sqav-databento-dbn-cpp/tests/sdk-consumer/main.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-databento-dbn-cpp/tests/sdk-consumer/main.cpp)
- [modules/sqav-databento-reference-cpp/CMakeLists.txt](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-databento-reference-cpp/CMakeLists.txt)
- [modules/sqav-request-engine/CMakeLists.txt](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-request-engine/CMakeLists.txt)
- [tests/dependency-notices/README.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/dependency-notices/README.md)

</details>



## Purpose and Scope

The SQV (Quantitative Data Vectors) subsystem provides the core infrastructure for capturing, ingesting, parsing, converting, storing, and delivering high-frequency and alternative quantitative data within QuanuX Symphony. This leaf page documents the architecture, data flow, key classes, and research pipeline tests of the SQV module family, which includes capture/request adapters (`sqav`), metadata management (`sqmv`), batch flow (`sqfv`), conversion (`sqtv`), delivery (`sqdv`), and persistent storage/inspection (`sqpv`).

---

## 6.1.1 SQAV Capture and Request Engines

The `sqav` module family implements raw financial data capture pipelines, supporting external feeds such as Databento (MBO/DBN format), FRED (Federal Reserve Economic Data), and news sources. The core implementation relies on C++26 modules and static libraries that manage strict memory limits, record validation, and historical data extraction.

The `sqav-request-engine` coordinates incoming data requests by delegating to specialized engines like `SymphonySqavFred` and `SymphonySqavDatabentoReference` [modules/sqav-request-engine/CMakeLists.txt:13-26](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-request-engine/CMakeLists.txt#L13-L26). The engine executable `symphony-sqav-request` is constructed via `modules/sqav-request-engine/CMakeLists.txt` [modules/sqav-request-engine/CMakeLists.txt:41-42](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-request-engine/CMakeLists.txt#L41-L42).

```mermaid
graph TD
    subgraph "Request Layer"
      Req["symphony-sqav-request"] --> Core["sqav-request-core"]
    end
    subgraph "Native Vector Providers"
      Core --> Fred["Symphony::SqavFred"]
      Core --> DbnRef["Symphony::SqavDatabentoReference"]
    end
    subgraph "Dbn Pipeline"
      DbnRef --> DbnLib["sqav-databento-dbn"]
      DbnLib --> Cap["sqav-capture"]
      DbnLib --> Meta["sqmv-metadata"]
      DbnLib --> Store["sqpv-local-store"]
    end
    
    classDef default stroke:#000,fill:none;
```
*Figure 1: SQAV Request and Databento Engine Architecture mapping natural language modules to code entities.*

Sources: [`modules/sqav-request-engine/CMakeLists.txt`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-request-engine/CMakeLists.txt) [modules/sqav-request-engine/CMakeLists.txt:1-100](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-request-engine/CMakeLists.txt#L1-L100), [`modules/sqav-databento-dbn-cpp/CMakeLists.txt`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-databento-dbn-cpp/CMakeLists.txt) [modules/sqav-databento-dbn-cpp/CMakeLists.txt:1-134](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-databento-dbn-cpp/CMakeLists.txt#L1-L134)

---

## 6.1.2 SQMV, SQFV, SQTV, and SQDV Supporting Frameworks

Data flowing through the SQV pipeline undergoes validation and structural transformation via dedicated helper frameworks:

*   **`sqmv` (Metadata Vectors):** Manages dataset identifiers, encoding versions, temporal boundaries, and schema definitions associated with captured files.
*   **`sqfv` (Flow Vectors):** Handles batch processing and streaming window control (`SymphonySqfvBatch`) [modules/sqav-databento-dbn-cpp/CMakeLists.txt:23](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-databento-dbn-cpp/CMakeLists.txt#L23).
*   **`sqtv` (Conversion Vectors):** Performs schema migrations and binary translation between historical encodings (e.g., Databento DBN v1 vs v3).
*   **`sqdv` (Delivery Vectors):** Manages transport layers, chunked framing, and client synchronization endpoints.

The Databento parsing implementation (`sqav-databento-dbn`) compiles static sources (`src/dbn.cpp`, `src/historical.cpp`, `src/attempts.cpp`, `src/http.cpp`) and links against `Symphony::SqavCapture`, `Symphony::SqmvMetadata`, `Symphony::SqfvBatch`, and `Symphony::SqpvLocalStore` [modules/sqav-databento-dbn-cpp/CMakeLists.txt:64-67](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-databento-dbn-cpp/CMakeLists.txt#L64-L67).

```mermaid
graph TD
    subgraph "Ingestion Flow"
      Raw["Raw DBN Buffer"] --> Inspect["db::FileView::inspect()"]
      Inspect --> MetaCheck["sqmv-metadata Validation"]
      MetaCheck --> Batch["sqfv-batch Processing"]
      Batch --> Store["sqpv-local-store Persistence"]
    end

    classDef default stroke:#000,fill:none;
```
*Figure 2: Data ingestion and processing lifecycle across SQV components.*

Sources: [`modules/sqav-databento-dbn-cpp/CMakeLists.txt`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-databento-dbn-cpp/CMakeLists.txt) [modules/sqav-databento-dbn-cpp/CMakeLists.txt:64-68](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-databento-dbn-cpp/CMakeLists.txt#L64-L68)

---

## 6.1.3 SQPV Local Store and Storage Inspection

The `sqpv` (Quantitative Persistent Vectors) module provides local storage, memory-mapped views, and structural verification for capture records. 

When inspecting captures, `sqav::databento::FileView` evaluates byte boundaries against strict limits [modules/sqav-databento-dbn-cpp/tests/sdk-consumer/main.cpp:106-121](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-databento-dbn-cpp/tests/sdk-consumer/main.cpp#L106-L121). Historical data selection is planned using `db::HistoricalSelection` and `db::HistoricalLimits`, enforcing window sizes, record caps, and memory safety policies before writing to persistence tiers [modules/sqav-databento-dbn-cpp/tests/sdk-consumer/main.cpp:122-139](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-databento-dbn-cpp/tests/sdk-consumer/main.cpp#L122-L139).

Sources: [`modules/sqav-databento-dbn-cpp/tests/sdk-consumer/main.cpp`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-databento-dbn-cpp/tests/sdk-consumer/main.cpp) [modules/sqav-databento-dbn-cpp/tests/sdk-consumer/main.cpp:106-139](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-databento-dbn-cpp/tests/sdk-consumer/main.cpp#L106-L139)

---

## 6.1.4 Research Pipeline Tests, SDK Consumers, and Packaging Lifecycles

SQV module verification is governed by integration test suites and CMake packaging lifecycle tests. 

*   **SDK Consumer Verification:** The test executable `sqav-databento-dbn-cpp/tests/sdk-consumer/main.cpp` validates offline MBO v1/v3 wire fixtures, structure deserialization, malformed buffer rejections, and historical window planning [modules/sqav-databento-dbn-cpp/tests/sdk-consumer/main.cpp:19-139](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-databento-dbn-cpp/tests/sdk-consumer/main.cpp#L19-L139).
*   **Package Lifecycle Tests:** CMake lifecycle scripts (e.g., `modules/sqav-databento-dbn-cpp/tests/package_lifecycle_test.cmake`) verify isolated installation prefixes, exact version matching, receipt generation, and detached guarded removals [modules/sqav-databento-dbn-cpp/tests/package_lifecycle_test.cmake:1-91](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-databento-dbn-cpp/tests/package_lifecycle_test.cmake#L1-L91).

Sources: [`modules/sqav-databento-dbn-cpp/tests/sdk-consumer/main.cpp`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-databento-dbn-cpp/tests/sdk-consumer/main.cpp) [modules/sqav-databento-dbn-cpp/tests/sdk-consumer/main.cpp:1-139](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-databento-dbn-cpp/tests/sdk-consumer/main.cpp#L1-L139), [`modules/sqav-databento-dbn-cpp/tests/package_lifecycle_test.cmake`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-databento-dbn-cpp/tests/package_lifecycle_test.cmake) [modules/sqav-databento-dbn-cpp/tests/package_lifecycle_test.cmake:1-91](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-databento-dbn-cpp/tests/package_lifecycle_test.cmake#L1-L91)
