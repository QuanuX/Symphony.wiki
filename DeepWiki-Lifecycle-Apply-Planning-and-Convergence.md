<!-- Generated from QuanuX/Symphony DeepWiki. Edit the source documentation for lasting changes. -->

# Lifecycle Apply: Planning and Convergence

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/codeql/L05-TRIAGE.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/codeql/L05-TRIAGE.md)
- [cmake/SymphonyScvEngine.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/SymphonyScvEngine.cmake)
- [cmake/mvp-go-owner-closure.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/mvp-go-owner-closure.json)
- [go.work](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/go.work)
- [knowledge/LIFECYCLE.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/LIFECYCLE.md)
- [knowledge/schemas/v1/lifecycle-execution-scope.schema.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/schemas/v1/lifecycle-execution-scope.schema.json)
- [knowledge/schemas/v2/lifecycle-apply-command.schema.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/schemas/v2/lifecycle-apply-command.schema.json)
- [knowledge/schemas/v2/lifecycle-apply-result.schema.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/schemas/v2/lifecycle-apply-result.schema.json)
- [modules/knowledge-session-coordinator/CMakeLists.txt](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/knowledge-session-coordinator/CMakeLists.txt)
- [modules/knowledge-session-coordinator/SPEC.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/knowledge-session-coordinator/SPEC.md)
- [modules/knowledge-session-coordinator/src/lifecycle.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/knowledge-session-coordinator/src/lifecycle.cpp)
- [modules/knowledge-session-coordinator/src/lifecycle_journal.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/knowledge-session-coordinator/src/lifecycle_journal.cpp)
- [modules/knowledge-session-coordinator/tests/fixtures/lifecycle_execution_scope.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/knowledge-session-coordinator/tests/fixtures/lifecycle_execution_scope.json)
- [modules/knowledge-session-coordinator/tests/lifecycle_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/knowledge-session-coordinator/tests/lifecycle_test.cpp)
- [modules/knowledge-session-coordinator/tests/scoped_fixture_output.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/knowledge-session-coordinator/tests/scoped_fixture_output.cmake)
- [modules/maestro/CMakeLists.txt](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/maestro/CMakeLists.txt)
- [tests/launch-acceptance/GO-CANDIDATE-CLOSURE.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/GO-CANDIDATE-CLOSURE.md)
- [tests/launch-acceptance/check-go-candidate-closure.sh](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/check-go-candidate-closure.sh)
- [tests/launch-acceptance/go-candidate-closure-main.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/go-candidate-closure-main.go)
- [tests/launch-acceptance/go-candidate-closure.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/go-candidate-closure.go)
- [tests/launch-acceptance/go-candidate-closure_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/go-candidate-closure_test.go)
- [tools/qxctl/cmd/qxctl/lifecycle_apply.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/lifecycle_apply.go)
- [tools/qxctl/cmd/qxctl/lifecycle_apply_replay_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/lifecycle_apply_replay_test.go)
- [tools/qxctl/cmd/qxctl/lifecycle_execution_scope.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/lifecycle_execution_scope.go)
- [tools/qxctl/go.mod](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/go.mod)
- [tools/qxctl/go.sum](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/go.sum)
- [tools/qxctl/internal/knowledgelifecycle/executor.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgelifecycle/executor.go)

</details>



The lifecycle apply protocol bridges declarative desired state specifications with concrete node environments. Executed via the C++26 `knowledge-session-coordinator` engine and administered by the Go `qxctl` CLI, the system computes deterministic delta plans, writes atomic journal records through a dual-slot CAS (Compare-And-Swap) persistence layout, and enforces execution scopes to converge systems safely without unbounded mutations.

---

## 1. Plan/Apply Protocol and Engine Architecture

The lifecycle subsystem coordinates state changes by comparing an observed host topology (`ObservedComponent`) with a declarative desired state (`DesiredComponent`) managed by the knowledge session coordinator (`modules/knowledge-session-coordinator/src/lifecycle.cpp`). The C++26 engine processes commands via strict standard input/output envelopes, reading requests and returning structured JSON results with bounded execution guarantees.

The following bridge diagram connects natural-language lifecycle concepts to their underlying code entities within the `qxctl` tool and the `knowledge-session-coordinator` module:

```mermaid
graph TD
    subgraph NaturalLanguageSpace ["Natural Language Space"]
        UserCommand["User Lifecycle Apply"]
        PlanGen["Delta Plan Generation"]
        SlotCommit["Dual-Slot Journal Commit"]
    end

    subgraph CodeEntitySpace ["Code Entity Space"]
        QxctlApply["tools/qxctl/cmd/qxctl/lifecycle_apply.go:runKnowledgeLifecycleApply"]
        LifecycleCpp["modules/knowledge-session-coordinator/src/lifecycle.cpp:invokeLifecyclePlan"]
        JournalCpp["modules/knowledge-session-coordinator/src/lifecycle_journal.cpp:JournalLock"]
    end

    UserCommand --> QxctlApply
    PlanGen --> LifecycleCpp
    SlotCommit --> JournalCpp

    style NaturalLanguageSpace fill:none,stroke:#000,stroke-width:1px
    style CodeEntitySpace fill:none,stroke:#000,stroke-width:1px
```

