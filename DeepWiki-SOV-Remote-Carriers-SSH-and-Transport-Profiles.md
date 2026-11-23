<!-- Generated from QuanuX/Symphony DeepWiki. Edit the source documentation for lasting changes. -->

# SOV Remote Carriers: SSH and Transport Profiles

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/transport-profiles.yml](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/transport-profiles.yml)
- [knowledge/sov/MANIFEST.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sov/MANIFEST.md)
- [knowledge/sov/SSH-PROFILE-CARRIER.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sov/SSH-PROFILE-CARRIER.md)
- [tools/qxctl/cmd/qxctl/sov.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/sov.go)
- [tools/qxctl/internal/invariantregistry/registry_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/invariantregistry/registry_test.go)
- [tools/qxctl/internal/sovremote/resources.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/sovremote/resources.go)
- [tools/qxctl/internal/sovremote/ssh_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/sovremote/ssh_test.go)
- [tools/qxctl/internal/sshprofile/store.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/sshprofile/store.go)
- [tools/sov-ssh-adapter/FEATURES.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/sov-ssh-adapter/FEATURES.md)
- [tools/sov-ssh-adapter/README.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/sov-ssh-adapter/README.md)
- [tools/sov-ssh-adapter/main.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/sov-ssh-adapter/main.go)
- [tools/sov-transport-profile-admin/INSTALL.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/sov-transport-profile-admin/INSTALL.md)
- [tools/sov-transport-profile-admin/installed_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/sov-transport-profile-admin/installed_test.go)
- [tools/sov-transport-profile-admin/internal/store/packages_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/sov-transport-profile-admin/internal/store/packages_test.go)
- [tools/sov-transport-profile-admin/internal/store/store_unix.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/sov-transport-profile-admin/internal/store/store_unix.go)

</details>



## Purpose and Scope

This page documents the Sovereign Operations Vector (SOV) remote carrier architecture within QuanuX Symphony. It covers the exact implementation of the isolated `sov-ssh-adapter`, the local process companion `sov-stdio-adapter`, the protected host administration helper `sov-transport-profile-admin`, the `qxctl sov remote` administrative CLI bindings, and the strict SSH carrier security doctrine.

