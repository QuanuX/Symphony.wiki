<!-- Generated from QuanuX/Symphony DeepWiki. Edit the source documentation for lasting changes. -->

# Testing, Qualification and CI

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/codeql.yml](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/codeql.yml)
- [.github/workflows/mvp-dependencies.yml](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/mvp-dependencies.yml)
- [modules/secure-identity-access-governance/platform/linux-node-keyring/CMakeLists.txt](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/platform/linux-node-keyring/CMakeLists.txt)
- [modules/secure-identity-access-governance/platform/linux-node-keyring/tests/fixture/ownership_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/platform/linux-node-keyring/tests/fixture/ownership_test.go)
- [tests/release-qualification/README.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/README.md)
- [tests/release-qualification/go-runner.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/go-runner.go)
- [tests/release-qualification/go-runner_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/go-runner_test.go)
- [tests/release-qualification/manifest.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/manifest.json)

</details>



The `tests/` tree and GitHub Actions CI pipelines provide comprehensive validation, release qualification, security analysis, and delivery verification for QuanuX Symphony. The test infrastructure ensures that every native component, Go module, and Swift package conforms to strict dependency closures, security boundaries, and runtime specifications prior to distribution or deployment.

For details on the release qualification harness, see [Release Qualification Harness](https://github.com/QuanuX/Symphony/wiki/DeepWiki-Release-Qualification-Harness). For launch acceptance gates, see [Launch Acceptance and Delivery Verification](https://github.com/QuanuX/Symphony/wiki/DeepWiki-Launch-Acceptance-and-Delivery-Verification). For beta readiness operations, see [Beta Readiness and Launch Operations](https://github.com/QuanuX/Symphony/wiki/DeepWiki-Beta-Readiness-and-Launch-Operations). For CI pipeline definitions and CodeQL security analysis, see [CI Workflows and CodeQL Security Analysis](https://github.com/QuanuX/Symphony/wiki/DeepWiki-CI-Workflows-and-CodeQL-Security-Analysis).

Sources: [`tests/release-qualification/manifest.json:1-15`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/manifest.json#L1-L15), [`tests/release-qualification/README.md:1-5`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/README.md?plain=1#L1-L5)

---

## Pipeline and Test Architecture Overview

The testing and qualification architecture connects the declarative manifest definitions with execution runners, CI matrix jobs, and static analysis scanners. 

### Diagram: Symphony CI and Qualification Pipeline

```mermaid
graph TD
    subgraph NaturalLanguage["Natural Language Space"]
        PR["Pull Request / Push Event"] --> WorkflowSelection["Select CI Workflow Matrix"]
        WorkflowSelection --> DependencyGate["Verify MVP Dependency Map"]
        WorkflowSelection --> NativeExecution["Execute Native CTests & Suites"]
        WorkflowSelection --> CodeQLScan["Run CodeQL Static Analysis"]
    end

    subgraph CodeEntitySpace["Code Entity Space"]
        DependencyGate --> CMakeVerify["cmake -P tests/mvp-dependencies/verify.cmake"]
        NativeExecution --> Manifest["tests/release-qualification/manifest.json"]
        Manifest --> GoRunner["tests/release-qualification/go-runner.go"]
        CodeQLScan --> CodeQLWorkflow[".github/workflows/codeql.yml"]
    end

    DependencyGate --- CMakeVerify
    NativeExecution --- Manifest
    Manifest --- GoRunner
    CodeQLScan --- CodeQLWorkflow
```

Sources: [`tests/release-qualification/manifest.json:1-15`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/manifest.json#L1-L15), [`.github/workflows/mvp-dependencies.yml:1-35`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/mvp-dependencies.yml#L1-L35), [`.github/workflows/codeql.yml:1-45`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/codeql.yml#L1-L45), [`tests/release-qualification/go-runner.go:1-41`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/go-runner.go#L1-L41)

---

## 8.1 Release Qualification Harness

The release qualification harness defines functional release-qualification gates layered on the installed dependency projection (`tests/release-qualification/manifest.json`). It covers component roots, native CTests, and process suites without physical hardware dependencies or live service authorizations.

The harness uses `go-runner.go` to enforce test participation, retain independent evidence per suite, and reject unclassified skips or missing required tests.

For complete details on manifest suites, runner modes, evidence files, and Swift test integration, see [Release Qualification Harness](https://github.com/QuanuX/Symphony/wiki/DeepWiki-Release-Qualification-Harness).

Sources: [`tests/release-qualification/manifest.json:1-25`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/manifest.json#L1-L25), [`tests/release-qualification/README.md:1-15`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/README.md?plain=1#L1-L15), [`tests/release-qualification/go-runner.go:1-41`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/go-runner.go#L1-L41)

---

## 8.2 Launch Acceptance and Delivery Verification

Launch acceptance and delivery verification establishes strict rules for candidate-host extraction, delivery-set modes, acceptance gates, and release planning (`tests/launch-acceptance/`). It validates package relocatability, dependency graph closures, and receipt-owned file integrity before operational release admission.

For details on `delivery-set.go`, acceptance gate logic, `plan.json` generation, and release gate doctrines, see [Launch Acceptance and Delivery Verification](https://github.com/QuanuX/Symphony/wiki/DeepWiki-Launch-Acceptance-and-Delivery-Verification).

Sources: [`.github/workflows/codeql.yml:100-130`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/codeql.yml#L100-L130), [`tests/release-qualification/README.md:30-38`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/README.md?plain=1#L30-L37)

---

## 8.3 Beta Readiness and Launch Operations

Beta readiness and launch operations manage execution records, validation dossiers, and operational authorization (`tests/public-beta/`, `tests/beta-readiness/`). They ensure that components meet rigorous functional boundaries and schema compliance before transitioning to public beta or production deployment phases.

For information on validation dossiers, `launch-tasks.json`, and authorization retention policies, see [Beta Readiness and Launch Operations](https://github.com/QuanuX/Symphony/wiki/DeepWiki-Beta-Readiness-and-Launch-Operations).

Sources: [`.github/workflows/codeql.yml:100-125`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/codeql.yml#L100-L125)

---

## 8.4 CI Workflows and CodeQL Security Analysis

GitHub Actions workflows coordinate automated builds, platform matrices (`ubuntu-24.04`, `ubuntu-26.04`, `ubuntu-24.04-arm`, `macos-15`), and static security analysis via CodeQL (`.github/workflows/codeql.yml`, `.github/workflows/mvp-dependencies.yml`). CodeQL performs deep semantic queries (`security-extended`) across C/C++, Go, Swift, and Actions codebases, utilizing manual build modes and artifact evidence collection.

### Diagram: CodeQL and Workflow Architecture

```mermaid
graph TD
    subgraph NaturalLanguage["Natural Language Space"]
        Trigger["Workflow Trigger (Push / PR / Schedule)"] --> MatrixBuild["Matrix Platform Build & Extraction"]
        MatrixBuild --> SecurityScan["CodeQL Security-Extended Query Execution"]
        SecurityScan --> EvidenceUpload["Evidence Collection & SARIF Upload"]
    end

    subgraph CodeEntitySpace["Code Entity Space"]
        Trigger --> GithubWorkflow[".github/workflows/codeql.yml"]
        MatrixBuild --> SetupGo[".github/setup-go"]
        SecurityScan --> CodeQLInit["github/codeql-action/init"]
        EvidenceUpload --> CollectEvidence[".github/codeql/collect_evidence.go"]
    end

    Trigger --- GithubWorkflow
    MatrixBuild --- SetupGo
    SecurityScan --- CodeQLInit
    EvidenceUpload --- CollectEvidence
```

For detailed specifications on platform runners, build modes, evidence retention, and module-specific workflows, see [CI Workflows and CodeQL Security Analysis](https://github.com/QuanuX/Symphony/wiki/DeepWiki-CI-Workflows-and-CodeQL-Security-Analysis).

Sources: [`.github/workflows/codeql.yml:1-50`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/codeql.yml#L1-L50), [`.github/workflows/mvp-dependencies.yml:1-45`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/mvp-dependencies.yml#L1-L45)
