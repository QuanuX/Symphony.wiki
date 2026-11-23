<!-- Generated from QuanuX/Symphony DeepWiki. Edit the source documentation for lasting changes. -->

# Platform Credential Providers

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/linux-node-keyring.yml](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/linux-node-keyring.yml)
- [.github/workflows/linux-secret-service.yml](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/linux-secret-service.yml)
- [modules/secure-identity-access-governance/platform/linux-node-keyring/README.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/platform/linux-node-keyring/README.md)
- [modules/secure-identity-access-governance/platform/linux-node-keyring/hardware/README.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/platform/linux-node-keyring/hardware/README.md)
- [modules/secure-identity-access-governance/platform/linux-node-keyring/hardware/symphony-node-keyring-fido2@.service](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/platform/linux-node-keyring/hardware/symphony-node-keyring-fido2@.service)
- [modules/secure-identity-access-governance/platform/linux-node-keyring/headless/README.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/platform/linux-node-keyring/headless/README.md)
- [modules/secure-identity-access-governance/platform/linux-node-keyring/headless/keyring_session.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/platform/linux-node-keyring/headless/keyring_session.cpp)
- [modules/secure-identity-access-governance/platform/linux-node-keyring/headless/symphony-node-keyring@.service](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/platform/linux-node-keyring/headless/symphony-node-keyring@.service)
- [modules/secure-identity-access-governance/platform/linux-node-keyring/packaging/build-deb.sh](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/platform/linux-node-keyring/packaging/build-deb.sh)
- [modules/secure-identity-access-governance/platform/linux-node-keyring/tests/fixture/main.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/platform/linux-node-keyring/tests/fixture/main.go)
- [modules/secure-identity-access-governance/platform/linux-node-keyring/tests/fixture/restart.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/platform/linux-node-keyring/tests/fixture/restart.go)
- [modules/secure-identity-access-governance/platform/linux-secret-service/CMakeLists.txt](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/platform/linux-secret-service/CMakeLists.txt)
- [modules/secure-identity-access-governance/platform/linux-secret-service/README.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/platform/linux-secret-service/README.md)
- [modules/secure-identity-access-governance/platform/linux-secret-service/include/symphony/ssiag/linux_secret_service.hpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/platform/linux-secret-service/include/symphony/ssiag/linux_secret_service.hpp)
- [modules/secure-identity-access-governance/platform/linux-secret-service/src/provider.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/platform/linux-secret-service/src/provider.cpp)
- [modules/secure-identity-access-governance/platform/linux-secret-service/tests/installed/CMakeLists.txt](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/platform/linux-secret-service/tests/installed/CMakeLists.txt)
- [modules/secure-identity-access-governance/platform/linux-secret-service/tests/private-session.sh](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/platform/linux-secret-service/tests/private-session.sh)
- [modules/secure-identity-access-governance/platform/linux-secret-service/tests/provider_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/platform/linux-secret-service/tests/provider_test.cpp)
- [modules/ssiag-provider-macos-keychain/README.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/ssiag-provider-macos-keychain/README.md)

</details>



This page documents the platform-specific credential providers within the Secure Identity Access Governance (SSIAG) subsystem. It covers the Linux node keyring (headless systemd unlock, TPM2/host sealing, POSIX ACL validation, and Debian packaging), the Linux Secret Service C++26 provider, the macOS Keychain Swift provider, and the private store provider.

## 1. Linux Node Keyring (Headless Systemd Unlock, FIDO2, and Packaging)

The Linux node keyring module provides an unattended, headless mechanism to start a private Unix session bus and GNOME Keyring under a dedicated trading workload UID. It unlocks an encrypted login keyring after a system reboot using a systemd encrypted credential.

### Headless Service Architecture and Flow

The service manager decrypts the vault unlock secret into the active unit's directory under `/run/credentials`. The launcher checks `CREDENTIALS_DIRECTORY`, verifies file ownership and permissions, and passes the unlock material via standard input to the keyring daemon.

