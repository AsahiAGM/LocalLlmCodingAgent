# Request, Plan, and Task Model

**Status:** Draft  
**Document Type:** Development Management Data Model  
**Location:** `docs/architecture/RequestPlanTaskModel.md`

## 1. Purpose

This document defines the common data model for Request, Plan, and Task (RPT) used in the LocalLlmCodingAgent development process.

It establishes:

- The meaning and responsibilities of each entity.
- Relationships between entities.
- Identification and traceability requirements.
- Approval and lifecycle principles.
- The relationship between planning and task execution.

This document defines the information model. It does not define workflow states, runtime transitions, or execution procedures.

Those responsibilities belong to the Workflow Specification.

## 2. Entity Definitions

### 2.1 Request

A Request represents a user's instruction or development requirement submitted to the project.

It is the originating input for a development initiative.

PM is responsible for analyzing the Request and organizing its contents into a structured form.

A Request should identify:

- Request ID.
- Original user instruction.
- Intended outcome.
- Functional and non-functional requirements.
- Constraints.
- Priority.
- Acceptance expectations.
- Known risks and dependencies.
- Unresolved questions.
- Current status.

The original user instruction must remain distinguishable from PM's interpretation and analysis.

PM must not silently change the meaning of the original Request.

### 2.2 Plan

A Plan represents the approved solution and implementation strategy for a Request.

It describes what must be done and how the intended outcome will be achieved.

A Plan is initially prepared as an unapproved proposal.

Development Design (DD) and Programming Development (PD) are responsible for preparing the technical solution proposal within their respective responsibilities.

PM is responsible for evaluating the proposal, coordinating necessary revisions, approving the Plan, and maintaining its official record.

A Plan should identify:

- Plan ID.
- Related Request ID.
- Objective.
- Proposed solution.
- Scope and exclusions.
- Technical approach.
- Required Tasks.
- Task dependencies.
- Risks and constraints.
- Acceptance conditions.
- Expected deliverables.
- Approval status.
- Plan completion status.

A proposed Plan must not be treated as an approved implementation authority.

Tasks intended to execute a Plan may be formally issued only after the Plan has received the required approval.

### 2.3 Task

A Task represents a bounded unit of authorized work required to execute an approved Plan.

A Plan may contain multiple Tasks.

Each Task must have:

- Task ID.
- Related Plan ID.
- Objective.
- Scope.
- Assigned role.
- Required inputs.
- Constraints.
- Dependencies.
- Acceptance criteria.
- Expected deliverables.
- Required verification and reporting conditions.

Task execution and verification records must remain distinguishable from the original Task definition.

PM is responsible for formal Task issuance, assignment, coordination, and final completion evaluation.

The assigned agent is responsible for executing the Task and reporting its results.

A Task is not considered completed solely because the assigned agent reports that its work is finished.

## 3. Entity Relationships

The mandatory relationship is:

- One Request has exactly one official Plan.
- One Plan may contain one or more Tasks.
- Each Task belongs to one official Plan.

```text
Request (1)
    |
    | 1:1
    v
Plan (1)
    |
    | 1:N
    v
Task (N)
```

Every formal Plan must reference its originating Request ID.

Every formal Task must reference its originating Plan ID.

These references must be preserved in reports and other relevant project records.

### 3.1 Plan Proposal

Multiple draft Plan proposals for one Request may be supported in a future extension.

The initial model requires only one active Plan proposal at a time.

Regardless of the number of proposals, exactly one Plan may become the official Plan for a Request.

An unapproved proposal must not be treated as an official Plan.

## 4. Responsibility and Authority

| Activity | Responsible Role |
|---|---|
| Submit Request | User |
| Analyze and structure Request | PM |
| Prepare technical Plan proposal | DD / PD |
| Review Plan proposal | PM |
| Approve and formalize official Plan | PM, subject to required higher-level approval |
| Decompose Plan into Tasks | PM, with DD / PD input as necessary |
| Issue and assign Tasks | PM |
| Execute assigned Tasks | Assigned agent |
| Report Task results | Assigned agent |
| Evaluate and approve Task completion | PM |
| Evaluate and approve Plan completion | PM |

PM must not approve a Plan that materially conflicts with its originating Request or governing project requirements.

Approval requirements established by the Project Charter and other authoritative governance documents remain applicable.

PM approval does not replace user approval when a decision requires user authority.

## 5. Lifecycle Principles

### 5.1 Request

A Request is created when a user submits a development instruction.

PM analyzes it and identifies any ambiguities or missing information that materially affect planning.

The Request remains the origin of traceability throughout the associated Plan and Tasks.

### 5.2 Plan

The Plan proposal is prepared in response to the structured Request.

PM evaluates whether the proposal:

- Addresses the Request.
- Respects project constraints.
- Defines a feasible solution.
- Identifies required work.
- Provides sufficient conditions for Task decomposition and evaluation.

If revisions are required, the proposal is returned to its authors.

Once accepted and all required approvals are obtained, it becomes the official Plan.

### 5.3 Task

PM decomposes the official Plan into executable Tasks.

Each Task must have a clear scope and acceptance criteria.

Task issuance must not authorize work outside the approved Plan.

If execution reveals that the Plan must materially change, the change must be evaluated and approved through the applicable change-management process before affected work proceeds.

## 6. Completion Semantics

Task completion and Plan completion are separate decisions.

A Task may be approved as Completed when its acceptance criteria, deliverables, and required verification conditions have been satisfied and PM has accepted the evidence.

A Plan may be approved as Completed only when:

- All mandatory Tasks have been approved as Completed.
- Required Plan-level acceptance conditions have been evaluated.
- The intended outcome of the Request has been achieved.
- Outstanding issues and limitations have been evaluated.
- PM has accepted the overall completion evidence.

The absence of pending Tasks does not, by itself, establish Plan completion.

A Plan may remain incomplete when a mandatory Task has failed, been cancelled, or has not been issued.

## 7. Relationship to Workflow

Request, Plan, and Task are information entities.

Workflow is the process that manages their progression and execution.

Workflow may reference and update their lifecycle status, but it is not itself an RPT entity.

Workflow state transitions, execution order, agent handoffs, approval handling, interruption, recovery, and runtime persistence are defined separately in:

`docs/architecture/WorkflowSpecification.md`

This document must not be interpreted as defining or replacing those runtime mechanisms.

## 8. Relationship to Other Documents

This document must be read together with:

- `docs/ProjectCharter.md`
- `docs/agents/PM.md`
- `docs/agents/Development.md`
- `docs/protocol/DevelopmentProtocol.md`
- `docs/architecture/WorkflowSpecification.md`
- Applicable templates under `docs/templates/`

The Project Charter defines project-wide authority and principles.

Agent Contracts define role responsibilities.

Development Protocol defines common AI operating practices.

Workflow Specification defines process execution and runtime behavior.

Templates define formal document structures for individual entities and communications.

---

End of Request, Plan, and Task Model.