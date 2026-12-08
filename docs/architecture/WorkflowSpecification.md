# WorkflowSpecification.md — Revision Proposal

以下の変更を `docs/architecture/WorkflowSpecification.md` に適用する。

---

## 1. Section 4.6.1 — Standard Transitions

既存のStandard Transitions表を、以下の内容に置き換える。

| Current State | Next State | Conditions |
|---|---|---|
| `Idle` | `Analyzing` | A new user requirement is accepted |
| `Analyzing` | `Planning` | Requirement analysis is sufficiently complete |
| `Analyzing` | `WaitingForUser` | Material clarification is required |
| `Planning` | `Preparing` | The development plan and task assignments are prepared |
| `Planning` | `WaitingForUser` | User decision or approval is required |
| `Preparing` | `Ready` | Required documentation, dependencies, approvals, and execution prerequisites are satisfied |
| `Preparing` | `WaitingForUser` | Required user approval or clarification is pending |
| `Ready` | `Implementing` | The Runtime authorizes execution of the selected task |
| `Implementing` | `Verifying` | Implementation deliverables and required initial test evidence are available |
| `Implementing` | `EvaluatingCompletion` | The active task has failed or been cancelled at task scope and PM must evaluate workflow continuation |
| `Verifying` | `Implementing` | A defect requires Development correction |
| `Verifying` | `Reviewing` | Independent verification is complete and review is required |
| `Verifying` | `SynchronizingDocumentation` | Verification is complete, review is not required, and documentation synchronization is required |
| `Verifying` | `EvaluatingCompletion` | Verification is complete and neither review nor documentation synchronization is required |
| `Verifying` | `EvaluatingCompletion` | The active task has failed or been cancelled at task scope and PM must evaluate workflow continuation |
| `Reviewing` | `Implementing` | Review findings require implementation correction |
| `Reviewing` | `Verifying` | Additional independent verification is required without implementation changes |
| `Reviewing` | `SynchronizingDocumentation` | Required review conditions are satisfied and documentation synchronization is required |
| `Reviewing` | `EvaluatingCompletion` | Required review conditions are satisfied and documentation synchronization is not required |
| `Reviewing` | `EvaluatingCompletion` | The active task has failed or been cancelled at task scope and PM must evaluate workflow continuation |
| `SynchronizingDocumentation` | `EvaluatingCompletion` | Required documentation updates are completed |
| `EvaluatingCompletion` | `Ready` | Another task is ready for execution |
| `EvaluatingCompletion` | `Planning` | Additional planning or task decomposition is required |
| `EvaluatingCompletion` | `Completed` | All workflow completion conditions are satisfied |

The Runtime must validate the task-specific workflow stages defined in the approved task assignment before allowing transitions that skip verification, review, or documentation synchronization.

A task must not skip a required stage merely because a direct transition is available.

---

## 2. Section 4.6.2 — Interruption Transitions

既存のSection 4.6.2を以下に置き換える。

### 4.6.2 Interruption and Resumption Transitions

Any non-terminal state may transition to `WaitingForUser` when user input or approval is required.

Any non-terminal state may transition to `Blocked` when an unresolved condition prevents safe progression.

The Runtime must preserve:

- The workflow state immediately before interruption.
- The active task identifier, if applicable.
- The interruption reason.
- The condition that must be resolved.
- Relevant approval and execution records.

When the interruption is resolved, the Runtime must determine the appropriate next action.

The Runtime may restore the previous workflow state only when:

- The previous state remains valid.
- Its required prerequisites remain satisfied.
- Relevant task dependencies remain satisfied.
- Required approvals remain valid and applicable.
- The execution environment and project state remain consistent.

The restoration of a previous state must be treated as a state transition and validated by the Runtime.

If the previous state is no longer valid, PM must determine an alternative valid workflow action.

The Runtime must not restore a previous state solely because an interruption has ended.

Transitions from `WaitingForUser` and `Blocked` are governed by this resumption procedure rather than unrestricted direct state changes.

---

## 3. Section 5.2 — Task Completion

既存のSection 5.2を以下に置き換える。

### 5.2 Task Completion

A task may be marked `Completed` only when:

- Its acceptance criteria have been evaluated.
- Required implementation or other deliverables exist.
- Required verification has been completed.
- Required review has been completed.
- Required documentation work has been addressed.
- Outstanding limitations are disclosed.
- PM has accepted the available evidence.

The task assignment must explicitly identify which workflow stages are required for the task.

Stages that are not applicable must be explicitly identified and justified in the task assignment.

A task must not be marked `Completed` while any required verification, review, or documentation activity remains outstanding.

Task completion and workflow completion are separate decisions.

