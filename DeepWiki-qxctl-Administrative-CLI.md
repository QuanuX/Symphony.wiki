<!-- Generated from QuanuX/Symphony DeepWiki. Edit the source documentation for lasting changes. -->

# qxctl Administrative CLI

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [knowledge/skvi/INDEX.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/INDEX.md)
- [knowledge/sov/SSH-CARRIER.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sov/SSH-CARRIER.md)
- [modules/sbv-engine/M2-M3-READINESS.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/M2-M3-READINESS.json)
- [modules/sbv-engine/M3-QUALIFICATION.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/M3-QUALIFICATION.md)
- [tools/qxctl/COMMANDS.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/COMMANDS.json)
- [tools/qxctl/FEATURES.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/FEATURES.md)
- [tools/qxctl/MANIFEST.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/MANIFEST.md)
- [tools/qxctl/cmd/qxctl/cli_help_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/cli_help_test.go)
- [tools/qxctl/cmd/qxctl/command_manifest_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/command_manifest_test.go)
- [tools/qxctl/cmd/qxctl/commands.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/commands.go)

</details>



The `qxctl` Administrative CLI is a Go-based command-line interface that serves as the canonical administrative and inspection surface for installed native engines within the QuanuX Symphony ecosystem. It operates outside the hot/warm trading path, providing local and remote orchestration, schema verification, command discovery, and state convergence.

Sources: [`tools/qxctl/MANIFEST.md:53-59`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/MANIFEST.md?plain=1#L53-L59), [`tools/qxctl/FEATURES.md:61-118`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/FEATURES.md?plain=1#L61-L118)

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        CLIUser["User CLI Request"] --> AdminCLI["qxctl Administrative Tool"]
    end
    subgraph "CodeEntitySpace"
        AdminCLI --> RootCmd["newRootCommand() tools/qxctl/cmd/qxctl/commands.go:235-245"]
        RootCmd --> CobraExec["root.ExecuteC() tools/qxctl/cmd/qxctl/commands.go:216-221"]
        CobraExec --> Registry["commandregistry.Build() tools/qxctl/internal/commandregistry/registry.go"]
    end
    RootCmd --> Subsystems["Engine & Lifecycle Subsystems"]
```
Sources: [`tools/qxctl/cmd/qxctl/commands.go:235-245`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/commands.go#L235-L245), [`tools/qxctl/cmd/qxctl/commands.go:216-221`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/commands.go#L216-L221)

## 4.1 Command Registry and CommandSpec Model

The CLI relies on a Cobra-based command tree ([`tools/qxctl/cmd/qxctl/commands.go:235-245`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/commands.go#L235-L245)) that dynamically generates structured metadata (`CommandSpec`) for runtime verification and parity checking against [`tools/qxctl/COMMANDS.json:1-41`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/COMMANDS.json#L1-L41). This ensures stable command identities, strict non-interactive invariants, and exact flag reflection across releases.

For details, see [Command Registry and CommandSpec Model](https://github.com/QuanuX/Symphony/wiki/DeepWiki-Command-Registry-and-CommandSpec-Model).

Sources: [`tools/qxctl/COMMANDS.json:1-41`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/COMMANDS.json#L1-L41), [`tools/qxctl/cmd/qxctl/commands.go:235-245`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/commands.go#L235-L245), [`tools/qxctl/cmd/qxctl/command_manifest_test.go:16-111`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/command_manifest_test.go#L16-L111)

## 4.2 Knowledge Engine Bindings and Install Receipts

The `tools/qxctl/internal/knowledgeengine` package handles the invocation of native engines with admission control, schema validation, and Receipt v2 verification ([`tools/qxctl/MANIFEST.md:83-89`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/MANIFEST.md?plain=1#L83-L89)). It coordinates engine-binding directories and verifies registry digests to ensure foreign or uncertified binaries cannot attach to the state root.

For details, see [Knowledge Engine Bindings and Install Receipts](https://github.com/QuanuX/Symphony/wiki/DeepWiki-Knowledge-Engine-Bindings-and-Install-Receipts).

Sources: [`tools/qxctl/MANIFEST.md:83-89`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/MANIFEST.md?plain=1#L83-L89)

## 4.3 Lifecycle Apply: Planning and Convergence

Lifecycle administration uses a plan/apply protocol administered by the knowledge-session-coordinator ([`tools/qxctl/cmd/qxctl/lifecycle_apply.go:1-80`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/lifecycle_apply.go#L1-L80)). It utilizes dual-slot journals, execution scopes, and compare-and-swap (CAS) semantics to safely transition host and runtime states via `qxctl knowledge.lifecycle.apply` [tools/qxctl/cmd/qxctl/command_manifest_test.go:68-68](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/command_manifest_test.go#L68).

For details, see [Lifecycle Apply: Planning and Convergence](https://github.com/QuanuX/Symphony/wiki/DeepWiki-Lifecycle-Apply-Planning-and-Convergence).

Sources: [`tools/qxctl/MANIFEST.md:76-80`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/MANIFEST.md?plain=1#L76-L80), [`tools/qxctl/cmd/qxctl/command_manifest_test.go:68-68`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/command_manifest_test.go#L68)

## 4.4 SOV Remote Carriers: SSH and Transport Profiles

Remote administration leverages sovereign (SOV) transport adapters (`sov-ssh-adapter`, `sov-stdio-adapter`) managed through `sov-transport-profile-admin` [knowledge/sov/SSH-CARRIER.md:1-15](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sov/SSH-CARRIER.md?plain=1#L1-L15). These components provide strictly controlled execution boundaries, endpoint digesting, and strict public-key validation over SSH.

For details, see [SOV Remote Carriers: SSH and Transport Profiles](https://github.com/QuanuX/Symphony/wiki/DeepWiki-SOV-Remote-Carriers-SSH-and-Transport-Profiles).

Sources: [`knowledge/sov/SSH-CARRIER.md:1-15`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sov/SSH-CARRIER.md?plain=1#L1-L15)

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        RemoteReq["Remote Execution Request"] --> SSHCarrier["SOV SSH Carrier Protocol"]
    end
    subgraph "CodeEntitySpace"
        SSHCarrier --> StdioAdapter["sov-stdio-adapter tools/sov-stdio-adapter"]
        SSHCarrier --> SSHAdapter["sov-ssh-adapter tools/sov-ssh-adapter"]
        SSHAdapter --> TargetExec["Target qxctl Dispatch"]
    end
    SSHCarrier --> SessionResult["Result Envelope & Digest Verification"]
```
Sources: [`knowledge/sov/SSH-CARRIER.md:1-35`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sov/SSH-CARRIER.md?plain=1#L1-L35)
