<!-- Generated from QuanuX/Symphony DeepWiki. Edit the source documentation for lasting changes. -->

# STAV Append Authority and Package Lifecycle

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [modules/accordare-stav-producer/INSTALL.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/accordare-stav-producer/INSTALL.md)
- [modules/accordare-stav-producer/cmd/symphony-accordare-stav-producer/main.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/accordare-stav-producer/cmd/symphony-accordare-stav-producer/main.go)
- [modules/accordare-stav-producer/cmd/symphony-accordare-stav-producer/package_reinstall_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/accordare-stav-producer/cmd/symphony-accordare-stav-producer/package_reinstall_test.go)
- [modules/accordare-stav-producer/internal/packageinstall/install_source_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/accordare-stav-producer/internal/packageinstall/install_source_test.go)
- [modules/accordare-stav-producer/internal/packageinstall/package.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/accordare-stav-producer/internal/packageinstall/package.go)
- [modules/accordare-stav-producer/internal/packageretirement/delegation_unix.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/accordare-stav-producer/internal/packageretirement/delegation_unix.go)
- [modules/accordare-stav-producer/internal/packageretirement/delegation_unix_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/accordare-stav-producer/internal/packageretirement/delegation_unix_test.go)
- [modules/accordare-stav-producer/internal/packageretirement/guard_unix.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/accordare-stav-producer/internal/packageretirement/guard_unix.go)
- [modules/accordare-stav-producer/internal/packageretirement/guard_unsupported.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/accordare-stav-producer/internal/packageretirement/guard_unsupported.go)
- [modules/secure-identity-access-governance/INSTALL.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/INSTALL.md)
- [modules/secure-identity-access-governance/cmd/symphony-ssiag/main.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/cmd/symphony-ssiag/main.go)
- [modules/secure-identity-access-governance/cmd/symphony-ssiag/package_reinstall_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/cmd/symphony-ssiag/package_reinstall_test.go)
- [modules/secure-identity-access-governance/internal/foundationlifecycle/audit_process_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/foundationlifecycle/audit_process_test.go)
- [modules/secure-identity-access-governance/internal/packageinstall/install_source_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/packageinstall/install_source_test.go)
- [modules/secure-identity-access-governance/internal/packageinstall/package.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/packageinstall/package.go)
- [modules/secure-identity-access-governance/internal/packageretirement/delegation_unix.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/packageretirement/delegation_unix.go)
- [modules/secure-identity-access-governance/internal/packageretirement/delegation_unix_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/packageretirement/delegation_unix_test.go)
- [modules/secure-identity-access-governance/internal/packageretirement/guard_unix.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/packageretirement/guard_unix.go)
- [modules/secure-identity-access-governance/internal/server/server.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/server/server.go)
- [modules/secure-identity-access-governance/internal/stavproducer/producer.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/stavproducer/producer.go)
- [modules/secure-identity-access-governance/internal/supervision/supervision.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/supervision/supervision.go)
- [modules/stav-append-authority/SPEC.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/stav-append-authority/SPEC.md)
- [modules/stav-append-authority/cmd/symphony-stav-append-authority/main.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/stav-append-authority/cmd/symphony-stav-append-authority/main.go)
- [modules/stav-append-authority/internal/foundation/transaction.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/stav-append-authority/internal/foundation/transaction.go)
- [modules/stav-append-authority/internal/lifecycle/enrollment_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/stav-append-authority/internal/lifecycle/enrollment_test.go)
- [modules/stav-append-authority/internal/packageretirement/delegation_unix.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/stav-append-authority/internal/packageretirement/delegation_unix.go)
- [modules/stav-append-authority/internal/packageretirement/delegation_unix_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/stav-append-authority/internal/packageretirement/delegation_unix_test.go)
- [modules/stav-append-authority/internal/supervision/supervision.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/stav-append-authority/internal/supervision/supervision.go)

</details>



## Purpose and Scope

This page documents the architecture and implementation of the STAV (Symphony Trace Audit Vector) append-only audit ledger, the `accordare-stav-producer` component, and the shared `packageinstall` and `packageretirement` subsystems across Symphony modules. These components enforce immutable delivery receipts, strict process identity pinning, and cryptographic delegation patterns for privileged lifecycle mutations.

