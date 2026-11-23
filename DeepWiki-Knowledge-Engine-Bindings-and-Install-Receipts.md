<!-- Generated from QuanuX/Symphony DeepWiki. Edit the source documentation for lasting changes. -->

# Knowledge Engine Bindings and Install Receipts

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [knowledge/FEATURE-ADMINISTRATION-PROFILE.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/FEATURE-ADMINISTRATION-PROFILE.json)
- [knowledge/ssfv/REGISTRY.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/ssfv/REGISTRY.md)
- [modules/sbv-engine/CMakeLists.txt](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/CMakeLists.txt)
- [modules/sbv-engine/FEATURES.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/FEATURES.md)
- [modules/sbv-engine/SPEC.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/SPEC.md)
- [modules/sbv-engine/schemas/v1/admin.schema.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/schemas/v1/admin.schema.json)
- [modules/sbv-engine/schemas/v1/admin.templates.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/schemas/v1/admin.templates.json)
- [modules/sbv-engine/src/experiment.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/src/experiment.cpp)
- [modules/sbv-engine/src/result.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/src/result.cpp)
- [tests/duckdb-connectors/installed.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/duckdb-connectors/installed.cmake)
- [tests/duckdb-connectors/qxctl-admission.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/duckdb-connectors/qxctl-admission.cmake)
- [tests/duckdb-connectors/qxctl-admission.sh](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/duckdb-connectors/qxctl-admission.sh)
- [tools/qxctl/INSTALL.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/INSTALL.md)
- [tools/qxctl/internal/knowledgeengine/receipt_v2.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/receipt_v2.go)
- [tools/qxctl/internal/knowledgeengine/receipt_v2_artifact_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/receipt_v2_artifact_test.go)
- [tools/qxctl/internal/knowledgeengine/sbv.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv.go)
- [tools/qxctl/internal/knowledgeengine/sbv_census_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv_census_test.go)
- [tools/qxctl/internal/knowledgeengine/sbv_interface_generated.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv_interface_generated.go)

</details>



## Purpose and Scope

This section covers the technical implementation of `internal/knowledgeengine` within `tools/qxctl`. The package provides the underlying mechanics for discovering, verifying, admitting, and invoking native vector engines (such as `sbv-engine`) from the administrative CLI. It enforces **Install Receipt v2** integrity, validate-before-invoke request protocols, cryptographic digest pinning for all owned resources and schemas, and strict path-traversal protections.