Sources: [knowledge/sov/MANIFEST.md:1-52](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sov/MANIFEST.md?plain=1#L1-L52), [tools/sov-ssh-adapter/README.md:1-48](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/sov-ssh-adapter/README.md?plain=1#L1-L48)

---

## 1. SOV SSH Adapter Implementation and Doctrine

The `sov-ssh-adapter` executes a single, deterministic, authenticated SSH exchange between a controller and an admitted remote endpoint without relying on persistent control master sockets, ambient user configurations, or interactive agent shells.

### 1.1 Secure SSH Configuration Profile

The adapter constructs a hardened argument vector via `sshOptions` (`[tools/sov-ssh-adapter/main.go:29-41](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/sov-ssh-adapter/main.go#L29-L41)`), explicitly disabling all ambient configuration files (`-F none`), connection multiplexing (`-S none`), and forwarding rules (`ClearAllForwardings=yes`, `ForwardAgent=no`, `ForwardX11=no`). It binds strict identity files and temporary `known_hosts` files containing the explicit host public key digest.

```go
func sshOptions(e contract.Endpoint, known, identity string) []string {
    // ... constructs strict -o parameters and target host
}
```
Sources: [tools/sov-ssh-adapter/main.go:29-41](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/sov-ssh-adapter/main.go#L29-L41)

### 1.2 Binary Staging and Execution Modes

Depending on the endpoint specification, the adapter either stages a temporary copy of the system SSH binary or validates a protected system path (`[tools/sov-ssh-adapter/main.go:115-146](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/sov-ssh-adapter/main.go#L115-L146)`).

```
+-----------------------------------+
| sov-ssh-adapter                   |
| [tools/sov-ssh-adapter/main.go]   |
+-----------------------------------+
                 |
                 v (Check SSH Execution Mode)
        +------------------+
        |                  |
        v                  v
[stage_copy]      [protected_system_path]
        |                  |
        v                  v
[os.OpenFile & Hash]  [protectedSystemPath()]
        |                  |
        +--------+---------+
                 |
                 v
        [exec.CommandContext]
                 |
                 v
       [Remote OpenSSH Binary]
```
Sources: [tools/sov-ssh-adapter/main.go:115-146](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/sov-ssh-adapter/main.go#L115-L146), [tools/sov-ssh-adapter/main.go:152-168](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/sov-ssh-adapter/main.go#L152-L168)

Sources: [tools/sov-ssh-adapter/main.go:29-168](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/sov-ssh-adapter/main.go#L29-L168)

---

## 2. `qxctl sov remote` Command Integration and Templates

The Go-based administrative CLI (`qxctl`) provides introspection, planning, assessment, and dispatch capabilities for SOV remote operations.

### 2.1 Command Structure and Registrations

The root SOV command hierarchy is constructed in `newSOVCommand` (`[tools/qxctl/cmd/qxctl/sov.go:15-25](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/sov.go#L15-L25)`), attaching remote subcommands (`plan`, `assess`, `schema`, `template`, `invoke`, `ssh-endpoint`, `ssh-invoke`) along with command specifications and feature bindings.

```go
func newSOVCommand() *cobra.Command {
	root := structural("sov", errUsageOnly)
	remote := structural("remote", errUsageOnly)
	for _, op := range []string{"plan", "assess", "schema", "template"} {
		remote.AddCommand(newSOVRemoteLeaf(op))
	}
	remote.AddCommand(newSOVInvoke())
	remote.AddCommand(newSOVSSH("ssh-endpoint"), newSOVSSH("ssh-invoke"))
	root.AddCommand(remote, newSOVTarget(), newSOVCloudflare(), newSOVTransport())
	return root
}
```
Sources: [tools/qxctl/cmd/qxctl/sov.go:15-25](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/sov.go#L15-L25)

### 2.2 Templates and Schema Specifications

Templates and schemas for remote handoffs are generated via `Template` and `Schema` functions (`[tools/qxctl/internal/sovremote/resources.go:15-86](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/sovremote/resources.go#L15-L86)`). These provide exact structural blueprints (such as `ssh_endpoint`, `ssh_invoke`, and `ssh_profile_selection`) ensuring strict schema parity.

Sources: [tools/qxctl/internal/sovremote/resources.go:15-86](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/sovremote/resources.go#L15-L86)

---

## 3. Protected Transport Profiles (`sov-transport-profile-admin`)

Managed under `knowledge/sov/transport-profiles/MANIFEST.md` and implemented in `tools/sov-transport-profile-admin`, protected transport profile administration delegates privileged mutations to a root-owned single-link binary (`sov-transport-profile-admin`) invoked via `sudo -n`.

### 3.1 Store Initialization and Ancestry Verification

The store initialization logic (`Store.Open`) validates protected ancestry, root ownership, and scope records (`[tools/sov-transport-profile-admin/internal/store/store_unix.go:68-104](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/sov-transport-profile-admin/internal/store/store_unix.go#L68-L104)`).

```go
func Open(scope c.Scope, audit Submit) (*Store, error) {
	if !c.ValidScope(scope) {
		return nil, c.ErrBinding
	}
	d, e := openProtected(filepath.Join(Root(), scope.HostID, scope.TOPSID))
	if e != nil {
		return nil, e
	}
    // ... verifies scope.json and child directories
}
```
Sources: [tools/sov-transport-profile-admin/internal/store/store_unix.go:68-104](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/sov-transport-profile-admin/internal/store/store_unix.go#L68-L104)

### 3.2 Audit Integration and Package Verification

Protected profile mutations require kernel-authenticated Unix IPC connections to the local SSIAG daemon and commit exact STAV candidate receipts (`[tools/sov-transport-profile-admin/installed_test.go:104-125](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/sov-transport-profile-admin/installed_test.go#L104-L125)`). Package closure verification ensures that downloaded transport packages match their expected Install Receipt v2 and file digests (`[tools/sov-transport-profile-admin/internal/store/packages_test.go:130-158](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/sov-transport-profile-admin/internal/store/packages_test.go#L130-L158)`).

```
+-------------------------------------------------------+
| Installed Helper Process                              |
| [tools/sov-transport-profile-admin/installed_test.go] |
+-------------------------------------------------------+
                           |
                           v (Unix IPC / Socket)
+-------------------------------------------------------+
| Local SSIAG Daemon & STAV Audit Append Sink           |
| [/run/symphony/<TOPS>/ssiag/ssiag.sock]               |
+-------------------------------------------------------+
                           |
                           v (Commit Candidate Receipt)
+-------------------------------------------------------+
| Published Transport Profile & Store State             |
| [/var/lib/symphony/sov/transport-profiles]            |
+-------------------------------------------------------+
```
Sources: [tools/sov-transport-profile-admin/installed_test.go:104-125](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/sov-transport-profile-admin/installed_test.go#L104-L125), [tools/sov-transport-profile-admin/internal/store/packages_test.go:130-158](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/sov-transport-profile-admin/internal/store/packages_test.go#L130-L158)

Sources: [tools/sov-transport-profile-admin/INSTALL.md:1-42](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/sov-transport-profile-admin/INSTALL.md?plain=1#L1-L42), [tools/sov-transport-profile-admin/installed_test.go:104-173](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/sov-transport-profile-admin/installed_test.go#L104-L173)