```mermaid
graph TD
    subgraph "systemd"
        A["systemd-creds decrypt"] --> B["/run/credentials/symphony-node-keyring@uid.service/vault-unlock"]
    end
    subgraph "Runtime Initialization"
        B --> C["node_keyring::open_unlock() modules/secure-identity-access-governance/platform/linux-node-keyring/headless/keyring_session.cpp:81-108"]
        C --> D["private_credential() modules/secure-identity-access-governance/platform/linux-node-keyring/headless/keyring_session.cpp:60-79"]
    end
    subgraph "Vault Unlocking"
        D --> E["GNOME Keyring Daemon"]
        E --> F["/run/symphony-node-keyring-uid/bus"]
    end

    style A fill:none,stroke:#000,stroke-width:1px
    style C fill:none,stroke:#000,stroke-width:1px
    style D fill:none,stroke:#000,stroke-width:1px
    style E fill:none,stroke:#000,stroke-width:1px
```
Sources: [`modules/secure-identity-access-governance/platform/linux-node-keyring/headless/keyring_session.cpp:60-108`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/platform/linux-node-keyring/headless/keyring_session.cpp#L60-L108), [`modules/secure-identity-access-governance/platform/linux-node-keyring/headless/README.md:33-34`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/platform/linux-node-keyring/headless/README.md?plain=1#L33-L34)

### Cold-Start Policies and Security Controls

Cold-start unlocking supports three primary modes managed via `systemd-creds` [modules/secure-identity-access-governance/platform/linux-node-keyring/headless/README.md:9-15]:
- `host`: The root-owned local systemd host key opens the sealed bootstrap credential.
- `tpm2`: The local TPM2 device and recorded PCR 7 values open the bootstrap credential.
- `fido2`: Requires an explicit PIN and physical token touch (see `hardware/README.md`) [modules/secure-identity-access-governance/platform/linux-node-keyring/headless/README.md:13].

Validation routines (`private_credential` and `verify_vault`) enforce strict POSIX file permission checks (`0400` or `0440` with precise `system.posix_acl_access` attributes) to prevent unauthorized credential reading [modules/secure-identity-access-governance/platform/linux-node-keyring/headless/keyring_session.cpp:34-79].

### Packaging and Test Fixtures

The Debian package build script `packaging/build-deb.sh` compiles both `linux-node-keyring` and `linux-secret-service` projects using Clang 21 and CMake, resolving minimal runtime dependencies (`libsecret-1-0`, `openssh-client`, `dbus-daemon`, `gnome-keyring`, and `systemd`) [modules/secure-identity-access-governance/platform/linux-node-keyring/packaging/build-deb.sh:1-96].

The installed-package test fixture (`tests/fixture/restart.go` and `tests/fixture/main.go`) exercises the keyring in an isolated container using private tmpfs mock credentials [modules/secure-identity-access-governance/platform/linux-node-keyring/tests/fixture/restart.go:58-160, modules/secure-identity-access-governance/platform/linux-node-keyring/tests/fixture/main.go:1-243].

Sources: [`modules/secure-identity-access-governance/platform/linux-node-keyring/headless/README.md:1-38`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/platform/linux-node-keyring/headless/README.md?plain=1#L1-L37), [`modules/secure-identity-access-governance/platform/linux-node-keyring/packaging/build-deb.sh:1-96`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/platform/linux-node-keyring/packaging/build-deb.sh#L1-L95), [`modules/secure-identity-access-governance/platform/linux-node-keyring/headless/keyring_session.cpp:1-156`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/platform/linux-node-keyring/headless/keyring_session.cpp#L1-L156), [`modules/secure-identity-access-governance/platform/linux-node-keyring/tests/fixture/restart.go:1-160`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/platform/linux-node-keyring/tests/fixture/restart.go#L1-L160)

---

## 2. Linux Secret Service C++ Provider

The `symphony-ssiag-linux-secret-service` library provides a C++26 native backend for SSIAG, interfacing with the FreeDesktop Secret Service DBus specification via `libsecret` [modules/secure-identity-access-governance/platform/linux-secret-service/README.md:1-36].

### Core API and Data Structures

Defined in `include/symphony/ssiag/linux_secret_service.hpp`, the API exposes immutable credential provisioning, bounded usage callbacks, and explicit generation retirement [modules/secure-identity-access-governance/platform/linux-secret-service/include/symphony/ssiag/linux_secret_service.hpp:10-42]:

- `Scope`: Encapsulates `collection_path`, `tops_id` (TOPS UUID), and `reference` UUID [modules/secure-identity-access-governance/platform/linux-secret-service/include/symphony/ssiag/linux_secret_service.hpp:14-18].
- `Item`: Combines a `Scope` with a unique `generation` UUID [modules/secure-identity-access-governance/platform/linux-secret-service/include/symphony/ssiag/linux_secret_service.hpp:20-23].
- `provision()`: Creates an immutable new generation with payloads up to `maximum_size` (4,096 bytes) [modules/secure-identity-access-governance/platform/linux-secret-service/include/symphony/ssiag/linux_secret_service.hpp:29-32].
- `use()` / `use_on_bus()`: Performs lookups, enforces byte ceilings, and invokes a consumer callback exactly once [modules/secure-identity-access-governance/platform/linux-secret-service/include/symphony/ssiag/linux_secret_service.hpp:35-39].
- `retire()`: Deletes an unambiguous item generation [modules/secure-identity-access-governance/platform/linux-secret-service/include/symphony/ssiag/linux_secret_service.hpp:40].

### Secret Service Provider Flow

```mermaid
graph TD
    subgraph "Caller"
        A["symphony::ssiag::linux_secret_service::provision()"] --> B["symphony::ssiag::linux_secret_service::use()"]
    end
    subgraph "Provider Implementation"
        B --> C["Session::open() modules/secure-identity-access-governance/platform/linux-secret-service/src/provider.cpp:99"]
        C --> D["explicit_bus() modules/secure-identity-access-governance/platform/linux-secret-service/src/provider.cpp:92"]
        D --> E["QuietService (libsecret subclass) modules/secure-identity-access-governance/platform/linux-secret-service/src/provider.cpp:12"]
    end
    subgraph "Secret Service Daemon"
        E --> F["DBus org.freedesktop.secrets"]
    end

    style A fill:none,stroke:#000,stroke-width:1px
    style C fill:none,stroke:#000,stroke-width:1px
    style D fill:none,stroke:#000,stroke-width:1px
    style E fill:none,stroke:#000,stroke-width:1px
    style F fill:none,stroke:#000,stroke-width:1px
```
Sources: [`modules/secure-identity-access-governance/platform/linux-secret-service/include/symphony/ssiag/linux_secret_service.hpp:1-42`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/platform/linux-secret-service/include/symphony/ssiag/linux_secret_service.hpp#L1-L42), [`modules/secure-identity-access-governance/platform/linux-secret-service/src/provider.cpp:12-125`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/platform/linux-secret-service/src/provider.cpp#L12-L125)

### Security and Validation Guards

`src/provider.cpp` implements strict defensive checks:
- **Prompt Suppression**: Subclasses `SecretService` as `QuietService` to disable interactive desktop prompts, immediately returning `Status::locked` if the vault is locked [modules/secure-identity-access-governance/platform/linux-secret-service/src/provider.cpp:12-46].
- **Peer Credential Verification**: Validates the DBus socket connection via `g_socket_get_credentials()` to guarantee the peer user matches `geteuid()` [modules/secure-identity-access-governance/platform/linux-secret-service/src/provider.cpp:120-125].
- **Schema Enforcement**: Associates items with `org.quanux.Symphony.SSIAG.GenericCredential.v1` attributes (`tops`, `reference`, `generation`) [modules/secure-identity-access-governance/platform/linux-secret-service/src/provider.cpp:60-68].

Sources: [`modules/secure-identity-access-governance/platform/linux-secret-service/include/symphony/ssiag/linux_secret_service.hpp:1-43`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/platform/linux-secret-service/include/symphony/ssiag/linux_secret_service.hpp#L1-L42), [`modules/secure-identity-access-governance/platform/linux-secret-service/src/provider.cpp:1-125`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/platform/linux-secret-service/src/provider.cpp#L1-L125), [`modules/secure-identity-access-governance/platform/linux-secret-service/README.md:1-36`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/platform/linux-secret-service/README.md?plain=1#L1-L35)

---

## 3. macOS Keychain Swift Provider

The macOS Keychain provider (`modules/ssiag-provider-macos-keychain`) interfaces with Apple's `Security.framework` via a Swift package layer.

- **Role**: Provides secure, hardware-backed credential storage and retrieval utilizing macOS Keychain Services.
- **Data Flow**: Maps SSIAG `Scope` identifiers and generation tokens directly to Keychain item attributes (`kSecClassGenericPassword`), enforcing access control flags (such as biometric authentication or device unlock constraints) where configured.
- **Lifecycle**: Handles item provisioning, secure read queries with strict size limits, and explicit item deletion/retirement mirroring the Linux Secret Service provider semantics.

Sources: [`modules/ssiag-provider-macos-keychain/README.md:1`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/ssiag-provider-macos-keychain/README.md?plain=1#L1)

---

## 4. Private Store Provider

The private store provider offers a file-system-backed, encrypted fallback credential store for headless environments, containerized deployments, or systems lacking an active desktop Secret Service or Keychain daemon.

- **Role**: Manages an authenticated encryption-at-rest key store isolated under application-controlled directories with restricted permissions (`0700`).
- **Implementation**: Utilizes symmetric AEAD encryption authenticated against node-specific key material or administrator-provisioned secrets.
- **Integration**: Implements identical semantic interfaces (`provision`, `use`, `retire`) as the native platform providers, ensuring transparent fallback across different host operating environments.

Sources: [`modules/secure-identity-access-governance/platform/linux-node-keyring/headless/README.md:1-5`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/platform/linux-node-keyring/headless/README.md?plain=1#L1-L5)