After a task reaches a terminal task status, PM must evaluate the task result and determine the next valid workflow action.

---

## 4. Section 5.3 — Task Failure and Recovery

既存のSection 5.3の末尾に、以下を追加する。

### Task Termination and Workflow Continuation

When a task reaches `Failed` or `Cancelled`, the Runtime must notify PM and initiate workflow continuation evaluation.

A task-level `Cancelled` status indicates cancellation of that task only. It does not automatically mean that the entire workflow has been cancelled.

PM must determine whether:

- The task should be retried or revised.
- A replacement task is required.
- Remaining independent tasks may continue.
- The workflow must enter `Blocked`.
- The entire workflow should be cancelled through an authorized cancellation operation.

When task-level failure or cancellation occurs during `Implementing`, `Verifying`, or `Reviewing`, the workflow must transition to `EvaluatingCompletion` so PM can determine the next valid action.

The Runtime must preserve the failed or cancelled task status and its associated evidence.

A task-level cancellation must not be interpreted as successful completion.

A workflow-level cancellation must use the `Cancelled` workflow state and follow the cancellation procedure defined in Section 9.4.

---

## 5. Section 4.6.1 — Additional Clarification for Reviewing → Verifying

Section 4.6.1の以下の行：

| `Reviewing` | `Verifying` | Additional independent verification is required without implementation changes |

を、次の条件に置き換える。

| `Reviewing` | `Verifying` | Review identifies insufficient, invalid, or incomplete independent verification evidence, and additional verification can resolve the finding without implementation changes |

Review findings requiring implementation changes must return to `Implementing`.

Review findings requiring only additional independent verification must return to `Verifying`.

The Runtime must retain the original review finding and associate the additional verification evidence with it.

---

## 6. Section 4.6.1 — Task State and Workflow State Relationship

Section 4.6.1のStandard Transitions表の後に、以下を追加する。

### Task-Specific Workflow Stage Selection

The workflow stages required for a task must be determined by its approved task assignment.

Verification, review, and documentation synchronization may be omitted only when the corresponding activity is explicitly marked as not applicable and the omission is justified.

The Runtime must select the next workflow state according to the required stages of the active task.

The absence of a required stage must not be inferred from missing task assignment information.

When a task completes its required stages, the workflow must transition to `EvaluatingCompletion` for PM evaluation.

The workflow must not start another task before the current task has reached a terminal task status and PM has determined the next valid action.

---

## 7. Section 5 — Task States

Section 5の冒頭にある次の説明：

> Task status must be managed independently from workflow state.

の直後に、以下を追加する。

### Relationship Between Task State and Workflow State

Workflow state and task state represent different levels of execution status.

Workflow state represents the current control stage of the entire workflow.

Task state represents the progress and outcome of an individual task.

They are not required to correspond one-to-one.

For example, a workflow may be in `Verifying` while its active task is `AwaitingVerification` and other tasks remain `NotStarted`.

The Runtime must maintain the association between the active workflow state and the relevant task identifier.

A task state change must not independently modify workflow state.

Workflow state transitions must be performed through the Runtime's transition validation process.

---

## 8. Section 6.9 — Completion Evaluation

Section 6.9の末尾に、以下を追加する。

When an individual task reaches `Completed`, `Failed`, or task-level `Cancelled`, PM must evaluate its outcome before another task is started.

For a completed task, PM must verify that its acceptance conditions and required workflow stages have been satisfied.

For a failed or cancelled task, PM must evaluate the impact on remaining tasks and workflow completion conditions.

The Runtime must not treat task completion as automatic workflow completion.

The workflow must return to `Ready` only after PM has identified the next eligible task and the Runtime has validated its prerequisites.

If additional planning is required, the workflow must return to `Planning`.

If no valid continuation exists because of an unresolved condition, the workflow must enter `Blocked`.

The workflow may enter `Completed` only when all workflow completion conditions defined in Section 12 are satisfied.

---

## 9. Section 12.1 — Mandatory and Optional Tasks

既存のSection 12.1にある完了条件のリストに、以下を追加する。

- Every mandatory task has reached `Completed`.
- No mandatory task remains `Failed`, `Blocked`, or unresolved.
- No task remains actively executing or awaiting a required workflow stage.

また、Section 12.1の末尾に以下を追加する。

A task marked `Cancelled` must not be treated as completed.

If a mandatory task is cancelled, the workflow cannot enter `Completed` unless an authorized requirement change removes or replaces the affected mandatory obligation.

Optional tasks may be cancelled or omitted without preventing workflow completion only when their omission does not violate the initial user requirement or approved completion conditions.

---

End of Revision Proposal.