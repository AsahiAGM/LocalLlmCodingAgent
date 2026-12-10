# Workflow Specification — LocalLlmCodingAgent

**Status:** Draft  
**Document Type:** Workflow and Runtime Specification  
**Location:** `docs/architecture/WorkflowSpecification.md`

## 1. Purpose

This document defines the controlled development workflow of LocalLlmCodingAgent.

It specifies:

- Development lifecycle stages.
- Workflow states and transitions.
- Agent handoff conditions.
- User approval and interruption handling.
- Failure and retry handling.
- Persistent state and recovery requirements.
- Task and project completion conditions.

The purpose is to ensure that development activities proceed through a predictable, traceable, and verifiable process.

This document supplements the Project Charter and Agent Contracts.

It defines workflow behavior and does not independently grant permissions to agents or override runtime security policies.

## 2. Core Workflow Principles

### 2.1 Controlled State Transitions

The workflow must be implemented as a controlled state machine.

The LLM may propose the next action, but it must not directly modify protected workflow states.

The Agent Runtime is responsible for:

- Validating state transitions.
- Checking transition prerequisites.
- Enforcing agent permissions.
- Recording state changes.
- Handling interruption and recovery.
- Preventing invalid workflow progression.

### 2.2 Evidence-Based Progression

A workflow must not advance solely because an agent reports completion.

Each transition requiring evidence must validate the applicable deliverables and results.

Examples include:

- Task assignment documents.
- Implementation reports.
- Build and test results.
- Verification reports.
- Review reports.
- Approval records.
- Documentation consistency results.

Missing or unverified evidence must be explicitly identified.

### 2.3 Responsibility Separation

Each workflow stage must be assigned to the appropriate agent.

An agent must not replace another agent's independent responsibility merely to simplify the workflow.

In particular:

- PM coordinates and evaluates overall progress.
- Development performs implementation and corrections.
- Debugger / Tester performs independent verification and defect investigation.
- Review performs independent quality and consistency review.
- Documentation maintains authoritative project documentation.

### 2.4 Controlled Autonomy

Routine operations should proceed automatically when all prerequisites and permissions are satisfied.

The workflow must pause when:

- User clarification is required.
- Explicit approval is required.
- A permission boundary is reached.
- A material requirement conflict is detected.
- An unresolved technical risk prevents safe progression.

The system must not interpret silence as approval.

### 2.5 Initial Execution Model

The initial implementation must use sequential task execution.

Only one task may be actively executing within a workflow at a time.

The workflow may contain multiple tasks, including tasks that have dependencies or are independently executable. However, the Runtime must execute them sequentially according to the approved plan.

The Runtime must not start another task while the current task is actively executing or awaiting a required verification, review, or approval.

When a task is completed, failed, or otherwise terminated, PM determines the next valid task or workflow action.

Parallel task execution is outside the scope of the initial implementation and may be introduced through a separately reviewed specification change.

The workflow state represents the current lifecycle stage of the active task or the overall workflow operation when no task is actively executing.

### 2.6 Development Protocol and PDCA Relationship

The development process follows the approved Development Protocol.

PDCA is a conceptual model for understanding and improving development activities.

It does not introduce an additional workflow state machine.

The relationship between PDCA stages and workflow states is defined in `docs/protocol/DevelopmentProtocol.md`.

The workflow states and transition rules defined in this document remain authoritative for runtime behavior.

Protocol changes must follow `docs/protocol/ProtocolEvolution.md` and must not silently modify the workflow state machine.

### 2.7 Manual and Automated Workflow Execution

The workflow must support both manual and automated execution.

During the initial implementation, certain operations may require user intervention because the Runtime does not yet provide the necessary tools or permissions.

Examples include:

- Saving generated documents to the local project.
- Confirming document registration.
- Initiating or relaying formal task assignments.

These operations are temporary execution arrangements and must not be treated as permanent workflow responsibilities of the user.

As Runtime capabilities are extended, the workflow should automate these operations where permitted.

Automation must preserve the same approval requirements, authorization boundaries, evidence requirements, and state transition conditions as manual execution.

The logical workflow must remain independent of whether an operation is performed by the user, an agent, or the Runtime.

The Runtime must not interpret the availability of an automation capability as permission to bypass an approval or authorization requirement.

## 3. Workflow Structure

The standard development lifecycle is based on the Request, Plan, and Task model defined in:

`docs/architecture/RequestPlanTaskModel.md`

