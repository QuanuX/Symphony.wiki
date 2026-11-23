<!-- Generated from QuanuX/Symphony DeepWiki. Edit the source documentation for lasting changes. -->

# SKVI: Source Knowledge Vector Index

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [knowledge/skvi/INDEX.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/INDEX.md)
- [knowledge/skvi/SPEC.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/SPEC.md)
- [knowledge/skvi/schemas/v2/MANIFEST.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/schemas/v2/MANIFEST.md)
- [knowledge/skvi/schemas/v2/check-result.schema.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/schemas/v2/check-result.schema.json)
- [knowledge/skvi/schemas/v2/projection.schema.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/schemas/v2/projection.schema.json)
- [knowledge/sov/SSH-CARRIER.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sov/SSH-CARRIER.md)
- [knowledge/sqv/RESEARCH-DATA.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sqv/RESEARCH-DATA.md)
- [modules/sbv-engine/M2-M3-READINESS.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/M2-M3-READINESS.json)
- [modules/sbv-engine/M3-QUALIFICATION.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/M3-QUALIFICATION.md)
- [modules/skvi-engine/SPEC.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/skvi-engine/SPEC.md)
- [tools/qxctl/COMMANDS.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/COMMANDS.json)
- [tools/qxctl/FEATURES.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/FEATURES.md)
- [tools/qxctl/MANIFEST.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/MANIFEST.md)
- [tools/qxctl/cmd/qxctl/command_manifest_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/command_manifest_test.go)

</details>



## Purpose and Scope