Sources:
- [`modules/secure-identity-access-governance/cmd/symphony-ssiag/main.go:1-91`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/cmd/symphony-ssiag/main.go#L1-L91) [modules/secure-identity-access-governance/cmd/symphony-ssiag/main.go:1-91](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/cmd/symphony-ssiag/main.go#L1-L91)
- [`modules/accordare-stav-producer/cmd/symphony-accordare-stav-producer/main.go:1-75`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/accordare-stav-producer/cmd/symphony-accordare-stav-producer/main.go#L1-L75) [modules/accordare-stav-producer/cmd/symphony-accordare-stav-producer/main.go:1-75](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/accordare-stav-producer/cmd/symphony-accordare-stav-producer/main.go#L1-L75)

---

## 1. STAV Append-Only Audit Ledger Protocol

The STAV append-only ledger protocol (`stav-protocol-go`) provides cryptographic durability and auditing guarantees for Symphony nodes. It structures entries into immutable, hash-chained ledgers where every write requires authorization via signed or attested descriptors.

### Key Constructs and Validation
- **TOPSID Validation**: Nodes and control domains require validated TOPS (Target Operating Profile Sovereign) IDs [modules/secure-identity-access-governance/internal/packageretirement/delegation_unix.go:81](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/packageretirement/delegation_unix.go#L81).
- **Ledger Invariant**: Entries are append-only; tampering with intermediate ledger blocks breaks the cryptographic hash-chain verified by `stav-append-authority`.

Sources:
- [`modules/secure-identity-access-governance/internal/packageretirement/delegation_unix.go:19-86`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/packageretirement/delegation_unix.go#L19-L86) [modules/secure-identity-access-governance/internal/packageretirement/delegation_unix.go:19-86](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/packageretirement/delegation_unix.go#L19-L86)

---

## 2. Accordare STAV Producer Architecture

`accordare-stav-producer` (`modules/accordare-accordare-stav-producer`) bridges local system events and the STAV ledger. It runs as a supervised daemon that processes outbox intents [modules/accordare-stav-producer/cmd/symphony-accordare-stav-producer/main.go:21-29](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/accordare-stav-producer/cmd/symphony-accordare-stav-producer/main.go#L21-L29) and forwards them to the append authority.

### Execution Switchboard and Lifecycle Commands
The producer command-line interface (`main.go`) manages enrollment, installation, unenrollment, and daemon execution:

```go
func run(args []string) error {
    ...
	if args[0] != "serve" && args[0] != "enroll" && args[0] != "unenroll" && args[0] != "install" {
		packageLease, err := packageinstall.AcquireCurrentControllerUse()
		if err != nil {
			return err
		}
		defer packageLease.Close()
	}
    ...
}
```
*Cited from [modules/accordare-stav-producer/cmd/symphony-accordare-stav-producer/main.go:43-52](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/accordare-stav-producer/cmd/symphony-accordare-stav-producer/main.go#L43-L52).*

### Supervision and Configuration
`supervision.SpecFromConfig` configures the supervisor based on target scope and TOPS ID parameters [modules/accordare-stav-producer/cmd/symphony-accordare-stav-producer/main.go:92-122](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/accordare-stav-producer/cmd/symphony-accordare-stav-producer/main.go#L92-L122).

Sources:
- [`modules/accordare-stav-producer/cmd/symphony-accordare-stav-producer/main.go:1-134`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/accordare-stav-producer/cmd/symphony-accordare-stav-producer/main.go#L1-L134) [modules/accordare-stav-producer/cmd/symphony-accordare-stav-producer/main.go:1-134](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/accordare-stav-producer/cmd/symphony-accordare-stav-producer/main.go#L1-L134)

---

## 3. Shared Package Installation and Retirement Patterns

Symphony modules (including `secure-identity-access-governance` and `accordare-stav-producer`) rely on shared receipt v2 formats and lease-based package installation logic (`packageinstall`, `packageretirement`).

### Package Installation Flow

```mermaid
graph TD
    A["main.go"] -->|"runPackage"| B["packageretirement.ReadDispatch"]
    B -->|"Returns Delegation"| C["packageinstall.InstallWithDelegation"]
    C -->|"acquireInstallSourceUse"| D["packageretirement.PrepareInstall"]
    D -->|"Publish File & Receipt"| E["activatePackage"]
    E -->|"Writes Receipt v2"| F["Disk Storage"]

    style A fill:none,stroke:#000,stroke-width:2px
    style B fill:none,stroke:#000,stroke-width:2px
    style C fill:none,stroke:#000,stroke-width:2px
    style D fill:none,stroke:#000,stroke-width:2px
    style E fill:none,stroke:#000,stroke-width:2px
    style F fill:none,stroke:#000,stroke-width:2px
```
*Diagram 1: Code Entity mapping for package installation delegation.*

Sources:
- [`modules/accordare-stav-producer/internal/packageinstall/package.go:70-187`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/accordare-stav-producer/internal/packageinstall/package.go#L70-L187) [modules/accordare-stav-producer/internal/packageinstall/package.go:70-187](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/accordare-stav-producer/internal/packageinstall/package.go#L70-L187)
- [`modules/accordare-stav-producer/cmd/symphony-accordare-stav-producer/main.go:136-168`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/accordare-stav-producer/cmd/symphony-accordare-stav-producer/main.go#L136-L168) [modules/accordare-stav-producer/cmd/symphony-accordare-stav-producer/main.go:136-168](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/accordare-stav-producer/cmd/symphony-accordare-stav-producer/main.go#L136-L168)

### Delegation and Dispatch Proofs
Privileged operations (such as installations and uninstalls) can be delegated through inherited file descriptors (`rootFD`, `lockFD`, `proofFD`) validated via `packageretirement.ReadDispatch` [modules/secure-identity-access-governance/internal/packageretirement/delegation_unix.go:61-106](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/packageretirement/delegation_unix.go#L61-L106).

The `DispatchProof` structure verifies:
- Exact operation matching (`install` or `uninstall`) [modules/secure-identity-access-governance/internal/packageretirement/delegation_unix.go:81](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/packageretirement/delegation_unix.go#L81).
- Component ID and version compatibility [modules/secure-identity-access-governance/internal/packageretirement/delegation_unix.go:81](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/packageretirement/delegation_unix.go#L81).
- Root directory device and inode matching [modules/secure-identity-access-governance/internal/packageretirement/delegation_unix.go:137](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/packageretirement/delegation_unix.go#L137).
- Cryptographic ownership registry digests [modules/secure-identity-access-governance/internal/packageretirement/delegation_unix.go:81](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/packageretirement/delegation_unix.go#L81).

Sources:
- [`modules/secure-identity-access-governance/internal/packageretirement/delegation_unix.go:27-170`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/packageretirement/delegation_unix.go#L27-L170) [modules/secure-identity-access-governance/internal/packageretirement/delegation_unix.go:27-170](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/packageretirement/delegation_unix.go#L27-L170)

---

## 4. Security Fences and Privileged Lease Management

To safeguard execution environments against unauthorized modifications or binary swapping, Symphony employs strict execution locks and file descriptor duplication checks.

### Security Architecture

```mermaid
graph TD
    subgraph "Privileged Parent Process"
        P1["qxctl / Symphony CLI"] -->|"Inherits FDs"| P2["Root Lock File Descriptor"]
        P1 -->|"Inherits FDs"| P3["Dispatch Proof Pipe"]
    end

    subgraph "Child Worker Process"
        C1["packageinstall.InstallWithDelegation"] -->|"packageretirement.ReadDispatch"| C2["unix.Dup & CloseOnExec"]
        C2 -->|"Validation"| C3["Validate Root Inode & Lock State"]
        C3 -->|"Execute Mutation"| C4["Publish File via Lease"]
    end

    style P1 fill:none,stroke:#000,stroke-width:2px
    style P2 fill:none,stroke:#000,stroke-width:2px
    style P3 fill:none,stroke:#000,stroke-width:2px
    style C1 fill:none,stroke:#000,stroke-width:2px
    style C2 fill:none,stroke:#000,stroke-width:2px
    style C3 fill:none,stroke:#000,stroke-width:2px
    style C4 fill:none,stroke:#000,stroke-width:2px
```
*Diagram 2: Security fence validation flow during delegated mutations.*

### Recovery and Source Pinner Isolation
Installations verify that the calling binary matches expected hashes and avoids self-lease deadlocks [modules/secure-identity-access-governance/internal/packageinstall/package.go:165-170](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/packageinstall/package.go#L165-L170). 

```go
func acquireInstallSourceUse(executable, target string) (*packageretirement.Lease, error) {
	if filepath.Clean(executable) == target {
		return nil, nil
	}
	return AcquireRecoveryForExecutable(executable)
}
```
*Cited from [modules/secure-identity-access-governance/internal/packageinstall/package.go:165-170](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/packageinstall/package.go#L165-L170).*

Sources:
- [`modules/secure-identity-access-governance/internal/packageinstall/package.go:165-188`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/packageinstall/package.go#L165-L188) [modules/secure-identity-access-governance/internal/packageinstall/package.go:165-188](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/packageinstall/package.go#L165-L188)
- [`modules/secure-identity-access-governance/internal/packageretirement/delegation_unix.go:47-57`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/packageretirement/delegation_unix.go#L47-L57) [modules/secure-identity-access-governance/internal/packageretirement/delegation_unix.go:47-57](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/internal/packageretirement/delegation_unix.go#L47-L57)