Each workflow processes one Request and its associated official Plan.

The standard lifecycle is:

```text
User Request
      |
      v
Request Analysis
      |
      v
Plan Preparation
      |
      v
Plan Proposal
      |
      v
PM Review and Approval
      |
      v
Task Generation
      |
      v
Task Registration
      |
      v
Task Assignment
      |
      v
Sequential Task Execution
      |
      +---- Implementation
      |
      +---- Independent Verification
      |
      +---- Independent Review
      |
      +---- Documentation Synchronization
      |
      +---- Task Completion Approval
      |
      +---- Next Task
      |
      v
Plan Completion Evaluation
      |
      v
PM Plan Completion Approval
      |
      v
Workflow Completed
```

### 3.1 Request and Plan Relationship

A workflow begins when a user Request is accepted.

PM analyzes the Request and initiates Plan preparation.

DD and PD collaborate with PM to prepare one Plan proposal for the Request.

The Plan must be reviewed and approved before Tasks are formally generated and issued.

The workflow must not authorize implementation based on an unapproved Plan.
3.2 Plan Document Collaboration
PM and DD/PD must use a single shared Plan document for exchanging planning instructions, proposals, review findings, and revisions.

The same document must be updated sequentially throughout the planning process.

Separate documents must not be created merely to represent individual exchanges between PM and DD/PD.

The Plan document must preserve sufficient revision history to identify:
- The author of each revision.
- The changes made.
- The reason for the changes.
- Relevant review findings or responses.
- The final approved version.
Concurrent editing is not required by the initial workflow model.

Once approved, the Plan becomes the official basis for Task generation and execution.

Any material change to an approved Plan must follow the applicable change-management and approval process.
3.3 Task Generation and Registration
After Plan approval, PM generates the Tasks necessary to execute the Plan.

Each Task must be represented by a formal Task document.

During the initial manual operation:
1. PM generates the required Task documents.
2. The user saves the documents to the local project.
3. PM verifies that the generated Task documents have been registered and are available as authoritative project records.
4. PM formally assigns the registered Tasks to DD/PD.
Task generation alone does not authorize execution.

A Task must not enter active execution before registration and formal assignment have been confirmed.

As Runtime capabilities are extended, document saving, registration, and assignment preparation should be automated where permitted.
3.4 Task Execution and Plan Completion
Tasks are executed sequentially according to the approved Plan and their dependencies.

Each Task must undergo the applicable verification, review, documentation, and completion approval procedures.

After all mandatory Tasks have been approved as Completed, PM evaluates the Plan-level acceptance conditions.

The workflow may enter Completed only after PM has approved Plan completion.

Task completion and Plan completion are separate decisions.

## 4. Workflow States

### 4.1 Primary States

The Agent Runtime should support the following conceptual workflow states.

| State | Description |
|---|---|
| `Idle` | No active development workflow |
| `Analyzing` | PM is analyzing and structuring the user Request |
| `Planning` | DD/PD are preparing the Plan proposal and PM is reviewing, coordinating revisions, and approving the Plan |
| `Preparing` | PM is generating Tasks and the Runtime is handling Task registration and assignment prerequisites |
| `Ready` | At least one registered and formally assigned Task is ready for execution |
| `Implementing` | Development is performing implementation work |
| `Verifying` | Debugger / Tester is independently verifying the implementation |
| `Reviewing` | Review is evaluating the assigned deliverables |
| `SynchronizingDocumentation` | Documentation is being synchronized with approved decisions and verified implementation |
| `EvaluatingCompletion` | PM is evaluating Task completion or overall Plan completion |
| `WaitingForUser` | Workflow is paused pending user input, approval, or a required manual operation |
| `Blocked` | Progress cannot continue because of an unresolved dependency or condition |
| `Failed` | The workflow cannot continue due to an unrecoverable execution or process failure |
| `Cancelled` | The user or an authorized runtime operation has cancelled the workflow |
| `Completed` | Plan completion has been approved and all required workflow completion conditions have been satisfied |

These states describe the workflow as a whole.

Individual task statuses are defined separately in Section 5.

### 4.2 State Ownership

The Runtime owns the actual workflow state.

Agents may:

- Report their assigned work status.
- Submit deliverables.
- Request a transition.
- Report blocking conditions.
- Request user intervention.

Agents must not directly force a protected state transition.

PM determines the next logical workflow action, subject to Runtime validation.

### 4.3 WaitingForUser

`WaitingForUser` is a controlled interruption state.

