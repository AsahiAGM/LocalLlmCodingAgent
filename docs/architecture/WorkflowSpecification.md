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

## 3. Workflow Structure

The standard development lifecycle is:

```text
User Requirement
      |
      v
Requirement Analysis
      |
      v
Planning and Task Decomposition
      |
      v
Documentation Preparation
      |
      v
Implementation
      |
      v
Independent Verification
      |
      +---- Defects Found
      |          |
      |          v
      |      Development Correction
      |          |
      |          +---- Re-verification
      |
      v
Independent Review
      |
      +---- Findings Require Correction
      |          |
      |          v
      |      Responsible Agent
      |          |
      |          +---- Re-verification / Re-review
      |
      v
Documentation Synchronization
      |
      v
Completion Evaluation
      |
      +---- More Tasks Remain
      |          |
      |          v
      |      Next Task
      |
      v
Project Completion
```

The workflow may include additional investigation, clarification, or approval stages when required.

## 4. Workflow States

### 4.1 Primary States

The Agent Runtime should support the following conceptual workflow states.

| State | Description |
|---|---|
| `Idle` | No active development workflow |
| `Analyzing` | PM is analyzing the user requirement |
| `Planning` | PM is preparing the development plan and tasks |
| `Preparing` | Required specifications and documentation are being prepared |
| `Ready` | Required prerequisites are satisfied and work can begin |
| `Implementing` | Development is performing implementation work |
| `Verifying` | Debugger / Tester is independently verifying the implementation |
| `Reviewing` | Review is evaluating the assigned deliverables |
| `SynchronizingDocumentation` | Documentation is being synchronized with approved decisions and verified implementation |
| `EvaluatingCompletion` | PM is evaluating acceptance criteria and completion evidence |
| `WaitingForUser` | Workflow is paused pending user input or approval |
| `Blocked` | Progress cannot continue because of an unresolved dependency or condition |
| `Failed` | The workflow cannot continue due to an unrecoverable execution or process failure |
| `Cancelled` | The user or an authorized runtime operation has cancelled the workflow |
| `Completed` | All required workflow completion conditions have been satisfied |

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

## 5. Task States

Task status must be managed independently from workflow state.

The following conceptual task statuses should be supported:

| Status | Description |
|---|---|
| `NotStarted` | Task has not begun |
| `InProgress` | Task is being executed |
| `Blocked` | Task cannot proceed |
| `AwaitingVerification` | Implementation has been handed off for independent verification |
| `AwaitingReview` | Required verification has been completed and the task awaits review |
| `AwaitingUserApproval` | User approval is required |
| `Completed` | Task acceptance conditions have been satisfied |
| `Failed` | Task cannot be completed under the current conditions |
| `Cancelled` | Task has been cancelled |

Task statuses must not be changed solely by an agent's assertion.

The Runtime must validate the corresponding task events and required evidence.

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

## 6. Standard Workflow Transitions

### 6.1 Requirement Analysis

**Initial state:** `Idle`  
**Next state:** `Analyzing`

PM receives the user's requirement and identifies:

- Intended outcome.
- Functional requirements.
- Non-functional requirements.
- Constraints.
- Dependencies.
- Acceptance criteria.
- Known risks.
- Unresolved questions.

If a material ambiguity exists, PM must request clarification.

The workflow enters `WaitingForUser` when the user must provide additional information.

### 6.2 Planning

**Previous state:** `Analyzing`  
**Next state:** `Planning`

PM decomposes the requirement into actionable tasks.

Each task must define:

- Task ID.
- Objective.
- Assigned agent.
- Scope.
- Required inputs.
- Dependencies.
- Expected deliverables.
- Acceptance criteria.
- Completion conditions.

PM must identify the required workflow stages for each task.

### 6.3 Documentation Preparation

**Previous state:** `Planning`  
**Next state:** `Preparing`

Documentation is prepared or updated as required.

This may include:

- Requirements.
- Approved specifications.
- Architecture documentation.
- Development plans.
- Task assignments.

Proposed decisions must be distinguishable from approved decisions.

Implementation must not begin when required approvals or mandatory specifications remain unresolved.

### 6.4 Ready for Execution

**Previous state:** `Preparing`  
**Next state:** `Ready`

The Runtime validates:

- Required task assignments exist.
- Dependencies are satisfied.
- Required approvals are recorded.
- Required documentation is available.
- Assigned agent permissions are valid.
- Execution prerequisites are satisfied.

The workflow may proceed to `Implementing` when these conditions are met.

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

### 6.9 Completion Evaluation

**Previous state:** `SynchronizingDocumentation`  
**Next state:** `EvaluatingCompletion`

PM evaluates the task and project against predefined acceptance criteria.

The evaluation must consider:

- Requirement satisfaction.
- Implementation evidence.
- Build results.
- Required test results.
- Independent verification.
- Review results.
- Documentation consistency.
- Outstanding issues.
- Known limitations.
- Required user approvals.

If a task remains incomplete, PM must determine the next valid action.

If additional tasks remain, the workflow returns to the appropriate planning or execution stage.

If all required conditions are satisfied, the workflow may enter `Completed`.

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
- Related Task ID.
- Requesting agent.
- Reason for approval.
- Proposed action.
- Scope and impact.
- Relevant evidence.
- Risks.
- Alternatives where applicable.
- Consequences of rejection.

### 8.3 Approval Outcomes

The Runtime must distinguish:

- Approved.
- Rejected.
- More Information Required.
- Cancelled.

The outcome must be recorded.

Approval applies only to the action and scope described in the request.

A material change to the proposed action requires a new approval request.

### 8.4 Resumption

After the user responds, the Runtime must:

1. Validate the response.
2. Record the decision.
3. Update the pending approval record.
4. Verify that the conditions for resumption are satisfied.
5. Resume from the appropriate workflow state.

The workflow must not restart from the beginning unless explicitly required.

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
| Workflow identity | Workflow ID, initial request, creation time |
| Workflow status | Current state, previous state, transition history |
| Planning | Approved plan, task list, dependencies |
| Task state | Task IDs, statuses, assignments, acceptance criteria |
| Agent activity | Agent role, execution start/end, reports |
| Approvals | Request ID, decision, scope, evidence |
| Execution | Commands, results, exit codes, relevant logs |
| Implementation | Changed files, commit identifiers |
| Verification | Test results, defects, review findings |
| Documentation | Updated documents and references |
| Recovery | Checkpoint, interruption reason, resume conditions |

The Runtime must not depend on in-memory LLM context as the sole source of workflow state.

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

- The initial user requirement has been addressed.
- Mandatory tasks have been completed.
- Acceptance criteria have been evaluated.
- Required builds and tests have been executed.
- Independent verification has been completed where required.
- Required review has been completed.
- Documentation has been synchronized.
- Required user approvals have been recorded.
- Outstanding issues and limitations have been disclosed.
- PM has evaluated the completion evidence.

If a requirement cannot be fulfilled, PM must report the reason and impact.

A partial result must not be presented as complete.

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