Sources: [`modules/knowledge-session-coordinator/src/lifecycle.cpp:1-240`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/knowledge-session-coordinator/src/lifecycle.cpp#L1-L240), [`tools/qxctl/cmd/qxctl/lifecycle_apply.go:58-85`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/lifecycle_apply.go#L58-L85), [`modules/knowledge-session-coordinator/src/lifecycle_journal.cpp:1-124`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/knowledge-session-coordinator/src/lifecycle_journal.cpp#L1-L124)

---

## 2. Dual-Slot Journal and Compare-and-Swap (CAS)

Durability and crash consistency are enforced via a protected dual-slot journal structure (`journal.0.json` and `journal.1.json`) mediated by an atomic head pointer (`head.json`) under the state root (`modules/knowledge-session-coordinator/SPEC.md`). 

Writes serialize through a non-blocking flock mechanism (`JournalLock`), ensuring that concurrent invocations fail closed. The version 2 apply journal (`symphony.knowledge.lifecycle-boot-journal.v2`) tracks action attempts, applied state digests, and expected state conditions (`modules/knowledge-session-coordinator/src/lifecycle_journal.cpp`).

```mermaid
graph TD
    subgraph DataFlow ["Journal Persistence Flow"]
        InputCmd["Lifecycle Apply Command"] --> LockCheck["modules/knowledge-session-coordinator/src/lifecycle_journal.cpp:JournalLock"]
        LockCheck --> SlotWrite["Write Inactive Slot v2"]
        SlotWrite --> AtomicHead["Atomic Head Replacement (head.json)"]
        AtomicHead --> DirSync["Sync Parent Directory"]
    end

    style DataFlow fill:none,stroke:#000,stroke-width:1px
```

Compare-and-Swap (CAS) validation ensures that neither the expected apply journal digest nor the applied state has drifted since the last planned iteration (`tools/qxctl/cmd/qxctl/lifecycle_apply.go`). If an unexpected digest is encountered, the execution terminates immediately with a protocol mismatch.

Sources: [`modules/knowledge-session-coordinator/SPEC.md:40-70`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/knowledge-session-coordinator/SPEC.md?plain=1#L40-L70), [`modules/knowledge-session-coordinator/src/lifecycle_journal.cpp:90-135`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/knowledge-session-coordinator/src/lifecycle_journal.cpp#L90-L135), [`tools/qxctl/cmd/qxctl/lifecycle_apply.go:132-140`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/lifecycle_apply.go#L132-L140)

---

## 3. Execution Scopes and Sandboxed Convergence

Scoped execution (`scoped-apply-v1`) restricts lifecycle operations to defined paths and expected digests, preventing unintended system-wide modifications (`modules/knowledge-session-coordinator/src/lifecycle_journal.cpp`). An execution scope defines the authorized operational boundaries, mapping target profiles to precise desired state digests.

```mermaid
graph TD
    subgraph ScopeValidation ["Execution Scope Verification"]
        LoadScope["tools/qxctl/cmd/qxctl/lifecycle_apply.go:loadLifecycleExecutionScope"] --> ValidateDesired["modules/knowledge-session-coordinator/src/lifecycle.cpp:ValidateDesired"]
        ValidateDesired --> CheckCaps["Verify Capability Set (scoped-apply-v1)"]
        CheckCaps --> AuthorizedExec["Proceed With Bounded Execution"]
    end

    style ScopeValidation fill:none,stroke:#000,stroke-width:1px
```

The coordinator validates capability assertions against a mandatory baseline (`dependency-ready-set-v1`, `deterministic-action-id-v1`, `forward-inverse-v1`, `expected-state-cas-v1`) before any action sequence begins (`modules/knowledge-session-coordinator/src/lifecycle.cpp`).

Sources: [`modules/knowledge-session-coordinator/src/lifecycle.cpp:36-56`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/knowledge-session-coordinator/src/lifecycle.cpp#L36-L56), [`modules/knowledge-session-coordinator/src/lifecycle_journal.cpp:46-52`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/knowledge-session-coordinator/src/lifecycle_journal.cpp#L46-L52), [`tools/qxctl/cmd/qxctl/lifecycle_apply.go:77-96`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/lifecycle_apply.go#L77-L96)

---

## 4. qxctl Implementation and Replay Semantics

The Go administration CLI orchestrates lifecycle application via `runKnowledgeLifecycleApply` (`tools/qxctl/cmd/qxctl/lifecycle_apply.go`). It verifies option integrity, acquires the execution lease, builds observation states, and steps through planned actions up to `--max-actions` (bounded between 1 and 4096).

Replay semantics and test harnesses ensure that native-produced execution traces can be verified without altering durable state (`tools/qxctl/cmd/qxctl/lifecycle_apply_replay_test.go`). Timestamp-only refreshes are accepted, whereas any drift in observation inventories, execution scopes, or desired digests causes validation to fail.

```mermaid
graph TD
    subgraph ReplayVerification ["Replay Validation Flow"]
        LoadFixture["tools/qxctl/cmd/qxctl/lifecycle_apply_replay_test.go:TestScopedNativeProducedCloseReplay"] --> DecodeScope["Decode Execution Scope"]
        DecodeScope --> ValidatePrior["Validate Prior Result & Journal"]
        ValidatePrior --> StableDigest["Verify Stable Inventory Digest"]
        StableDigest --> AssertNoDrift["Assert No Drift in Scope or Plan"]
    end

    style ReplayVerification fill:none,stroke:#000,stroke-width:1px
```

Sources: [`tools/qxctl/cmd/qxctl/lifecycle_apply.go:58-182`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/lifecycle_apply.go#L58-L182), [`tools/qxctl/cmd/qxctl/lifecycle_apply_replay_test.go:13-116`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/lifecycle_apply_replay_test.go#L13-L116)