It may be entered from any non-terminal state when user input or approval is required.

The Runtime must preserve:

- Previous workflow state.
- Reason for interruption.
- Required user decision.
- Pending approval request.
- Relevant task and agent.
- Related evidence.
- Conditions required for resumption.

After the user responds, the Runtime validates the response and resumes the workflow from the appropriate state.

A user response must not automatically be interpreted as approval unless its meaning is explicit.

### 4.4 Blocked

`Blocked` indicates that progress is temporarily impossible.

Examples include:

- Missing dependencies.
- Unavailable tools.
- Unresolved technical issues.
- Missing required documents.
- External process failures.
- Conflicting requirements.

The Runtime must record the blocking reason and the conditions required to continue.

A blocked workflow may return to its previous state when the blocking condition is resolved.

### 4.5 Terminal States

The following are terminal states:

- `Completed`
- `Failed`
- `Cancelled`

A terminal workflow must not resume through an ordinary state transition.

A new workflow or an explicitly authorized recovery procedure is required.

### 4.6 Allowed State Transitions

The Runtime must enforce an explicit state transition policy.

Only transitions listed in this section are permitted.

#### 4.6.1 Standard Transitions

| Current State | Next State | Conditions |
|---|---|---|
| `Idle` | `Analyzing` | A new user Request is accepted |
| `Analyzing` | `Planning` | Request analysis is sufficiently complete |
| `Analyzing` | `WaitingForUser` | Material clarification is required |
| `Planning` | `Preparing` | The official Plan has been approved |
| `Planning` | `WaitingForUser` | User clarification or approval is required |
| `Preparing` | `Ready` | Required Tasks have been generated, registered, formally assigned, and all execution prerequisites are satisfied |
| `Preparing` | `WaitingForUser` | A required manual operation, user decision, or approval is pending |
| `Ready` | `Implementing` | The Runtime authorizes execution of the selected Task |
| `Implementing` | `Verifying` | Implementation deliverables and required initial test evidence are available |
| `Verifying` | `Implementing` | A defect requires Development correction |
| `Verifying` | `Reviewing` | Mandatory verification conditions are satisfied |
| `Reviewing` | `Implementing` | Review findings require implementation correction |
| `Reviewing` | `Verifying` | Review findings require additional independent verification without further implementation |
| `Reviewing` | `SynchronizingDocumentation` | Required review conditions are satisfied |
| `SynchronizingDocumentation` | `EvaluatingCompletion` | Required documentation updates are completed |
| `EvaluatingCompletion` | `Ready` | Another registered and assigned Task is ready for execution |
| `EvaluatingCompletion` | `Planning` | An approved Plan requires material revision through the applicable change-management process |
| `EvaluatingCompletion` | `Completed` | All mandatory Tasks are approved as Completed and PM has approved Plan completion |

#### 4.6.2 Interruption Transitions

Any non-terminal state may transition to `WaitingForUser` when user input or approval is required.

Any non-terminal state may transition to `Blocked` when an unresolved condition prevents safe progression.

The Runtime must preserve the state from which the interruption occurred.

After the blocking condition or approval requirement is resolved, the Runtime may restore the previous state only after validating that its prerequisites remain satisfied.

#### 4.6.3 Failure and Cancellation Transitions

Any non-terminal state may transition to `Cancelled` when cancellation is authorized.

Any non-terminal state may transition to `Failed` when an unrecoverable workflow-level failure occurs.

A task-level failure must not automatically cause a workflow-level transition to `Failed`.

Task failure handling is defined in Section 5.3.

#### 4.6.4 Invalid Transitions

Any transition not explicitly permitted by this section must be rejected.

The Runtime must record:

- Requested transition.
- Current state.
- Requesting agent or system component.
- Rejection reason.
- Relevant workflow and task identifiers.

The LLM must not bypass transition validation by requesting a different state directly.

#### 4.6.5 Terminal State Restrictions

`Completed`, `Failed`, and `Cancelled` are terminal states.

Ordinary workflow execution must not transition out of a terminal state.

Any recovery requiring a new execution must create a new workflow or use a separately authorized recovery procedure.

## 5. Task States

Task status must be managed independently from workflow state.

The following conceptual task statuses should be supported:

