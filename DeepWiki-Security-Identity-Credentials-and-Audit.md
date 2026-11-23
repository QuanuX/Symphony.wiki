<!-- Generated from QuanuX/Symphony DeepWiki. Edit the source documentation for lasting changes. -->

# Security: Identity, Credentials and Audit

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [modules/accordare-stav-producer/cmd/symphony-accordare-stav-producer/main.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/accordare-stav-producer/cmd/symphony-accordare-stav-producer/main.go)
- [modules/accordare-stav-producer/cmd/symphony-accordare-stav-producer/package_reinstall_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/accordare-stav-producer/cmd/symphony-accordare-stav-producer/package_reinstall_test.go)
- [modules/accordare-stav-producer/internal/packageinstall/install_source_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/accordare-stav-producer/internal/packageinstall/install_source_test.go)
- [modules/accordare-stav-producer/internal/packageinstall/package.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/accordare-stav-producer/internal/packageinstall/package.go)
- [modules/secure-identity-access-governance/CREDENTIAL-DISPATCH.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/CREDENTIAL-DISPATCH.md)
- [modules/secure-identity-access-governance/CREDENTIAL-JOURNAL.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/CREDENTIAL-JOURNAL.md)
- [modules/secure-identity-access-governance/MANIFEST.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/MANIFEST.md)
- [modules/secure-identity-access-governance/cmd/symphony-ssiag/main.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/cmd/symphony-ssiag/main.go)
- [modules/secure-identity-access-governance/cmd/symphony-ssiag/package_reinstall_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/cmd/symphony-ssiag/package_reinstall_test.go)
- [modules/secure-identity-access-governance/internal/credential/dispatch.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/credential/dispatch.go)
- [modules/secure-identity-access-governance/internal/credential/dispatch_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/credential/dispatch_test.go)
- [modules/secure-identity-access-governance/internal/credential/journal.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/credential/journal.go)
- [modules/secure-identity-access-governance/internal/credential/journal_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/credential/journal_test.go)
- [modules/secure-identity-access-governance/internal/credential/outcome.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/credential/outcome.go)
- [modules/secure-identity-access-governance/internal/packageinstall/install_source_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/packageinstall/install_source_test.go)
- [modules/secure-identity-access-governance/internal/packageinstall/package.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/packageinstall/package.go)
- [modules/stav-append-authority/cmd/symphony-stav-append-authority/main.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/stav-append-authority/cmd/symphony-stav-append-authority/main.go)

</details>



## Purpose and Scope

