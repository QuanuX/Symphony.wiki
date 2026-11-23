<!-- Generated from QuanuX/Symphony DeepWiki. Edit the source documentation for lasting changes. -->

# SHV and SCV: Hardware and Source Knowledge Graphs

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [modules/shv-pdf-adapter/INSTALL.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/shv-pdf-adapter/INSTALL.md)
- [modules/shv-publication-engine/tests/publication_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/shv-publication-engine/tests/publication_test.cpp)
- [tests/duckdb-connectors/installed.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/duckdb-connectors/installed.cmake)
- [tests/duckdb-connectors/qxctl-admission.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/duckdb-connectors/qxctl-admission.cmake)
- [tests/duckdb-connectors/qxctl-admission.sh](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/duckdb-connectors/qxctl-admission.sh)
- [tests/duckdb-connectors/recovery.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/duckdb-connectors/recovery.cpp)
- [tests/shv-release-qualification/README.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/shv-release-qualification/README.md)
- [tests/shv-release-qualification/dependencies.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/shv-release-qualification/dependencies.json)
- [tests/shv-release-qualification/prepare.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/shv-release-qualification/prepare.go)
- [tests/shv-release-qualification/run.sh](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/shv-release-qualification/run.sh)
- [tests/shv-release-qualification/verify.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/shv-release-qualification/verify.go)
- [tools/qxctl/INSTALL.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/INSTALL.md)
- [tools/qxctl/cmd/qxctl/command_specs.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/command_specs.go)
- [tools/qxctl/cmd/qxctl/shv_release_authorities_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/shv_release_authorities_test.go)
- [tools/qxctl/cmd/qxctl/shv_release_qualification_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/shv_release_qualification_test.go)
- [tools/qxctl/internal/knowledgeengine/receipt_v2.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/receipt_v2.go)
- [tools/qxctl/internal/knowledgeengine/receipt_v2_artifact_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/receipt_v2_artifact_test.go)

</details>



## Purpose and Scope

This page provides full technical documentation for the **SHV** (Hardware Vector) and **SCV** (Source Knowledge Vector) engine families within QuanuX Symphony. It covers the inner workings of the `shv-engine` components (including profile, partition, publication, source management, graph adapters, and the PDF adapter), the `scv-engine` alongside DuckDB graph connectors, transactional fault recovery mechanics, receipt v2 validation, and mechanical interface generation.