| Status | Description |
|---|---|
| `PendingRegistration` | The Task document has been generated but has not yet been registered as an authoritative project record |
| `ReadyForAssignment` | The Task document has been registered and verified, but formal assignment has not yet been issued |
| `NotStarted` | The Task has been formally assigned but execution has not begun |
| `InProgress` | Task execution is in progress |
| `Blocked` | Task cannot proceed |
| `AwaitingVerification` | Implementation has been handed off for independent verification |
| `AwaitingReview` | Required verification has been completed and the Task awaits review |
| `AwaitingUserApproval` | User approval is required |
| `Completed` | Task completion has been approved by PM |
| `Failed` | Task cannot be completed under the current conditions |
| `Cancelled` | Task has been cancelled |

Task statuses must not be changed solely by an agent's assertion.

The Runtime must validate the corresponding task events and required evidence.

Task registration and formal assignment are separate operations.

A Task must not enter `NotStarted` until its registration has been verified and formal assignment has been issued.

### 5.1 Task Dependencies

A Task may depend on one or more preceding Tasks.

A Task must not start until all mandatory dependencies have been satisfied.

PM is responsible for defining Task dependencies in the approved Plan and formal Task assignments.

The Runtime must validate them before Task execution.

### 5.2 Task Completion

A Task may be marked `Completed` only when:

- Its acceptance criteria have been evaluated.
- Required implementation or other deliverables exist.
- Required verification has been completed.
- Required review has been completed.
- Required documentation work has been addressed.
- Outstanding limitations are disclosed.
- PM has accepted the available evidence.

Not every Task requires every verification stage. The Task assignment must explicitly define applicable requirements and justified exceptions.

### 5.3 Task Failure and Recovery

### 5.1 Task Dependencies

A task may depend on one or more preceding tasks.

A task must not start until all mandatory dependencies have been satisfied.

PM is responsible for defining task dependencies.

The Runtime must validate them before task execution.

### 5.2 Task Completion

A task may be marked `Completed` only when:

- Its acceptance criteria have been evaluated.
- Required implementation or other deliverables exist.
- Required verification has been completed.
- Required review has been completed.
- Required documentation work has been addressed.
- Outstanding limitations are disclosed.
- PM has accepted the available evidence.

Not every task requires every verification stage. The task assignment must explicitly define applicable requirements and justified exceptions.

### 5.3 Task Failure and Recovery

Task failure and workflow failure must be treated as separate conditions.

A task may enter `Failed` when its assigned objective cannot be completed under the current conditions.

Task failure does not automatically terminate the entire workflow.

When a task fails, PM must evaluate:

- The failure reason.
- Whether the task is mandatory.
- Whether dependent tasks are affected.
- Whether an alternative implementation or task decomposition is possible.
- Whether the workflow can continue safely.

The Runtime must enforce the following behavior:

1. A failed task must not be treated as completed.
2. Tasks with unsatisfied mandatory dependencies must not start.
3. Independent tasks may remain eligible for execution.
4. PM must determine whether to retry, revise, replace, defer, or abandon the failed task.
5. Any decision to abandon a mandatory task must be escalated for user approval when required by the Project Charter or applicable policies.
6. The failure and its impact must remain recorded.

A workflow may continue after a task failure only when PM has established that the remaining tasks can proceed without violating mandatory dependencies or completion requirements.

If a failed task prevents further progress, the workflow must enter `Blocked`.

The workflow may enter `Failed` only when the workflow as a whole cannot continue due to an unrecoverable process, system, or execution failure.

A workflow must not enter `Completed` while any mandatory task remains failed or unresolved.

## 6. Standard Workflow Transitions

### 6.1 Request Analysis

**Initial state:** `Idle`  
**Next state:** `Analyzing`

PM receives the user's Request and identifies:

- Intended outcome.
- Functional requirements.
- Non-functional requirements.
- Constraints.
- Dependencies.
- Acceptance expectations.
- Known risks.
- Unresolved questions.

PM must preserve the original user instruction and distinguish it from PM's interpretation and analysis.

If a material ambiguity exists, PM must request clarification.

The workflow enters `WaitingForUser` when the user must provide additional information.

After Request analysis is sufficiently complete, the workflow proceeds to `Planning`.

### 6.2 Plan Preparation and Collaboration

**Previous state:** `Analyzing`  
**Current state:** `Planning`

PM initiates Plan preparation based on the analyzed Request.

DD and PD prepare the technical solution proposal within their respective responsibilities.

PM and DD/PD must use one shared Plan document for all planning-related instructions, proposals, review findings, and revisions.

The Plan document must contain sufficient information to evaluate:

