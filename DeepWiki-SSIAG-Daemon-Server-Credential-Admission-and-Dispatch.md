<!-- Generated from QuanuX/Symphony DeepWiki. Edit the source documentation for lasting changes. -->

# SSIAG Daemon: Server, Credential Admission and Dispatch

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/apple-keychain-development.yml](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/apple-keychain-development.yml)
- [modules/secure-identity-access-governance/CREDENTIAL-ADMISSION.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/CREDENTIAL-ADMISSION.md)
- [modules/secure-identity-access-governance/CREDENTIAL-DISPATCH.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/CREDENTIAL-DISPATCH.md)
- [modules/secure-identity-access-governance/CREDENTIAL-JOURNAL.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/CREDENTIAL-JOURNAL.md)
- [modules/secure-identity-access-governance/CREDENTIAL-QUALIFICATION.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/CREDENTIAL-QUALIFICATION.md)
- [modules/secure-identity-access-governance/MANIFEST.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/MANIFEST.md)
- [modules/secure-identity-access-governance/README.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/README.md)
- [modules/secure-identity-access-governance/internal/credential/admission.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/credential/admission.go)
- [modules/secure-identity-access-governance/internal/credential/admission_store.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/credential/admission_store.go)
- [modules/secure-identity-access-governance/internal/credential/admission_store_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/credential/admission_store_test.go)
- [modules/secure-identity-access-governance/internal/credential/dispatch.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/credential/dispatch.go)
- [modules/secure-identity-access-governance/internal/credential/dispatch_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/credential/dispatch_test.go)
- [modules/secure-identity-access-governance/internal/credential/journal.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/credential/journal.go)
- [modules/secure-identity-access-governance/internal/credential/journal_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/credential/journal_test.go)
- [modules/secure-identity-access-governance/internal/credential/journal_unix.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/credential/journal_unix.go)
- [modules/secure-identity-access-governance/internal/credential/journal_unsupported.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/credential/journal_unsupported.go)
- [modules/secure-identity-access-governance/internal/credential/outcome.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/credential/outcome.go)
- [modules/secure-identity-access-governance/internal/foundationlifecycle/audit_process_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/foundationlifecycle/audit_process_test.go)
- [modules/secure-identity-access-governance/internal/server/server.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/server/server.go)
- [modules/secure-identity-access-governance/internal/stavproducer/producer.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/stavproducer/producer.go)
- [modules/secure-identity-access-governance/internal/supervision/supervision.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/supervision/supervision.go)
- [modules/ssiag-provider-macos-keychain/Development/.gitignore](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/ssiag-provider-macos-keychain/Development/.gitignore)
- [modules/ssiag-provider-macos-keychain/Development/Development.entitlements](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/ssiag-provider-macos-keychain/Development/Development.entitlements)
- [modules/ssiag-provider-macos-keychain/Development/KeychainQualification.xcodeproj/project.pbxproj](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/ssiag-provider-macos-keychain/Development/KeychainQualification.xcodeproj/project.pbxproj)
- [modules/ssiag-provider-macos-keychain/Development/Qualification/Package.swift](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/ssiag-provider-macos-keychain/Development/Qualification/Package.swift)
- [modules/ssiag-provider-macos-keychain/Development/Qualification/Sources/DisposableKeychainQualificationSupport/CurrentUserKeychain.swift](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/ssiag-provider-macos-keychain/Development/Qualification/Sources/DisposableKeychainQualificationSupport/CurrentUserKeychain.swift)
- [modules/ssiag-provider-macos-keychain/Development/Qualification/Sources/DisposableKeychainQualificationSupport/DevelopmentQualification.swift](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/ssiag-provider-macos-keychain/Development/Qualification/Sources/DisposableKeychainQualificationSupport/DevelopmentQualification.swift)
- [modules/ssiag-provider-macos-keychain/Development/Qualification/Sources/DisposableKeychainQualificationSupport/DisposableKeychainItem.swift](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/ssiag-provider-macos-keychain/Development/Qualification/Sources/DisposableKeychainQualificationSupport/DisposableKeychainItem.swift)
- [modules/ssiag-provider-macos-keychain/Development/Qualification/Sources/SymphonyKeychainQualification/main.swift](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/ssiag-provider-macos-keychain/Development/Qualification/Sources/SymphonyKeychainQualification/main.swift)
- [modules/stav-append-authority/SPEC.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/stav-append-authority/SPEC.md)
- [modules/stav-append-authority/internal/foundation/transaction.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/stav-append-authority/internal/foundation/transaction.go)
- [modules/stav-append-authority/internal/lifecycle/enrollment_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/stav-append-authority/internal/lifecycle/enrollment_test.go)
- [modules/stav-append-authority/internal/supervision/supervision.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/stav-append-authority/internal/supervision/supervision.go)

