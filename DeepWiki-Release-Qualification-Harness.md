<!-- Generated from QuanuX/Symphony DeepWiki. Edit the source documentation for lasting changes. -->

# Release Qualification Harness

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/duckdb-connectors.yml](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/workflows/duckdb-connectors.yml)
- [tests/mvp-dependencies/README.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/mvp-dependencies/README.md)
- [tests/release-qualification/README.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/README.md)
- [tests/release-qualification/go-runner.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/go-runner.go)
- [tests/release-qualification/go-runner_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/go-runner_test.go)
- [tests/release-qualification/manifest.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/manifest.json)
- [tests/release-qualification/native.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/native.cmake)
- [tests/release-qualification/require-go-toolchain.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/require-go-toolchain.cmake)
- [tests/release-qualification/swift-evidence-tests.sh](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/swift-evidence-tests.sh)
- [tests/release-qualification/swift-tests.sh](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/swift-tests.sh)
- [tests/release-qualification/verify-swift-evidence.sh](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/verify-swift-evidence.sh)

</details>



## Purpose and Scope
The Release Qualification Harness (`tests/release-qualification/`) provides functional release-qualification gates layered on top of the installed L05 dependency projection ([`tests/release-qualification/README.md:1-5`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/README.md?plain=1#L1-L5) [tests/release-qualification/README.md:1-5](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/README.md?plain=1#L1-L5)). It executes test selection across native components, standalone Go modules, and macOS Swift packages without performing release approval, live provider activation, or physical DGX hardware qualification [tests/release-qualification/README.md:1-5](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/README.md?plain=1#L1-L5).

Sources:
- [`tests/release-qualification/README.md:1-5`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/README.md?plain=1#L1-L5) [tests/release-qualification/README.md:1-5](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/README.md?plain=1#L1-L5)

---

## 1. The Release Qualification Manifest (`manifest.json`)
The central declarative contract for the harness is defined in `tests/release-qualification/manifest.json`. It registers 59 native component roots (58 packaged components plus authoring support), defining runtime dispositions, CTests, optional tests with explicit classifications, and installed test suites [tests/release-qualification/manifest.json:1-250](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/manifest.json#L1-L250), [tests/release-qualification/README.md:1-7](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/README.md?plain=1#L1-L7).

```mermaid
---
title: "Manifest Data Structures to Code Entities"
---
graph TD
    A["Manifest File / tests/release-qualification/manifest.json"] --> B["manifest Struct / tests/release-qualification/go-runner.go:36-41"]
    B --> C["module Struct / tests/release-qualification/go-runner.go:19-22"]
    B --> D["optionalTest Struct / tests/release-qualification/go-runner.go:23-28"]
    B --> E["suite Struct / tests/release-qualification/go-runner.go:29-35"]
    E --> F["evaluate Function / tests/release-qualification/go-runner.go:74-143"]
```

Sources:
- [`tests/release-qualification/manifest.json:1-250`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/manifest.json#L1-L250) [tests/release-qualification/manifest.json:1-250](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/manifest.json#L1-L250)
- [`tests/release-qualification/go-runner.go:19-143`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/go-runner.go#L19-L143) [tests/release-qualification/go-runner.go:19-143](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/go-runner.go#L19-L143)
- [`tests/release-qualification/README.md:1-7`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/README.md?plain=1#L1-L7) [tests/release-qualification/README.md:1-7](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/README.md?plain=1#L1-L7)

---

## 2. Go Test Runner Implementation (`go-runner.go`)
The standard-library-only Go test runner (`tests/release-qualification/go-runner.go`) executes module test suites in two modes: `full` and `installed` [tests/release-qualification/go-runner.go:1-220](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/go-runner.go#L1-L220). 

### Execution Modes and Event Evaluation
- **`full` mode**: Runs standard module tests with race detection (`-race`), validating package assertions and checking classified optional skips against `optional_go_tests` [tests/release-qualification/go-runner.go:175-220](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/go-runner.go#L175-L220). Unclassified skips are treated as failures [tests/release-qualification/go-runner.go:115-117](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/go-runner.go#L115-L117).
- **`installed` mode**: Restricts execution to explicitly requested test names via `-run` regex parameters [tests/release-qualification/go-runner.go:206-214](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/go-runner.go#L206-L214). It binds each suite's evidence files to a SHA-256 digest of the complete suite selection and prefix environment to prevent overwriting or sharing cache artifacts across distinct selections [tests/release-qualification/README.md:11-12](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/README.md?plain=1#L11-L12), [tests/release-qualification/go-runner.go:186-194](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/go-runner.go#L186-L194).
- **`evaluate()` Function**: Processes raw streaming JSON events (`event` structs) emitted by `go test -json`, aggregating top-level passes, subtests, skips, and failures, and returning a strict `summary` report [tests/release-qualification/go-runner.go:42-143](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/go-runner.go#L42-L143).

```mermaid
---
title: "Go Test Runner Execution and Evaluation Pipeline"
---
graph TD
    A["go-runner.go / main()"] --> B["moduleID() & manifests() / tests/release-qualification/go-runner.go:145-174"]
    B --> C["exec.Command('go', 'test', ...) / tests/release-qualification/go-runner.go:205-216"]
    C --> D["Streaming JSON Events / event struct"]
    D --> E["evaluate() / tests/release-qualification/go-runner.go:74-143"]
    E --> F["Check Required Tests & Optional Skips / tests/release-qualification/go-runner.go:114-134"]
    F --> G["Retain Evidence Files (.jsonl, .stderr, -summary.json) / tests/release-qualification/go-runner.go:185-204"]
```

Sources:
- [`tests/release-qualification/go-runner.go:1-220`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/go-runner.go#L1-L220) [tests/release-qualification/go-runner.go:1-220](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/go-runner.go#L1-L220)
- [`tests/release-qualification/go-runner_test.go:1-95`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/go-runner_test.go#L1-L95) [tests/release-qualification/go-runner_test.go:1-95](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/go-runner_test.go#L1-L95)
- [`tests/release-qualification/README.md:11-12`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/README.md?plain=1#L11-L12) [tests/release-qualification/README.md:11-12](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/README.md?plain=1#L11-L12)

---

## 3. Native CTest Harness & CMake Integration (`native.cmake`)
After building and installing the complete runtime dependency closure, the native harness (`tests/release-qualification/native.cmake`) drives component test discovery and execution via CTest [tests/release-qualification/native.cmake:1-130](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/native.cmake#L1-L130).

### Workflow and Verification Steps
1. **Toolchain Validation**: When operating in `knowledge`, `quantitative`, `duckdb`, or `cloud` groups, `require-go-toolchain.cmake` asserts the exact presence of `go1.26.5` and its matching `gofmt` binary on `PATH` [tests/release-qualification/native.cmake:9-11](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/native.cmake#L9-L11), [tests/release-qualification/require-go-toolchain.cmake:1-21](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/require-go-toolchain.cmake#L1-L21).
2. **Discovery Comparison**: Configures each native module build directory, runs `ctest --show-only=json-v1`, and verifies that the discovered CTest names match the expected entries declared in `manifest.json` [tests/release-qualification/native.cmake:78-97](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/native.cmake#L78-L97).
3. **Execution & JUnit Validation**: Executes CTests with verbose output (`-V`), captures JUnit XML logs, and evaluates results via `check-results.cmake` while enforcing allowed internal skips [tests/release-qualification/native.cmake:99-112](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/native.cmake#L99-L112).

Sources:
- [`tests/release-qualification/native.cmake:1-130`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/native.cmake#L1-L130) [tests/release-qualification/native.cmake:1-130](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/native.cmake#L1-L130)
- [`tests/release-qualification/require-go-toolchain.cmake:1-22`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/require-go-toolchain.cmake#L1-L21) [tests/release-qualification/require-go-toolchain.cmake:1-21](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/require-go-toolchain.cmake#L1-L21)

---

## 4. Swift Provider Testing and Evidence Validation (`swift-tests.sh`)
On macOS, the qualification pipeline validates the macOS keychain credential provider (`modules/ssiag-provider-macos-keychain`) using Swift package manager tests [tests/release-qualification/swift-tests.sh:1-32](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/swift-tests.sh#L1-L32).

```mermaid
---
title: "Swift Qualification and Evidence Verification"
---
graph TD
    A["swift-tests.sh / tests/release-qualification/swift-tests.sh"] --> B["swift build --product symphony-ssiag-provider-macos-keychain / tests/release-qualification/swift-tests.sh:23-24"]
    B --> C["swift test --xunit-output results.xml / tests/release-qualification/swift-tests.sh:28-29"]
    C --> D["verify-swift-evidence.sh / tests/release-qualification/verify-swift-evidence.sh:1-31"]
    D --> E["xmllint XPath Inspection / tests/release-qualification/verify-swift-evidence.sh:20-24"]
    E --> F["Assert Zero Failures/Errors/Skips / tests/release-qualification/verify-swift-evidence.sh:22-23"]
```

### Evidence Verification Rules
- `verify-swift-evidence.sh` inspects `results.xml` and `results-swift-testing.xml` using `xmllint` (`--nonet`) [tests/release-qualification/verify-swift-evidence.sh:12-20](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/verify-swift-evidence.sh#L12-L20).
- It asserts that the test report roots are valid (`testsuites` or `testsuite`) [tests/release-qualification/verify-swift-evidence.sh:20-21](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/verify-swift-evidence.sh#L20-L21).
- It forbids any `failure`, `error`, `skipped`, or count mismatch (`//testcase` count vs `@tests`) [tests/release-qualification/verify-swift-evidence.sh:22-23](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/verify-swift-evidence.sh#L22-L23).
- Regression cases in `swift-evidence-tests.sh` explicitly verify that malformed XML, missing reports, or unhandled skips are correctly refused [tests/release-qualification/swift-evidence-tests.sh:1-37](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/swift-evidence-tests.sh#L1-L37).

Sources:
- [`tests/release-qualification/swift-tests.sh:1-33`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/swift-tests.sh#L1-L32) [tests/release-qualification/swift-tests.sh:1-32](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/swift-tests.sh#L1-L32)
- [`tests/release-qualification/verify-swift-evidence.sh:1-31`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/verify-swift-evidence.sh#L1-L30) [tests/release-qualification/verify-swift-evidence.sh:1-30](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/verify-swift-evidence.sh#L1-L30)
- [`tests/release-qualification/swift-evidence-tests.sh:1-37`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/swift-evidence-tests.sh#L1-L37) [tests/release-qualification/swift-evidence-tests.sh:1-37](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/release-qualification/swift-evidence-tests.sh#L1-L37)