- Objective.
- Proposed solution.
- Scope and exclusions.
- Technical approach.
- Required Tasks.
- Task dependencies.
- Risks and constraints.
- Acceptance conditions.
- Expected deliverables.
- Unresolved issues.

PM may request revisions when the proposal is incomplete, infeasible, inconsistent with the Request, or incompatible with governing project requirements.

DD/PD must update the same Plan document in response.

The document must preserve revision history and distinguish proposed content from approved content.

Separate exchange documents must not be created merely to communicate planning instructions or responses.

### 6.3 Plan Review and Approval

**Previous state:** `Planning`  
**Next state:** `Preparing`

PM evaluates the Plan proposal against:

- The originating Request.
- Project requirements and constraints.
- Technical feasibility.
- Task decomposition feasibility.
- Dependencies and risks.
- Acceptance conditions.
- Required approvals.

The Plan must not be treated as an execution authority before approval.

If the Plan requires user approval under the Project Charter or applicable policies, the workflow must enter `WaitingForUser`.

After all required approvals have been obtained, PM formally approves the Plan.

The approved Plan becomes the authoritative basis for Task generation.

The workflow must not proceed to Task generation before Plan approval.

### 6.4 Task Generation, Registration, and Assignment

**Previous state:** `Planning`  
**Current state:** `Preparing`

After Plan approval, PM generates the necessary Tasks based on the approved Plan.

Each Task must:

- Reference its originating Plan ID.
- Define a bounded objective and scope.
- Identify its assigned role.
- Define required inputs and constraints.
- Identify dependencies.
- Define acceptance criteria.
- Define expected deliverables.
- Specify required verification and reporting conditions.

Each Task must be represented by a formal Task document.

During the initial manual operation:

1. PM generates the required Task documents.
2. The user saves the documents to the local project.
3. PM verifies that the Task documents have been registered and are available as authoritative project records.
4. PM formally assigns the registered Tasks to DD/PD.

The Runtime must preserve the distinction between Task generation, registration, and assignment.

Task generation does not authorize execution.

A Task must not be executed before registration has been verified and formal assignment has been issued.

When document operations are automated, the Runtime may perform registration and assignment preparation directly, subject to the same authorization and evidence requirements.

The workflow may proceed to `Ready` only when the required Task registration, assignment, dependency, approval, and execution prerequisites are satisfied.

### 6.5 Implementation

**Previous state:** `Ready`  
**Next state:** `Implementing`

Development performs:

1. Project and source investigation.
2. Requirement and architecture review.
3. Implementation.
4. Implementation-related test updates.
5. Build and initial test execution.
6. Debugging and corrections.
7. Git change inspection.
8. Commit creation where authorized.
9. Implementation reporting.

Development must report actual results and disclose unverified conditions.

The Runtime must preserve relevant execution evidence and Git state.

When implementation is ready for independent verification, the workflow may proceed to `Verifying`.

### 6.6 Independent Verification

**Previous state:** `Implementing`  
**Next state:** `Verifying`

Debugger / Tester independently evaluates the implementation.

Verification may include:

- Requirement-based tests.
- Boundary-condition tests.
- Error-handling tests.
- State-transition tests.
- Resource-handling tests.
- Regression tests.
- Defect reproduction.
- Root-cause investigation.

If a defect is found, Debugger / Tester produces a defect report.

The task returns to Development for correction.

After correction, the original defect must be re-verified and relevant regression tests must be performed.

The workflow must not advance to review while mandatory verification conditions remain unsatisfied.

### 6.7 Independent Review

**Previous state:** `Verifying`  
**Next state:** `Reviewing`

Review evaluates the assigned deliverables against:

- Approved requirements.
- Architecture.
- Implementation quality.
- Maintainability.
- Test quality.
- Security and permission boundaries.
- Documentation consistency where assigned.

Review findings must include evidence, severity, impact, and recommended action.

If a finding requires correction, PM assigns the correction to the responsible agent.

The affected verification and review stages must be repeated when the correction materially affects their previous results.

Review must not approve its own findings without re-evaluating the correction evidence.

### 6.8 Documentation Synchronization

**Previous state:** `Reviewing`  
**Next state:** `SynchronizingDocumentation`

Documentation updates authoritative records to reflect approved decisions and verified implementation.

The update may include:

- Architecture documentation.
- Requirements.
- Planning documents.
- Development records.
- Task reports.
- Decision records.

Documentation must preserve the distinction between intended behavior and actual implementation.