Sources: [tools/qxctl/internal/knowledgeengine/sbv.go:1-36](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv.go#L1-L36), [tools/qxctl/internal/knowledgeengine/sbv_interface_generated.go:1-69](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv_interface_generated.go#L1-L69)

---

## 1. Receipt v2 Verification and Entrypoint Discovery

The CLI validates installed engines by inspecting their structured `install-receipt.json` documents [tools/qxctl/internal/knowledgeengine/sbv.go:27-30](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv.go#L27-L30). Every engine deployment is tracked under a version-isolated prefix (`libexec/symphony/<module>/<version>/`) accompanied by its receipt manifest in `share/symphony/receipts/<module>/<version>/install-receipt.json`.

```mermaid
---
title: "Receipt v2 Verification and Entrypoint Inspection Flow"
---
graph TD
    A["UserCommand"] --> B["InspectSBV"]
    B --> C["InspectReceiptV2EntryPoint"]
    C --> D["readTrustedNoFollowRelative"]
    D --> E["receiptV2"]
    E --> F["verifyOwnerInterface"]
    F --> G["InstallationStruct"]

    classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
Sources: [tools/qxctl/internal/knowledgeengine/sbv.go:22-36](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv.go#L22-L36), [tools/qxctl/internal/knowledgeengine/sbv_interface_generated.go:1-69](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv_interface_generated.go#L1-L69)

The verification process enforces the following rules:
- Files must be read safely using restricted system calls that disallow following symlinks (`readTrustedNoFollowRelative`) [tools/qxctl/internal/knowledgeengine/sbv.go:126-135](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv.go#L126-L135).
- The receipt digest (`ReceiptDigest`) in the file must match the expected configuration [tools/qxctl/internal/knowledgeengine/sbv.go:132-135](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv.go#L132-L135).
- Executables and shared libraries are checked against strict file-kind and SHA-256 digest entries recorded during the CMake installation phase [modules/sbv-engine/CMakeLists.txt:52-83](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/CMakeLists.txt#L52-L83).

---

## 2. Engine-Binding Directories and Process Protocols

Native engines operate as isolated processes communicating via standard control streams under explicit process protocols (such as `processProtocolV2`) [tools/qxctl/internal/knowledgeengine/sbv.go:19-21](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv.go#L19-L21). The directory layout within an installation prefix adheres to a standardized taxonomy:

```mermaid
---
title: "Natural Language Space to Code Entity Space: Engine-Binding Layout"
---
graph TD
    Prefix["InstallationPrefix"] --> LibExec["libexec/symphony/sbv-engine/version/symphony-sbv"]
    Prefix --> ShareReceipt["share/symphony/receipts/sbv-engine/version/install-receipt.json"]
    Prefix --> ShareSchema["share/symphony/schemas/sbv-engine/version/admin.schema.json"]
    Prefix --> ShareContract["share/symphony/contracts/sbv-engine/version/OWNER-INTERFACE.json"]

    classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
Sources: [modules/sbv-engine/CMakeLists.txt:53-62](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/CMakeLists.txt#L53-L62), [tools/qxctl/internal/knowledgeengine/sbv.go:27-31](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv.go#L27-L31)

When `qxctl` invokes an engine method, it constructs a bound execution context containing:
- `ModuleID`: Identifies the owning module (`sbv-engine`) [tools/qxctl/internal/knowledgeengine/sbv.go:19-31](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv.go#L19-L31)
- `EngineID`: Binary name (`symphony-sbv`) [tools/qxctl/internal/knowledgeengine/sbv.go:19-31](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv.go#L19-L31)
- `Version`: Exact semantic version string (e.g., `0.33.0-dev`) [tools/qxctl/internal/knowledgeengine/sbv_interface_generated.go:4](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv_interface_generated.go#L4)
- `ExecutablePath`: Absolute path to the verified binary [tools/qxctl/internal/knowledgeengine/sbv.go:31](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv.go#L31)

---

## 3. Schema Validation and Admission Control

Before a request is dispatched to any native engine, `internal/knowledgeengine` consults compiled-in admission maps and pinned JSON schemas [tools/qxctl/internal/knowledgeengine/sbv.go:37-63](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv.go#L37-L63).

```mermaid
---
title: "Natural Language Space to Code Entity Space: Admission and Schema Validation"
---
graph TD
    Req["SBVResourceRequest"] --> Admission{"sbvAdministrationInterfaceAdmission"}
    Admission -- "Denied" --> Err1["Error: Operation not admitted"]
    Admission -- "Allowed" --> Inspect["InspectSBV"]
    Inspect --> ResObj["sbvOwnedResourceObject"]
    ResObj --> VerifyDigest["sbvAdministrationInterfaceResources"]
    VerifyDigest -- "Mismatch" --> Err2["Error: Resource pin mismatch"]
    VerifyDigest -- "Valid" --> Canonical["sbvCanonicalControlResource"]

    classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
Sources: [tools/qxctl/internal/knowledgeengine/sbv.go:37-97](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv.go#L37-L97), [tools/qxctl/internal/knowledgeengine/sbv_interface_generated.go:57-69](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv_interface_generated.go#L57-L69)

Operations are strictly gated by version-specific admission maps [tools/qxctl/internal/knowledgeengine/sbv_interface_generated.go:57-59](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv_interface_generated.go#L57-L59). For instance, the `sbvAdministrationInterfaceAdmission` structure maps version strings to sets of permitted operations (such as `capabilities`, `run`, `compose`, `evaluate`, and `experiment`) [tools/qxctl/internal/knowledgeengine/sbv_interface_generated.go:58](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv_interface_generated.go#L58).

Requests are verified against schema definitions like `admin.schema.json` [modules/sbv-engine/schemas/v1/admin.schema.json:1-14](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/schemas/v1/admin.schema.json#L1-L14) and populated via templates from `admin.templates.json` [tools/qxctl/internal/knowledgeengine/sbv.go:45-56](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv.go#L45-L56) before execution.

Sources: [tools/qxctl/internal/knowledgeengine/sbv.go:37-63](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv.go#L37-L63), [modules/sbv-engine/schemas/v1/admin.schema.json:1-14](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/schemas/v1/admin.schema.json#L1-L14), [tools/qxctl/internal/knowledgeengine/sbv_interface_generated.go:57-69](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv_interface_generated.go#L57-L69)