</details>



## Purpose and Scope

The Symphony Secure Identity and Access Governance (SSIAG) daemon is a Go-only, independently installable foundation providing Unix socket peer authentication, deny-by-default policy grant evaluation, protected admission storage, secure one-shot credential dispatch, and durable journaling linked to the STAV append-only authority [modules/secure-identity-access-governance/README.md:1-5](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/README.md?plain=1#L1-L5). This page details the implementation of the SSIAG server loop, peer identity resolution, the `AdmissionRegistry` storage engine, the cgo-free dispatcher, the request/outcome journal, and service supervision.

Sources: `[modules/secure-identity-access-governance/README.md:1-5](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/README.md?plain=1#L1-L5)`

---

## Unix Socket Peer Authentication & Server

The SSIAG daemon listens exclusively on private Unix domain sockets restricted by filesystem permissions. Upon connection, the server extracts kernel-authenticated peer credentials (PID, UID, GID) using operating system socket options (`SO_PEERCRED` on Linux, `LOCAL_PEERCRED` on Darwin). Fabricated peer attributes or unmapped user contexts are strictly rejected.

```mermaid
graph TD
    Client["ClientProcess"] -->|Connects| UnixSocket["UnixDomainSocket"]
    UnixSocket -->|Accepts| Server["ServerProcess"]
    Server -->|ExtractsKernelCredentials| PeerAuth["PeerAuthEngine"]
    PeerAuth -->|ValidatesUID_GID_PID| AuthSuccess["AuthenticatedSession"]

    subgraph "Code Entity Space"
        Server
        PeerAuth
    end
```
*Figure 1: Unix socket connection and kernel peer authentication flow.*

Sources: `[modules/secure-identity-access-governance/README.md:1-5](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/README.md?plain=1#L1-L5), [modules/secure-identity-access-governance/CREDENTIAL-ADMISSION.md:86-87](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/CREDENTIAL-ADMISSION.md?plain=1#L86-L87)`

---

## Credential Admission Store and Policy Grants

The internal admission store (`AdmissionRegistry`) manages the mappings between authenticated subjects, targets, leases, and native provider generations [modules/secure-identity-access-governance/CREDENTIAL-ADMISSION.md:5-11](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/CREDENTIAL-ADMISSION.md?plain=1#L5-L11).

### Registry Specifications and Constraints
* **Immutable TOPS Binding**: A single canonical lowercase UUID owns the registry instance [modules/secure-identity-access-governance/README.md:11](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/README.md?plain=1#L11).
* **Capacity and Limits**: Enforces a maximum of 64 active entries and a 1 MiB serialized snapshot size. Overflow rejects complete replacements without mutating durable storage [modules/secure-identity-access-governance/CREDENTIAL-ADMISSION.md:30-34](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/CREDENTIAL-ADMISSION.md?plain=1#L30-L34).
* **CAS Replacement**: `Replace` operates as a trusted owner-only complete-snapshot Compare-And-Swap (CAS) mechanism. Revisions start at 1 and advance monotonically [modules/secure-identity-access-governance/CREDENTIAL-ADMISSION.md:37-39](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/CREDENTIAL-ADMISSION.md?plain=1#L37-L39).

```mermaid
graph TD
    Client["ClientRequest"] -->|SubmitReplacement| Store["AdmissionRegistry"]
    Store -->|VerifyAuthorityDigest| AuthCheck["AuthorityValidation"]
    AuthCheck -->|CheckCapacityAndLimits| LimitCheck["SizeAndCountLimit"]
    LimitCheck -->|AtomicRenameAndSync| DiskStore["credential-admission/active.json"]

    subgraph "Code Entity Space"
        Store["AdmissionRegistry"]
        DiskStore["active.json"]
    end
```
*Figure 2: Protected persistence and CAS replacement pipeline for admission snapshots.*

Sources: `[modules/secure-identity-access-governance/CREDENTIAL-ADMISSION.md:5-11](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/CREDENTIAL-ADMISSION.md?plain=1#L5-L11), [modules/secure-identity-access-governance/CREDENTIAL-ADMISSION.md:30-45](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/CREDENTIAL-ADMISSION.md?plain=1#L30-L45)`

---

## Dispatch and One-Shot Delivery

The cgo-free dispatcher orchestrates secure credential usage by binding kernel peer verification, current policy evaluation, and native backend constraints [modules/secure-identity-access-governance/CREDENTIAL-QUALIFICATION.md:15-24](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/CREDENTIAL-QUALIFICATION.md?plain=1#L15-L24).

### Dispatch Lifecycle Steps
1. **Peer Validation**: Enforces exact match of the kernel-mapped peer against the authorized subject profile [modules/secure-identity-access-governance/CREDENTIAL-ADMISSION.md:86-87](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/CREDENTIAL-ADMISSION.md?plain=1#L86-L87).
2. **Snapshot Pinning**: Acquires a non-queuing snapshot read pin to match subject, target, UID/GID, exact reference, and byte ceiling [modules/secure-identity-access-governance/CREDENTIAL-ADMISSION.md:88-89](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/CREDENTIAL-ADMISSION.md?plain=1#L88-L89).
3. **Native Backend Admission**: Binds native execution to the caller context, request deadline, and lease expiry without reading key material into framework memory [modules/secure-identity-access-governance/CREDENTIAL-ADMISSION.md:90-93](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/CREDENTIAL-ADMISSION.md?plain=1#L90-L93).
4. **Execution and Resource Release**: Guarantees idempotent resource release on all execution paths, canceling contexts and dropping state pins [modules/secure-identity-access-governance/CREDENTIAL-QUALIFICATION.md:21-23](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/CREDENTIAL-QUALIFICATION.md?plain=1#L21-L23), `[modules/secure-identity-access-governance/CREDENTIAL-ADMISSION.md:104-108](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/CREDENTIAL-ADMISSION.md?plain=1#L104-L108)`.

Sources: `[modules/secure-identity-access-governance/CREDENTIAL-QUALIFICATION.md:15-24](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/CREDENTIAL-QUALIFICATION.md?plain=1#L15-L24), [modules/secure-identity-access-governance/CREDENTIAL-ADMISSION.md:86-108](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/CREDENTIAL-ADMISSION.md?plain=1#L86-L108)`

---

## Journal, Outcomes, and STAV Commitments

Durable operations rely on a separate request journal with an 8 KiB record limit, maintaining clear boundaries between pre-mutation intent receipts and observed outcome receipts [modules/secure-identity-access-governance/README.md:47](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/README.md?plain=1#L47), `[modules/secure-identity-access-governance/CREDENTIAL-ADMISSION.md:57-65](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/CREDENTIAL-ADMISSION.md?plain=1#L57-L65)`.

* **Intent and Evidence**: The journal stores nonsecret one-shot bindings and distinct provider-outcome audit request IDs prior to state mutation [modules/secure-identity-access-governance/CREDENTIAL-QUALIFICATION.md:20-22](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/CREDENTIAL-QUALIFICATION.md?plain=1#L20-L22).
* **Crash Recovery**: Missing acknowledgements or receipt persistence require reconciliation; fresh authorization replays the safe candidate without re-accessing the credential provider [modules/secure-identity-access-governance/CREDENTIAL-QUALIFICATION.md:27-30](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/CREDENTIAL-QUALIFICATION.md?plain=1#L27-L30).
* **Audit Commitments**: Policy decisions are committed separately to the STAV append-only ledger [modules/secure-identity-access-governance/CREDENTIAL-QUALIFICATION.md:17-18](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/CREDENTIAL-QUALIFICATION.md?plain=1#L17-L18).

Sources: `[modules/secure-identity-access-governance/README.md:47](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/README.md?plain=1#L47), [modules/secure-identity-access-governance/CREDENTIAL-QUALIFICATION.md:17-30](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/CREDENTIAL-QUALIFICATION.md?plain=1#L17-L30), [modules/secure-identity-access-governance/CREDENTIAL-ADMISSION.md:57-65](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/CREDENTIAL-ADMISSION.md?plain=1#L57-L65)`

---

## Supervision and Process Lifecycle

SSIAG services are supervised per-TOPS instance under headless administration executed via `qxctl` [modules/secure-identity-access-governance/README.md:5](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/README.md?plain=1#L5). The supervision layer monitors daemon health, manages socket activations, coordinates start/restart sequences, and handles deferred audit commitments during bootstrap recovery phases [modules/secure-identity-access-governance/README.md:47](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/README.md?plain=1#L47) without relying on implicit provider activations or hidden side effects.

Sources: `[modules/secure-identity-access-governance/README.md:5](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/README.md?plain=1#L5), [modules/secure-identity-access-governance/README.md:47](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/README.md?plain=1#L47)`