Unresolved discrepancies must be reported to PM.

### 6.9 Task Completion Evaluation

**Previous state:** `SynchronizingDocumentation`  
**Next state:** `EvaluatingCompletion`

PM evaluates the active Task against its assigned acceptance criteria.

The evaluation must consider:

- Required deliverables.
- Implementation evidence.
- Build and test results where applicable.
- Independent verification results.
- Review results where applicable.
- Documentation updates.
- Outstanding issues and limitations.
- Required approvals.

PM must independently evaluate the submitted evidence.

An agent's completion report alone does not establish Task completion.

When PM accepts the evidence, the Task may be marked `Completed`.

If the Task remains incomplete, PM must determine the next valid action.

### 6.10 Plan Completion Evaluation

After all mandatory Tasks have been approved as `Completed`, PM evaluates the Plan as a whole.

The evaluation must consider:

- Completion of all mandatory Tasks.
- Satisfaction of mandatory dependencies.
- Achievement of the Plan objective.
- Satisfaction of Plan-level acceptance conditions.
- Resolution or disclosure of outstanding issues.
- Known limitations and deviations.
- Evidence that the originating Request has been addressed.

The absence of pending Tasks does not establish Plan completion.

PM must explicitly approve Plan completion after evaluating the overall outcome.

Only after Plan Completion Approval may the workflow transition to `Completed`.

If the Plan objective has not been achieved, PM must determine whether additional work, Plan revision, or user approval is required.

## 7. Defect and Correction Loops

### 7.1 Verification Failure

When Debugger / Tester identifies a defect:

1. Record the observed behavior and evidence.
2. Produce a defect report.
3. Identify the affected task and requirement.
4. Return the task to Development.
5. Perform the correction.
6. Execute relevant initial tests.
7. Repeat independent verification.
8. Perform regression testing as required.

A correction does not automatically resolve unrelated defects.

### 7.2 Review Findings

When Review identifies a problem:

1. Record the finding and supporting evidence.
2. Determine the responsible component or document.
3. Assign correction work to the appropriate agent through PM.
4. Require a correction report.
5. Re-evaluate the affected deliverables.
6. Repeat verification when necessary.

Review findings may be classified as:

- Critical.
- Major.
- Minor.
- Informational.

The project may refine severity definitions through a separate review policy.

### 7.3 Repeated Failure

The Runtime should detect repeated failures involving:

- Identical build errors.
- Repeated test failures.
- Repeated command failures.
- Repeated state-transition rejection.
- Repeated inability to reproduce a defect.
- Repeated correction attempts without improvement.

When configured retry or execution limits are reached, the workflow must stop automatic retries and report the issue.

The Runtime must not allow unlimited correction loops.

## 8. User Approval and Interruption

### 8.1 Approval Triggers

The workflow must request user approval when required by the Project Charter, Agent Contracts, or applicable security policies.

Examples include:

- Material requirement changes.
- Unresolved architectural decisions requiring user authority.
- Destructive operations.
- High-impact permission changes.
- Git Push when automatic approval is disabled.
- Force Push and other high-risk remote operations.
- Significant risk acceptance.

### 8.2 Approval Request

An approval request must identify:

- Request ID.
- Related Plan ID, when applicable.
- Related Task ID, when applicable.
- Requesting agent.
- Reason for approval.
- Proposed action.
- Scope and impact.
- Relevant evidence.
- Risks.
- Alternatives where applicable.
- Consequences of rejection.

Request ID is required for approval requests associated with a development workflow.

Plan ID and Task ID must be included when applicable.

An approval request may exist before a Task has been generated.

The absence of a Task ID must not prevent approval of a Request-level or Plan-level decision.

### 8.3 Approval Outcomes

The Runtime must distinguish:

- Approved.
- Rejected.
- More Information Required.
- Cancelled.

The outcome must be recorded.

Approval applies only to the action and scope described in the request.

A material change to the proposed action requires a new approval request.

### 8.4 Resumption and Rejection Handling

After the user responds, the Runtime must:

1. Validate the response.
2. Record the decision.
3. Update the pending approval record.
4. Verify that the conditions for resumption are satisfied.
5. Determine the appropriate next workflow action.

The Runtime must handle approval outcomes as follows:

| Outcome | Required Behavior |
|---|---|
| `Approved` | Authorize only the action and scope specified in the approval request. Resume the interrupted workflow when prerequisites remain satisfied. |
| `Rejected` | Do not execute the proposed action. Return the decision to PM for evaluation of alternatives or task cancellation. |
| `More Information Required` | Keep the workflow in `WaitingForUser` until the required information is obtained. |
| `Cancelled` | Cancel the relevant pending operation or workflow according to the scope of the cancellation. |

A rejected approval must not be interpreted as permission to perform an alternative action.

PM must determine whether to:

- Propose a revised action.
- Replan the affected task.
- Remove or defer an optional task.
- Request a new user decision.
- Cancel the affected task or workflow.

When an approval is rejected, the workflow must remain paused until PM has established a valid next action.

The Runtime must not automatically resume the previously interrupted operation after rejection.

The workflow must not restart from the beginning unless explicitly required.

The previous workflow state must be restored only when the approved or otherwise authorized continuation remains valid.

## 9. Failure and Recovery

### 9.1 Failure Classification

Failures should be classified into:

- Agent execution failure.
- Tool execution failure.
- Build or test failure.
- Dependency failure.
- Permission failure.
- Invalid workflow transition.
- Data persistence failure.
- Unrecoverable system failure.

The failure record must include the observed cause and supporting evidence where available.

### 9.2 Retry Policy

Retries may be performed when:

- The operation is safe to repeat.
- Required prerequisites remain satisfied.
- The failure is considered transient or correctable.
- Retry limits have not been reached.

Non-idempotent or destructive operations must not be retried automatically without validating their current state.

### 9.3 Recovery

Recovery must use persisted workflow state.

The Runtime should restore:

- Current workflow state.
- Current task.
- Task dependencies.
- Agent assignments.
- Pending approvals.
- Agent reports.
- Execution history.
- Git state.
- Build and test evidence.
- Outstanding defects.
- Relevant document references.

The Runtime must verify that restored state is consistent with the current project and execution environment.

If consistency cannot be established, the workflow must enter a safe blocked or failed condition rather than continuing on assumptions.

### 9.4 Cancellation

The user may cancel an active workflow.

Cancellation must:

- Stop or cancel active operations where possible.
- Prevent new task execution.
- Preserve execution history.
- Preserve user changes.
- Record the cancellation reason.
- Identify incomplete work.

Cancellation must not automatically delete generated files, revert changes, or rewrite Git history.

## 10. Persistent Workflow State

The Runtime must persist enough information to support interruption, recovery, and auditability.

The persisted workflow record should include:

| Category | Information |
|---|---|
| Workflow identity | Workflow ID, creation time, current Request ID |
| Request | Original user instruction, structured analysis, Request status |
| Plan | Plan ID, Plan document reference, approval status, approved revision, revision history |
| Task registration | Generated Task document references, registration status, registration evidence |
| Task assignment | Task IDs, Plan ID, assigned roles, assignment records |
| Workflow status | Current state, previous state, transition history |
| Task state | Task IDs, statuses, dependencies, acceptance criteria |
| Agent activity | Agent role, execution start/end, reports |
| Approvals | Request ID, related Plan ID and Task ID when applicable, decision, scope, evidence |
| Execution | Commands, results, exit codes, relevant logs |
| Implementation | Changed files, commit identifiers |
| Verification | Test results, defects, review findings |
| Documentation | Updated documents and references |
| Plan completion | Plan-level acceptance evaluation, completion evidence, PM approval |
| Recovery | Checkpoint, interruption reason, resume conditions |

The Runtime must preserve the relationship between the Request, its official Plan, and all associated Tasks.

The Runtime must not depend on in-memory LLM context as the sole source of workflow state.

Manual and automated document operations must produce equivalent persistent records sufficient for recovery and auditability.

## 11. Transition Validation

Before applying a state transition, the Runtime must validate:

1. The requested transition is allowed.
2. The requesting role is authorized.
3. Required task dependencies are satisfied.
4. Required deliverables exist.
5. Required evidence is available.
6. Required approvals are recorded.
7. No blocking condition prevents progression.
8. The transition does not violate permission boundaries.

Rejected transitions must be recorded with their reason.

Agents must not bypass transition validation by modifying persisted workflow data directly.

## 12. Workflow Completion

A workflow may enter `Completed` only when:

- The originating Request has been addressed.
- An official Plan has been approved.
- All mandatory Tasks have been approved as `Completed`.
- All mandatory dependencies have been satisfied.
- Plan-level acceptance conditions have been evaluated.
- The intended outcome of the Plan has been achieved.
- Required builds and tests have been executed.
- Independent verification has been completed where required.
- Required review has been completed.
- Documentation has been synchronized.
- Required user approvals have been recorded.
- Outstanding issues and limitations have been disclosed.
- PM has approved Plan completion based on the available evidence.