This page provides a high-level overview of the security, identity, credentials, and audit subsystems within QuanuX Symphony. The security architecture centers on three core pillars: **SSIAG** (Secure Identity Access Governance) for local peer authentication, policy enforcement, and credential admission [modules/secure-identity-access-governance/MANIFEST.md:20-59](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/MANIFEST.md?plain=1#L20-L59); **Platform Credential Providers** for interfacing with host keyrings and secure stores; and **STAV** (Append-Only Audit Ledger and Accordare Producer) for immutable audit logging and package life-cycle guarantees [modules/secure-identity-access-governance/MANIFEST.md:31-34](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/MANIFEST.md?plain=1#L31-L34).

As a parent page, this document outlines the overarching security model and cross-component relationships. For deep technical specifications, refer to the child pages:
- [SSIAG Daemon: Server, Credential Admission and Dispatch](https://github.com/QuanuX/Symphony/wiki/DeepWiki-SSIAG-Daemon-Server-Credential-Admission-and-Dispatch)
- [Platform Credential Providers](https://github.com/QuanuX/Symphony/wiki/DeepWiki-Platform-Credential-Providers)
- [STAV Append Authority and Package Lifecycle](https://github.com/QuanuX/Symphony/wiki/DeepWiki-STAV-Append-Authority-and-Package-Lifecycle)

Sources: [modules/secure-identity-access-governance/MANIFEST.md:20-59](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/MANIFEST.md?plain=1#L20-L59)

---

## Architecture Overview: Identity and Governance

The security layer coordinates local process execution privileges, socket-based Unix domain peer credential validation, and cryptographic audit records before exposing operational capabilities. 

```mermaid
graph TD
    subgraph "Natural Language Space: Client & Governance"
      Client["Client Application / qxctl"]
      PolicyEngine["SSIAG Policy Engine"]
      AuditLedger["STAV Append-Only Ledger"]
    end

    subgraph "Code Entity Space: Modules and Daemons"
      SSIAGMain["modules/secure-identity-access-governance/cmd/symphony-ssiag/main.go"]
      Dispatcher["modules/secure-identity-access-governance/internal/credential/dispatch.go"]
      Journal["modules/secure-identity-access-governance/internal/credential/journal.go"]
      AccordareProducer["modules/accordare-stav-producer/cmd/symphony-accordare-stav-producer/main.go"]
      StavAuthority["modules/stav-append-authority/cmd/symphony-stav-append-authority/main.go"]
    end

    Client -->|Unix Socket & Peer Auth| SSIAGMain
    SSIAGMain --> Dispatcher
    Dispatcher --> Journal
    Dispatcher --> AuditLedger
    AccordareProducer --> StavAuthority
```
*Figure 1: High-level security control and audit topology bridging natural language concepts to Symphony codebases.*

Sources: [modules/secure-identity-access-governance/cmd/symphony-ssiag/main.go:32-90](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/cmd/symphony-ssiag/main.go#L32-L90), [modules/secure-identity-access-governance/internal/credential/dispatch.go:79-94](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/credential/dispatch.go#L79-L94), [modules/secure-identity-access-governance/internal/credential/journal.go:28-38](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/credential/journal.go#L28-L38)

---

## 5.1 SSIAG Daemon: Server, Credential Admission and Dispatch

The Secure Identity Access Governance daemon (`symphony-ssiag`) runs as a protected Unix socket server tied to a specific TOPS (Target-host Operating Platform Specification) instance [modules/secure-identity-access-governance/MANIFEST.md:46-49](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/MANIFEST.md?plain=1#L46-L49). It implements kernel-level peer authentication on accepted connections, translating client UID/GIDs into canonical subject identities [modules/secure-identity-access-governance/MANIFEST.md:48-49](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/MANIFEST.md?plain=1#L48-L49). 

Credential requests flow through a strict state machine managed by `Dispatcher` and persisted via a dual-slot style journal (`Journal`), ensuring that audit trails are written before sensitive operations commit [modules/secure-identity-access-governance/internal/credential/dispatch.go:99-175](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/credential/dispatch.go#L99-L175), [modules/secure-identity-access-governance/internal/credential/journal.go:40-56](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/credential/journal.go#L40-L56).

For detailed coverage on Unix socket peer auth, policy grants, credential admission storage, journal states, dispatch outcomes, and daemon supervision, see [SSIAG Daemon: Server, Credential Admission and Dispatch](https://github.com/QuanuX/Symphony/wiki/DeepWiki-SSIAG-Daemon-Server-Credential-Admission-and-Dispatch).

Sources: [modules/secure-identity-access-governance/cmd/symphony-ssiag/main.go:32-90](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/cmd/symphony-ssiag/main.go#L32-L90), [modules/secure-identity-access-governance/internal/credential/dispatch.go:79-175](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/credential/dispatch.go#L79-L175), [modules/secure-identity-access-governance/internal/credential/journal.go:28-64](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/credential/journal.go#L28-L64)

---

## 5.2 Platform Credential Providers

Platform integration components abstract underlying operating system secrets and keyring facilities. These components support diverse deployment targets ranging from headless Linux environments utilizing systemd unlocks and FIDO2 tokens to desktop development environments relying on native keychains (such as macOS Keychain Swift providers and Linux Secret Service implementations).

```mermaid
graph TD
    subgraph "Natural Language Space: Secret Management"
      ProviderRegistry["Provider Registry"]
      KeyringStorage["Node Keyring & Secret Store"]
    end

    subgraph "Code Entity Space: Provider Implementation"
      SSIAGConfig["modules/secure-identity-access-governance/internal/config/"]
      ProviderManager["modules/secure-identity-access-governance/internal/provider/"]
    end

    SSIAGConfig --> ProviderManager
    ProviderManager --> ProviderRegistry
    ProviderRegistry --> KeyringStorage
```
*Figure 2: Credential provider abstraction layer mapping configuration loading to platform-specific keyrings.*

For comprehensive details on Linux node keyring configurations, headless FIDO2 packaging, secret service bindings, macOS Keychain Swift interfaces, and private store providers, see [Platform Credential Providers](https://github.com/QuanuX/Symphony/wiki/DeepWiki-Platform-Credential-Providers).

Sources: [modules/secure-identity-access-governance/cmd/symphony-ssiag/main.go:166-171](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/cmd/symphony-ssiag/main.go#L166-L171)

---

## 5.3 STAV Append Authority and Package Lifecycle

The STAV (Secure Transparent Append Verification) subsystem provides an append-only audit ledger alongside the `accordare-stav-producer` service [modules/accordare-stav-producer/cmd/symphony-accordare-stav-producer/main.go:31-75](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/accordare-stav-producer/cmd/symphony-accordare-stav-producer/main.go#L31-L75), [modules/stav-append-authority/cmd/symphony-stav-append-authority/main.go:23-57](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/stav-append-authority/cmd/symphony-stav-append-authority/main.go#L23-L57). It governs package installation (`packageinstall`) and retirement (`packageretirement`) patterns using strict lease ownership and immutable Install Receipt v2 contracts [modules/accordare-stav-producer/internal/packageinstall/package.go:24-68](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/accordare-stav-producer/internal/packageinstall/package.go#L24-L68).

For further information on `stav-protocol-go`, `accordare-stav-producer`, package lifecycle delegation patterns, and append-only audit verification, see [STAV Append Authority and Package Lifecycle](https://github.com/QuanuX/Symphony/wiki/DeepWiki-STAV-Append-Authority-and-Package-Lifecycle).

Sources: [modules/accordare-stav-producer/cmd/symphony-accordare-stav-producer/main.go:31-75](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/accordare-stav-producer/cmd/symphony-accordare-stav-producer/main.go#L31-L75), [modules/accordare-stav-producer/internal/packageinstall/package.go:24-68](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/accordare-stav-producer/internal/packageinstall/package.go#L24-L68), [modules/stav-append-authority/cmd/symphony-stav-append-authority/main.go:23-57](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/stav-append-authority/cmd/symphony-stav-append-authority/main.go#L23-L57)