The Source Knowledge Vector Index (SKVI) serves as the repository-maintained declarative knowledge routing table for the Symphony codebase. Its core scope is to index source truth without creating it, mapping canonical knowledge surfaces, ownership boundaries, truth roles, relationships, and future derived projection eligibility. SKVI is not a generated database, search engine, or publication pipeline; canonical Markdown files remain the sole source of truth [knowledge/skvi/INDEX.md:1-32](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/INDEX.md?plain=1#L1-L32).

Sources: [knowledge/skvi/INDEX.md:1-32](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/INDEX.md?plain=1#L1-L32), [knowledge/skvi/SPEC.md:1-19](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/SPEC.md?plain=1#L1-L19)

---

## Routing Table Doctrine and Entry Models

SKVI indexes source files through a strict entry and relationship model defined in `knowledge/skvi/INDEX.md`. Every indexed entry must declare specific metadata fields, ensuring complete traceability across the monorepo.

### Entry Model Fields
- **path**: The relative path to the canonical surface.
- **title**: Human-readable title of the surface.
- **surface_type**: Structural type (e.g., markdown, directory).
- **truth_role**: Authority role (e.g., governance, seed, module manifest).
- **owner**: Responsible party or entity.
- **scope**: Operational or declarative scope.
- **relationships**: Declared relationships to other surfaces.
- **consumers**: Known or planned consumers.
- **deferred_projections**: Planned future derived projections.
- **status**: Current ratification status.
- **notes**: Optional additional context.

### Relationship Model
Relationships define directed edges between repository knowledge surfaces. Canonical relation types include `indexes`, `declares`, `records`, `governs`, `derives_from`, `checked_by`, `depends_on`, `interprets`, `supersedes`, `renames`, and `deprecates`. Deferred or optional relations include `may_publish`, `may_check`, and `may_consume` [knowledge/skvi/INDEX.md:80-107](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/INDEX.md?plain=1#L80-L107).

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
      SK["RootGovernanceINDEX"] -->|declares| MC["ModuleContracts"]
      MC -->|checked_by| V["SymphonyValidator"]
    end
    subgraph "CodeEntitySpace"
      SK -.-> MK["knowledge/skvi/INDEX.md"]
      MC -.-> NM["knowledge/MANIFEST.md"]
      V -.-> TV["tools/symphony-validator/"]
    end
```
*Diagram 1: Bridging Natural Language Knowledge Surfaces to Code Entity Space for SKVI Governance.*

Sources: [knowledge/skvi/INDEX.md:80-107](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/INDEX.md?plain=1#L80-L107), [knowledge/skvi/INDEX.md:111-126](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/INDEX.md?plain=1#L111-L126)

---

## Schemas v2 and Validation Contracts

SKVI v2 establishes JSON Schema Draft 2020-12 artifacts governing check and projection results under `knowledge/skvi/schemas/v2/`. These schemas impose strict validation rules on structural checks without enforcing separate entry-count ceilings on projections [knowledge/skvi/schemas/v2/MANIFEST.md:1-18](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/schemas/v2/MANIFEST.md?plain=1#L1-L18).

The check result schema (`check-result.schema.json`) enforces exact top-level properties:
- `protocol`: Must be `"symphony.skvi.check-result.v2"`.
- `index`: File object containing path, size, and SHA-256 `digest`.
- `contract_snapshot`: Snapshot object containing file hashes.
- `entries_checked`: Non-negative integer count.
- `relationships_checked`: Bounded integer count.
- `evidence`: Array of evidence items (max 1024).
- `summary`: Object tracking pass, warning, violation counts, and state (`valid` or `invalid`).
- `read_only`: Constrained to `true`.
- `canonical_apply_enabled`: Constrained to `false` [knowledge/skvi/schemas/v2/check-result.schema.json:1-37](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/schemas/v2/check-result.schema.json#L1-L37).

```mermaid
graph TD
    subgraph "SchemaValidationFlow"
      CR["knowledge/skvi/schemas/v2/check-result.schema.json"] -->|validates| CH["CheckResultOutput"]
      PR["knowledge/skvi/schemas/v2/projection.schema.json"] -->|validates| DP["DisposableProjection"]
      CH -->|enforces| RO["read_only:true"]
      CH -->|enforces| CA["canonical_apply_enabled:false"]
    end
```
*Diagram 2: SKVI v2 Schema Validation and Read-Only Execution Flow.*

Sources: [knowledge/skvi/schemas/v2/MANIFEST.md:1-18](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/schemas/v2/MANIFEST.md?plain=1#L1-L18), [knowledge/skvi/schemas/v2/check-result.schema.json:1-37](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/schemas/v2/check-result.schema.json#L1-L37)

---

## The `skvi-engine` Module and Operation Set

The subordinate `skvi-engine` operates under `knowledge/SPEC.md` and `knowledge/skvi/SPEC.md` boundaries. It executes read-only analysis, drift detection, and projection generation. Programmatic canonical apply is explicitly disabled [knowledge/skvi/SPEC.md:1-11](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/SPEC.md?plain=1#L1-L11).

The supported operation set comprises:
- `inspect`: Reports canonical surface structure and engine compatibility.
- `check`: Produces deterministic structural and drift evidence (`symphony.skvi.check-result.v2`).
- `propose`: Produces an immutable proposal (`symphony.knowledge.proposal.v1`) without mutating canonical source files.
- `project`: Builds authorized disposable projections [knowledge/skvi/SPEC.md:88-97](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/SPEC.md?plain=1#L88-L97).

Sources: [knowledge/skvi/SPEC.md:1-11](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/SPEC.md?plain=1#L1-L11), [knowledge/skvi/SPEC.md:88-97](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/SPEC.md?plain=1#L88-L97)

---

## Projections, Tool Boundaries, and `qxctl` Integration

Tool boundaries dictate that Markdown declares, C++ detects, checks, and projects, while permission holders ratify [knowledge/skvi/INDEX.md:65-74](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/INDEX.md?plain=1#L65-L74). The administrative CLI `qxctl` invokes these registered operations through `symphony.knowledge.engine-process.v1` [knowledge/skvi/SPEC.md:97-101](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/SPEC.md?plain=1#L97-L101).

Commands such as `qxctl skvi inspect`, `qxctl skvi check`, `qxctl skvi propose`, and `qxctl skvi project` bind directly to the vector capabilities exposed by the engine, verifying installation receipts, validating entry digests, and enforcing strict process deadlines [tools/qxctl/cmd/qxctl/command_manifest_test.go:113-160](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/command_manifest_test.go#L113-L160).

Sources: [knowledge/skvi/INDEX.md:65-74](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/INDEX.md?plain=1#L65-L74), [knowledge/skvi/SPEC.md:97-101](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/SPEC.md?plain=1#L97-L101), [tools/qxctl/cmd/qxctl/command_manifest_test.go:113-160](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/command_manifest_test.go#L113-L160)