Task completion and Plan completion are separate approval decisions.

A workflow must not enter `Completed` solely because all generated Tasks have reached a terminal state.

If a requirement cannot be fulfilled, PM must report the reason and impact.

A partial result must not be presented as complete.

### 12.1 Mandatory and Optional Tasks

The approved Plan must distinguish mandatory Tasks from optional Tasks.

A workflow may enter `Completed` when:

- All mandatory Tasks have been approved as `Completed`.
- All mandatory dependencies have been satisfied.
- All required acceptance criteria have been evaluated.
- Any optional Tasks that were not executed are explicitly identified.
- The omission of optional Tasks does not violate the originating Request or approved Plan completion conditions.
- PM has accepted the completion evidence and approved Plan completion.

An optional Task must not be silently omitted.

If a Task originally classified as optional becomes necessary to satisfy a mandatory requirement, it must be reclassified through the applicable planning and approval process.

A failed mandatory Task prevents workflow completion unless an authorized requirement or Plan change explicitly changes its mandatory status or removes the affected requirement.

### 12.2 Workflow Failure and Partial Completion

A workflow that cannot satisfy its mandatory completion conditions must not enter `Completed`.

If execution must stop while some Tasks remain incomplete, PM must report:

- Completed Tasks.
- Failed Tasks.
- Blocked Tasks.
- Unexecuted Tasks.
- Requirements that remain unsatisfied.
- Known limitations.
- The reason further progress is not possible.

The workflow must distinguish successful completion from partial completion and unrecoverable failure.

### 12.1 Mandatory and Optional Tasks

The approved development plan must distinguish mandatory tasks from optional tasks.

A workflow may enter `Completed` when:

- All mandatory tasks have been completed.
- All mandatory dependencies have been satisfied.
- All required acceptance criteria have been evaluated.
- Any optional tasks that were not executed are explicitly identified.
- The omission of optional tasks does not violate the initial user requirement or approved completion conditions.
- PM has accepted the completion evidence.

An optional task must not be silently omitted.

If a task originally classified as optional becomes necessary to satisfy a mandatory requirement, it must be reclassified through the applicable planning and approval process.

A failed mandatory task prevents workflow completion unless an authorized requirement change explicitly changes its mandatory status or removes the affected requirement.

### 12.2 Workflow Failure and Partial Completion

A workflow that cannot satisfy its mandatory completion conditions must not enter `Completed`.

If execution must stop while some tasks remain incomplete, PM must report:

- Completed tasks.
- Failed tasks.
- Blocked tasks.
- Unexecuted tasks.
- Requirements that remain unsatisfied.
- Known limitations.
- The reason further progress is not possible.

The workflow must distinguish successful completion from partial completion and unrecoverable failure.

## 13. Workflow Auditability

The Runtime should preserve a traceable record of important workflow events.

Examples include:

- Workflow creation.
- State transitions.
- Task creation and assignment.
- Agent execution.
- Tool execution.
- File modifications.
- Git operations.
- Approval requests and outcomes.
- Defect reports.
- Verification results.
- Review findings.
- Recovery and cancellation.

Audit records should distinguish observed events from agent-generated explanations.

Sensitive information such as credentials, access tokens, and private keys must not be stored in ordinary workflow logs.

## 14. Relationship to Other Documents

This document must be read together with:

- `docs/ProjectCharter.md`
- `docs/DocumentationGovernance.md`
- `docs/agents/AgentBaseContract.md`
- Applicable role-specific Agent Contracts.

The Project Charter defines project-wide purpose and principles.

Agent Contracts define responsibilities and permissions.

Documentation Governance defines documentation management.

This document defines the controlled development workflow and its runtime behavior.

Templates under `docs/templates/` define the formal communication structures used by the workflow.

If a conflict is identified, it must be reported and resolved through the applicable approval process. This document must not silently override higher-level project policies or agent authority boundaries.


The Development Protocol defines common AI development operating procedures and their conceptual relationship to PDCA.

The AI Interaction Protocol defines the structure of AI instructions and outputs.

Protocol Evolution defines the controlled process for changing these protocols.

These documents supplement this workflow specification.

They do not independently define or override workflow states, transition rules, or runtime permissions.
