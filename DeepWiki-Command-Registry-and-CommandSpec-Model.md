<!-- Generated from QuanuX/Symphony DeepWiki. Edit the source documentation for lasting changes. -->

# Command Registry and CommandSpec Model

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [knowledge/skvi/INDEX.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/INDEX.md)
- [knowledge/sov/SSH-CARRIER.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sov/SSH-CARRIER.md)
- [modules/sbv-engine/M2-M3-READINESS.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/M2-M3-READINESS.json)
- [modules/sbv-engine/M3-QUALIFICATION.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/M3-QUALIFICATION.md)
- [modules/shv-publication-engine/tests/publication_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/shv-publication-engine/tests/publication_test.cpp)
- [tools/qxctl/COMMANDS.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/COMMANDS.json)
- [tools/qxctl/FEATURES.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/FEATURES.md)
- [tools/qxctl/MANIFEST.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/MANIFEST.md)
- [tools/qxctl/cmd/qxctl/cli_help_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/cli_help_test.go)
- [tools/qxctl/cmd/qxctl/command_manifest_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/command_manifest_test.go)
- [tools/qxctl/cmd/qxctl/command_specs.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/command_specs.go)
- [tools/qxctl/cmd/qxctl/commands.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/commands.go)

</details>



## Purpose and Scope
This page details the implementation of the `qxctl` administrative CLI command registry, the `CommandSpec` metadata model, `COMMANDS.json` manifest parity tests, stable command identities, and the dynamic help surface. `qxctl` relies on a structured Cobra-based tree combined with explicit metadata bindings to manage Symphony's administrative interface.

Sources:
- `tools/qxctl/cmd/qxctl/commands.go` [tools/qxctl/cmd/qxctl/commands.go:1-245](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/commands.go#L1-L245)
- `tools/qxctl/COMMANDS.json` [tools/qxctl/COMMANDS.json:1-41](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/COMMANDS.json#L1-L41)

---

## Cobra Tree Integration and Initialization
The administrative CLI entry point initializes a structured root Cobra command (`root`) via `newRootCommand()`, configuring silent error handling, custom help formatting, and disabling default completion behaviors [tools/qxctl/cmd/qxctl/commands.go:235-245](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/commands.go#L235-L245).

```mermaid
graph TD
    sub5["CLI Entrypoint"] --> sub6["execute(args []string)"]
    sub6 --> sub7["newRootCommand()"]
    sub7 --> sub8["structural(#quot;qxctl#quot;, errUsageOnly)"]
    sub8 --> sub9["root.SetHelpFunc(printCommandHelp)"]
    sub9 --> sub10["root.ExecuteC()"]
    
    style sub5 fill:none,stroke:#000,stroke-width:1px
    style sub6 fill:none,stroke:#000,stroke-width:1px
    style sub7 fill:none,stroke:#000,stroke-width:1px
    style sub8 fill:none,stroke:#000,stroke-width:1px
    style sub9 fill:none,stroke:#000,stroke-width:1px
    style sub10 fill:none,stroke:#000,stroke-width:1px
```

Sources:
- `tools/qxctl/cmd/qxctl/commands.go` [tools/qxctl/cmd/qxctl/commands.go:191-245](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/commands.go#L191-L245)

---

## CommandSpec Metadata Model and Identity Schema
Each administrative command mapped in `qxctl` is associated with a stable `CommandSpec` entity. Commands define explicit identifiers (`command_id` in the form of `qxcmd:symphony:...`), grammar strings, mutability status, feature bindings, input/output protocols, and result validation protocols [tools/qxctl/COMMANDS.json:10-41](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/COMMANDS.json#L10-L41).

```mermaid
graph TD
    sub11["COMMANDS.json Manifest"] --> sub12["command_id: qxcmd:symphony:commands.manifest"]
    sub11 --> sub13["command_id: qxcmd:symphony:commands.expected"]
    sub12 --> sub14["feature_bindings: ssfv:symphony:qxctl.command-registry"]
    sub13 --> sub14
    sub12 --> sub15["output_protocols: symphony.qxctl.command-registry.v1"]
    
    style sub11 fill:none,stroke:#000,stroke-width:1px
    style sub12 fill:none,stroke:#000,stroke-width:1px
    style sub13 fill:none,stroke:#000,stroke-width:1px
    style sub14 fill:none,stroke:#000,stroke-width:1px
    style sub15 fill:none,stroke:#000,stroke-width:1px
```

Sources:
- `tools/qxctl/COMMANDS.json` [tools/qxctl/COMMANDS.json:10-105](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/COMMANDS.json#L10-L105)
- `tools/qxctl/cmd/qxctl/command_specs.go` [tools/qxctl/cmd/qxctl/command_specs.go:1-90](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/command_specs.go#L1-L90)

---

## COMMANDS.json Manifest Parity and Integration Tests
Parity tests enforce that the registered Cobra command tree matches the expectations defined in structural manifests. The test suite `TestCommandRegistryCobraParityAndStableIdentity` builds the command registry from the root Cobra command and validates that total command counts, noninteractive constraints, public visibility rules, and reserved stable identifiers (such as `qxcmd:symphony:version` and `qxcmd:symphony:stav.append`) are strictly observed [tools/qxctl/cmd/qxctl/command_manifest_test.go:16-111](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/command_manifest_test.go#L16-L111).

Sources:
- `tools/qxctl/cmd/qxctl/command_manifest_test.go` [tools/qxctl/cmd/qxctl/command_manifest_test.go:16-111](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/command_manifest_test.go#L16-L111)

---

## Help Surface and Scoped Discovery
The help system dynamically inspects registered Cobra leaf nodes and ensures that public registered commands are fully represented in rendered help texts [tools/qxctl/cmd/qxctl/cli_help_test.go:12-66](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/cli_help_test.go#L12-L66). `TestCLIHelpCoversEveryPublicRegisteredLeaf` builds the expected command manifest and compares it line-by-line against rendered help buffers [tools/qxctl/cmd/qxctl/cli_help_test.go:12-40](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/cli_help_test.go#L12-L40). Sub-scope help providers (e.g., `qxctl scv --help`) filter the displayed command surface to match only valid vector-scoped subcommands [tools/qxctl/cmd/qxctl/cli_help_test.go:57-66](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/cli_help_test.go#L57-L66).

Sources:
- `tools/qxctl/cmd/qxctl/cli_help_test.go` [tools/qxctl/cmd/qxctl/cli_help_test.go:12-66](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/cli_help_test.go#L12-L66)
