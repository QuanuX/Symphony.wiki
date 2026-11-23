<!-- Generated from QuanuX/Symphony DeepWiki. Edit the source documentation for lasting changes. -->

# CI Workflows and CodeQL Security Analysis

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/codeql/L21-SNAPSHOT.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/codeql/L21-SNAPSHOT.json)
- [.github/codeql/L21-TRIAGE.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/codeql/L21-TRIAGE.md)
- [.github/codeql/README.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/codeql/README.md)
- [.github/codeql/collect_evidence.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/codeql/collect_evidence.go)
- [.github/codeql/collect_evidence_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/codeql/collect_evidence_test.go)
- [.github/workflows/codeql.yml](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/codeql.yml)
- [.github/workflows/mvp-dependencies.yml](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/mvp-dependencies.yml)
- [modules/secure-identity-access-governance/platform/linux-node-keyring/CMakeLists.txt](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/platform/linux-node-keyring/CMakeLists.txt)
- [modules/secure-identity-access-governance/platform/linux-node-keyring/tests/fixture/ownership_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/platform/linux-node-keyring/tests/fixture/ownership_test.go)
- [tests/public-beta/execution/CI-REPAIR-197.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/public-beta/execution/CI-REPAIR-197.md)
- [tests/public-beta/execution/ci-repair-197-integration.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/public-beta/execution/ci-repair-197-integration.json)
- [tests/public-beta/execution/ci-repair-197.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/public-beta/execution/ci-repair-197.json)

</details>



## Purpose and Scope

This page covers the continuous integration (CI) infrastructure and static security analysis pipelines for QuanuX Symphony. It documents GitHub Actions matrix configurations, cross-platform runner environments, CodeQL build modes and evidence collection mechanisms, and module-specific workflows that enforce dependency maps, packaging receipts, and repository policies.

---

## 1. GitHub Actions CI Architecture and Matrix Workflows

The primary integration pipeline is defined in `.github/workflows/mvp-dependencies.yml`. It coordinates independent module builds, static dependency verification, and cross-platform native test execution across Ubuntu and macOS runners.