Sources: [`tools/qxctl/INSTALL.md:1-61`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/INSTALL.md?plain=1#L1-L60), [`modules/shv-pdf-adapter/INSTALL.md:1-26`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/shv-pdf-adapter/INSTALL.md?plain=1#L1-L26)

---

## 1. SHV Engine Family Architecture & Components

The SHV engine family manages hardware profiles, partition inventory manifests, publication plans, source activations, and document extractions. 

### Publication Engine and Partition Manifests
The publication engine evaluates desired state configurations against current history, ensuring all referenced partitions and external dependencies meet strict cryptographic sealing and policy rules (`missing_partitions` and `missing_references`). 

```
+-----------------------------------------------------------------+
|                    Publication Engine                           |
|  [inspect] ---> [publication_plan] ---> [publication_reduce]    |
|                        |                      |                 |
|                        v                      v                 |
|              "Policy Enforcement"      "State Reduction"        |
+-----------------------------------------------------------------+
```
*Figure 1: SHV Publication Engine Lifecycle Flow.*

Sources: [`modules/shv-publication-engine/tests/publication_test.cpp:1-141`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/shv-publication-engine/tests/publication_test.cpp#L1-L141)

### PDF Adapter and Provenance Workflow
The SHV PDF adapter interacts with pinned third-party PDFium runtimes (such as PDFium 158.0.8125.0) to parse documents, extract rows, and project them into graph representations.
- **Extraction Phase**: Validates decoder digests, processes document bytes, and produces structured row lineages.
- **Graph Projection**: Maps text and structural elements into schema-compliant graph structures (`graph_project`, `graph_validate`, `roundtrip`).
- **Authorization Integration**: Coordinates with private `ssiag` and `stav` processes during source activation proposals and recovery operations.

Sources: [`tools/qxctl/cmd/qxctl/shv_release_qualification_test.go:22-178`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/shv_release_qualification_test.go#L22-L178), [`modules/shv-pdf-adapter/INSTALL.md:1-26`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/shv-pdf-adapter/INSTALL.md?plain=1#L1-L26), [`tests/shv-release-qualification/dependencies.json:1-42`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/shv-release-qualification/dependencies.json#L1-L42), [`tests/shv-release-qualification/run.sh:1-68`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/shv-release-qualification/run.sh#L1-L67)

---

## 2. SCV Engine and DuckDB Graph Connectors

The SCV graph connectors provide robust persistence and query capabilities over graph structures using embedded DuckDB runtimes.

### Transactional Boundaries and Fault Recovery
The connector engine implements a rigorous prepare/commit lifecycle with explicit checkpoints (`prepare.before_commit`, `prepare.after_commit`, `commit.after_snapshot`, `commit.after_row`, `commit.before_commit`, `commit.after_commit`). 

```
+--------------------------------------------------------------------+
|                      DuckDB Connector Workflow                     |
|                                                                    |
|  [call: prepare] ---> [Intent Sealed] ---> [call: commit]          |
|         |                                           |              |
|         v                                           v              |
|  "Fault Injection Point"                    "State Persistence"    |
+--------------------------------------------------------------------+
```
*Figure 2: SCV/SHV DuckDB Connector Fault Recovery Pipeline.*

Sources: [`tests/duckdb-connectors/installed.cmake:1-41`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/duckdb-connectors/installed.cmake#L1-L40), [`tests/duckdb-connectors/recovery.cpp:1-88`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/duckdb-connectors/recovery.cpp#L1-L88), [`tests/duckdb-connectors/qxctl-admission.sh:1-25`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/duckdb-connectors/qxctl-admission.sh#L1-L24), [`tests/duckdb-connectors/qxctl-admission.cmake:1-22`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/duckdb-connectors/qxctl-admission.cmake#L1-L21)

---

## 3. Receipt V2 Integration and Interface Codegen

Symphony relies on **Receipt v2** structures to guarantee that all invoked native engines, DuckDB dynamic libraries, and static SDK objects match exact cryptographic digests and structural expectations.

### Streaming Artifact Hashing and Admission Bounds
To support large native components (such as the 70+ MiB DuckDB runtime), the receipt validator streams complete files through a fixed-size buffer under a strict 128 MiB admission ceiling (`maxReceiptV2ArtifactBytes`).
- **No-Follow Enforcements**: Prevents symlink substitution attacks on sensitive binaries.
- **Exact Size and Digest Matching**: Rejects any file showing byte drift or incorrect permissions.

```go
// Excerpt from tool/qxctl/internal/knowledgeengine/receipt_v2.go
const maxReceiptV2ArtifactBytes int64 = 128 * 1024 * 1024
```

Sources: [`tools/qxctl/internal/knowledgeengine/receipt_v2.go:17-149`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/receipt_v2.go#L17-L149), [`tools/qxctl/internal/knowledgeengine/receipt_v2_artifact_test.go:14-135`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/receipt_v2_artifact_test.go#L14-L134), [`tools/qxctl/INSTALL.md:26-61`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/INSTALL.md?plain=1#L26-L60)

---

## 4. Natural Language to Code Mapping Diagrams

The following diagrams bridge natural language concepts to concrete files, functions, and symbols within the QuanuX Symphony codebase.

### SHV PDF Adapter & Source Activation Mapping
```mermaid
graph TD
    NL_PDF["PDF Document Extraction & Graph Projection"] --> Code_PDF["modules/shv-pdf-adapter/src/pdf.cpp"]
    NL_Act["Source Activation & Authority Audit"] --> Code_Act["tools/qxctl/cmd/qxctl/shv_release_qualification_test.go:TestInstalledSHVBoundedCatalogueWorkflow"]
    NL_Receipt["Receipt v2 Entry Point Inspection"] --> Code_Receipt["tools/qxctl/internal/knowledgeengine/receipt_v2.go:InspectReceiptV2EntryPoint"]
    
    Code_PDF --> Code_Receipt
    Code_Act --> Code_Receipt
```
*Figure 3: SHV PDF & Activation Natural Language to Code Entity Mapping.*

Sources: [`tools/qxctl/cmd/qxctl/shv_release_qualification_test.go:22-178`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/shv_release_qualification_test.go#L22-L178), [`tools/qxctl/internal/knowledgeengine/receipt_v2.go:89-121`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/receipt_v2.go#L89-L121), [`modules/shv-pdf-adapter/INSTALL.md:1-26`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/shv-pdf-adapter/INSTALL.md?plain=1#L1-L26)

### SCV/SHV DuckDB Graph Connectors & Recovery Mapping
```mermaid
graph TD
    NL_Connectors["DuckDB Installed Connectors & Fault Tests"] --> Code_Inst["tests/duckdb-connectors/installed.cmake"]
    NL_Recovery["Prepare/Commit Fault Injection & Recovery"] --> Code_Recv["tests/duckdb-connectors/recovery.cpp:main"]
    NL_Admission["CLI Receipt Verifier & Admission"] --> Code_Adm["tests/duckdb-connectors/qxctl-admission.sh"]

    Code_Inst --> Code_Recv
    Code_Adm --> Code_Inst
```
*Figure 4: SCV/SHV Graph Connector Natural Language to Code Entity Mapping.*

Sources: [`tests/duckdb-connectors/installed.cmake:1-41`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/duckdb-connectors/installed.cmake#L1-L40), [`tests/duckdb-connectors/recovery.cpp:13-88`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/duckdb-connectors/recovery.cpp#L13-L88), [`tests/duckdb-connectors/qxctl-admission.sh:1-25`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/duckdb-connectors/qxctl-admission.sh#L1-L24)