The workflow supports manual dispatch with focus options (`all`, `node-keyring`, `fixture-only`) and automated triggers on pushes and pull requests targeting `main` or `codex/**` branches [.github/workflows/mvp-dependencies.yml:1-15](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/mvp-dependencies.yml#L1-L15). Concurrency groups are configured to cancel in-progress runs for the same ref and focus selector [.github/workflows/mvp-dependencies.yml:19-22](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/mvp-dependencies.yml#L19-L22).

```mermaid
graph TD
    Trigger["GitHub Event (push, PR, dispatch)"] --> MatrixCheck["Matrix Strategy Evaluation"]
    MatrixCheck --> NodeKeyringJob["node-keyring Job (linux-node-keyring.yml)"]
    MatrixCheck --> GoGraphsJob["go-dependency-graphs Job"]
    MatrixCheck --> InstalledDepsJob["installed-dependencies Job"]

    GoGraphsJob --> GoGraphScript["tests/mvp-dependencies/go-graphs.sh"]
    GoGraphsJob --> SBVExpansion["tools/qxctl internal/knowledgeengine"]

    InstalledDepsJob --> CMakeVerify["cmake -P tests/mvp-dependencies/verify.cmake"]
    InstalledDepsJob --> RunScript["tests/mvp-dependencies/run.sh"]
    RunScript --> SBVLaunch["tests/sbv-launch-boundary/run.sh"]
    RunScript --> SNVQual["tests/snv-qualification/run.sh"]
    RunScript --> SHVQual["tests/shv-release-qualification/run.sh"]
    RunScript --> SDKDist["tests/native-sdk-distribution/run.sh"]

    classDef default stroke:#000000,fill:#ffffff;
```
*Figure 1: GitHub Actions MVP Dependency and Qualification Flow.*

Sources: [.github/workflows/mvp-dependencies.yml:1-150](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/mvp-dependencies.yml#L1-L150)

---

## 2. CodeQL Security Analysis Pipeline

Static security analysis is orchestrated via `.github/workflows/codeql.yml`. It runs scheduled scans on Tuesdays at 08:23 UTC, along with push and pull request triggers [.github/workflows/codeql.yml:3-10](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/codeql.yml#L3-L10). 

The analysis matrix covers four languages (`c-cpp`, `go`, `swift`, `actions`) across Ubuntu 24.04 and macOS 15 Intel runners [.github/workflows/codeql.yml:39-61](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/codeql.yml#L39-L61). Because Symphony's C++ modules are built independently with distinct CMake configurations, the C++ job uses source-only extraction (`CODEQL_BUILD_MODE: none`) [.github/workflows/codeql.yml:35-38](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/codeql.yml#L35-L38). Conversely, Go and Swift jobs use manual build modes (`CODEQL_BUILD_MODE: manual`), compiling workspace modules and standalone release tools explicitly after CodeQL initialization [.github/workflows/codeql.yml:38](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/codeql.yml#L38), [.github/workflows/codeql.yml:81-139](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/codeql.yml#L81-L139).

```mermaid
graph TD
    CodeQLInit["github/codeql-action/init@v4"] --> BuildGo["Go Module & Tool Compilation"]
    CodeQLInit --> BuildSwift["Swift Provider Build (modules/ssiag-provider-macos-keychain)"]
    CodeQLInit --> ScanCpp["C++ Source-Only Analysis (build-mode: none)"]

    BuildGo --> GoBuild["go build -a workspace packages & standalone tools"]
    BuildSwift --> SwiftBuild["swift build --package-path modules/ssiag-provider-macos-keychain"]

    BuildGo --> Analyze["github/codeql-action/analyze@v4"]
    BuildSwift --> Analyze
    ScanCpp --> Analyze

    Analyze --> EvidenceCollector["go run .github/codeql/collect_evidence.go"]

    classDef default stroke:#000000,fill:#ffffff;
```
*Figure 2: CodeQL Analysis and Evidence Collection Pipeline.*

Sources: [.github/workflows/codeql.yml:1-165](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/codeql.yml#L1-L165), [.github/codeql/README.md:1-50](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/codeql/README.md?plain=1#L1-L50)

---

## 3. Evidence Collection and Bounded SARIF Verification

To ensure tamper-resistant reporting without asserting blanket security clearances, the repository includes a dedicated evidence collector tool in `.github/codeql/collect_evidence.go`. 

The collector reads raw SARIF outputs, enforces strict file size boundaries (`maxSARIFBytes int64 = 256 * 1024 * 1024`) [.github/codeql/collect_evidence.go:20](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/codeql/collect_evidence.go#L20), verifies non-symlink regular file constraints using `syscall.O_NOFOLLOW` [.github/codeql/collect_evidence.go:101](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/codeql/collect_evidence.go#L101), and validates exact source commit checksums and category automation IDs [.github/codeql/collect_evidence.go:122-183](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/codeql/collect_evidence.go#L122-L183). Unit tests for the collector are implemented in `.github/codeql/collect_evidence_test.go`.

Sources: [.github/codeql/collect_evidence.go:1-188](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/codeql/collect_evidence.go#L1-L188), [.github/codeql/collect_evidence_test.go:1-172](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/codeql/collect_evidence_test.go#L1-L172)

---

## 4. Security Triage and Vulnerability State Management

Triage records for reported security alerts are maintained in `.github/codeql/L21-TRIAGE.md` with accompanying machine-readable snapshots in `.github/codeql/L21-SNAPSHOT.json`. 

The triage documentation records fixed vulnerabilities—such as integer conversion bounds checks in `modules/stav-append-authority/internal/lifecycle/enrollment.go` and buffer allocations in `modules/qxctl/internal/knowledgeengine/sbv_partitioned.go` [.github/codeql/L21-TRIAGE.md:17-18](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/codeql/L21-TRIAGE.md?plain=1#L17-L18)—alongside intentionally retained negative-permission test fixtures (such as world-writable file creation tests in `modules/knowledge-session-coordinator/tests/lifecycle_test.cpp`) [.github/codeql/L21-TRIAGE.md:28-30](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/codeql/L21-TRIAGE.md?plain=1#L28-L30) that are explicitly classified as test artifacts rather than production vulnerabilities.

Sources: [.github/codeql/L21-TRIAGE.md:1-45](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/codeql/L21-TRIAGE.md?plain=1#L1-L45), [.github/codeql/L21-SNAPSHOT.json:1-42](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/codeql/L21-SNAPSHOT.json#L1-L42)

---

## 5. Repository Policy Enforcement and CI Repair

Repository policies prohibit first-party Python implementations and runtime dependencies. As detailed in `tests/public-beta/execution/CI-REPAIR-197.md`, violations discovered during CI runs (such as Python acceptance helpers or build wrappers) are systematically migrated to Go 1.26.5 standard library implementations [.github/beta-readiness/prepare.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/beta-readiness/prepare.go). 

Companion JSON reports (`tests/public-beta/execution/ci-repair-197.json` and `ci-repair-197-integration.json`) bind exact commit hashes, file checksums, and refusal behaviors to guarantee that CI repair commits modify evidence and tooling boundaries without altering core runtime policies or granting publication authority [.github/public-beta/execution/ci-repair-197-integration.json:1-59](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/public-beta/execution/ci-repair-197-integration.json#L1-L59).

Sources: [tests/public-beta/execution/CI-REPAIR-197.md:1-61](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/public-beta/execution/CI-REPAIR-197.md?plain=1#L1-L61), [tests/public-beta/execution/ci-repair-197.json:1-100](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/public-beta/execution/ci-repair-197.json#L1-L100), [tests/public-beta/execution/ci-repair-197-integration.json:1-59](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/public-beta/execution/ci-repair-197-integration.json#L1-L59)
