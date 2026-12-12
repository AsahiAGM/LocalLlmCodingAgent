# PlanProposal Review — Related Document Change Proposals

**Source:** Two independent reviews of `docs/templates/PlanProposal.md`
**Purpose:** Identify changes to other LLCA documents and templates that may be necessary to support the revised PlanProposal structure.
**Status:** Proposed / Not Yet Approved

---

## 1. RPT Model

**Target:** `docs/architecture/RequestPlanTaskModel.md`

### 1.1 Plan and Plan Proposal Relationship

Clarify the relationship between Plan and Plan Proposal.

Proposed model:

- One Request has one official Plan.
- A Plan Proposal may have multiple revisions.
- Approval of a specific Proposal Revision establishes the initial approved version of the official Plan.
- Subsequent Plan changes require a new revision and the applicable approval process.
- Plan Proposal is a pre-approval representation of the Plan, not an independent RPT entity.

The distinction between a Proposal Revision and an official Plan revision must be explicit.

### 1.2 Task Candidate Relationship

Define Task Candidate as a provisional planning element rather than an independent RPT entity.

Clarify:

- A Plan Proposal may contain multiple Task Candidates.
- Task Candidates do not have execution authority.
- Formal Tasks are created through the approved Task formalization process.
- Each formal Task must preserve its origin:
  - Source Plan ID
  - Source Proposal Revision
  - Source Candidate ID

### 1.3 Candidate-to-Task Mapping

Introduce or reference a mapping between Task Candidates and formal Tasks.

Example:

| Plan ID | Proposal Revision | Candidate ID | Formal Task ID |
|---|---|---|---|
| PLAN-001 | 1.0 | TC-01 | TASK-001 |
| PLAN-001 | 1.0 | TC-02 | TASK-002 |

The authoritative location and lifecycle of this mapping must be defined.

### 1.4 Requirement Traceability

Clarify the relationship between Requirements and Plan Acceptance Criteria.

Proposed relationships:

- A Requirement describes an obligation derived from the Request.
- A Plan Acceptance Criterion defines a verifiable condition for determining whether the Plan has achieved its intended outcome.
- A Verification Method defines how an acceptance criterion is evaluated.
- Task Candidates identify the proposed work contributing to the satisfaction of Requirements.

Requirement, Plan Acceptance Criterion, Verification, and Task Candidate must remain distinct concepts.

### 1.5 Request Modification

Define how changes to an existing Request affect its associated Plan.

At minimum, distinguish:

- Changes that do not alter the original intent.
- Changes that alter requirements, constraints, or expected outcomes.

For changes affecting the original intent, require impact assessment and an authorized decision on whether the existing Plan should be revised, retained, or replaced.

Preserve Request history rather than silently overwriting the original instruction.

---

## 2. Workflow Specification

**Target:** `docs/architecture/WorkflowSpecification.md`

### 2.1 Proposal Approval Integrity

Clarify that approval applies to an exact Proposal Revision and its content identity.

The authoritative approval record should identify:

- Plan ID
- Proposal Revision
- Content Digest
- Decision ID or Approval Record ID
- Approver
- Decision
- Conditions, if any

The Runtime should verify that the submitted content matches the approved content before treating it as approved.

The digest algorithm and canonicalization procedure belong to Runtime design, not this workflow document.

### 2.2 Proposal Revision State Transitions

Define the permitted transitions between:

- Draft
- SubmittedForReview
- ChangesRequested
- Approved
- Rejected
- Withdrawn

Clarify which transitions are performed by the proposal author, PM, or Runtime.

A proposal author must not be able to establish approval by editing the Proposal Status field.

### 2.3 Request Change Handling

Define the impact-assessment procedure when a Request changes after Plan approval.

The workflow should not automatically invalidate every approved Plan. It should require impact assessment and an authorized decision.

### 2.4 Task Candidate Promotion

Clarify the transition from Task Candidate to formal Task.

The workflow should preserve:

- Source Plan ID
- Source Proposal Revision
- Source Candidate ID
- Formal Task ID
- Registration status
- Assignment status

Task Candidate approval or Plan approval alone must not be interpreted as execution authorization.

### 2.5 Plan Acceptance and Completion

Ensure the workflow distinguishes:

- Task completion approval
- Plan-level acceptance evaluation
- Plan completion approval
- Workflow completion

A Plan must not be treated as completed merely because all Task Candidates have been converted into Tasks or because execution has stopped.

---

## 3. Role Definitions and Agent Contracts

**Targets:**
- `docs/agents/AgentBaseContract.md`
- `docs/agents/PM.md`
- `docs/agents/Development.md`
- Other role-specific contracts, if applicable

### 3.1 Proposal Author Responsibilities

Clarify that DD/PD may propose:

- Requirements interpretation
- Technical approach
- Task decomposition
- Proposed priorities
- Proposed exclusions
- Verification strategy
- Automation handling
- Escalation conditions

These are recommendations and must not be represented as final PM decisions.

### 3.2 PM Responsibilities

Clarify PM authority over applicable decisions, including:

- Reviewing the interpretation of the Request
- Confirming scope and exclusions
- Approving or rejecting the Plan Proposal
- Resolving priority conflicts
- Confirming approval and escalation requirements
- Formalizing or authorizing Task creation according to Workflow rules

The exact authority must remain consistent with the existing PM role definition and governance.

### 3.3 Runtime Responsibilities

Where Runtime is introduced, distinguish its mechanical responsibilities from agent judgment.

Examples:

- ID allocation
- Revision management
- Content digest generation
- Approval integrity verification
- Reference validation
- Placeholder detection
- State transition enforcement
- Artifact registration
- Rendering and validation

Runtime must enforce existing authority rules rather than create new decision authority.

### 3.4 Evidence-Based Statements

Require agents to distinguish:

- Verified facts
- Unverified facts
- Assumptions
- Recommendations
- Decisions

Where a factual claim materially affects planning or implementation, the agent should provide a source reference.

---

## 4. Approval and Decision Templates

**Targets:**
- `docs/templates/ApprovalRequest.md`
- `docs/templates/ProtocolChangeProposal.md`
- Any existing Decision Record template or specification

### 4.1 Approval Record Separation

Review whether the current approval mechanism can serve as the authoritative record for Plan approval.

Do not create a duplicate approval mechanism if an existing Decision Record or approval artifact can fulfill the requirement.

The approval record should identify the exact approved artifact revision and, when supported by Runtime, its content digest.

### 4.2 Approval Scope

Clarify whether approval applies to:

- An entire Plan Proposal
- A specific Plan revision
- A Task
- A project-level or protocol-level decision

For the current Plan model, retain whole-Plan approval. Do not introduce Task Candidate-level partial approval without an explicit Workflow and governance change.

### 4.3 Approval Conditions

Clarify how conditional approval is represented.

Conditions must identify:

- The condition
- The affected scope
- Whether it blocks Task formalization, assignment, execution, or Plan completion
- The authority responsible for determining whether the condition is satisfied

---

## 5. Task Templates

**Targets:**
- `docs/templates/TaskAssignment.md`
- New `docs/templates/TaskDefinition.md`

### 5.1 TaskDefinition

Introduce a provisional TaskDefinition template to represent the formalization-ready details derived from an approved Task Candidate.

It should preserve:

- Source Request ID
- Source Plan ID
- Source Proposal Revision
- Source Candidate ID
- Proposed Task objective
- Scope
- Acceptance criteria
- Dependencies
- Expected deliverables
- Verification requirements
- Escalation and stop conditions

TaskDefinition is a provisional artifact and must not itself authorize execution.

### 5.2 TaskAssignment

The formal TaskAssignment should retain the source Candidate reference.

Proposed additional fields:

| Field | Purpose |
|---|---|
| Source Plan ID | Identifies the originating Plan |
| Source Proposal Revision | Identifies the approved proposal revision |
| Source Candidate ID | Identifies the originating Task Candidate |
| Source TaskDefinition Reference | Identifies the formalization source |
| Task ID | Identifies the formal Task |

The promotion from TaskDefinition to TaskAssignment should preserve content and traceability.

Avoid regenerating the entire TaskAssignment from scratch if the source TaskDefinition already contains the approved information.

### 5.3 Task Acceptance Criteria

Ensure Task-level acceptance criteria can be traced to the related Requirements and Task Candidate.

Task completion must not be confused with Plan-level acceptance.

---

## 6. Report Templates

**Targets:**
- `docs/templates/ImplementationReport.md`
- `docs/templates/TestReport.md`
- `docs/templates/ReviewReport.md`
- `docs/templates/CompletionReport.md`
- `docs/templates/DocumentationReport.md`

### 6.1 Traceability References

Where relevant, reports should identify:

- Request ID
- Plan ID
- Proposal Revision
- Task ID
- Source Candidate ID
- Related Requirement IDs
- Related Acceptance Criterion IDs
- Verification IDs

Avoid requiring every report to duplicate all upstream information. Use references to authoritative artifacts.

### 6.2 Evidence References

Reports should identify evidence through stable artifact references.

Where applicable, record:

- Artifact ID
- Revision
- Path or URI
- Artifact type
- Verification status

A statement that a test or review passed should be supported by traceable evidence.

### 6.3 Commit and Repository Evidence

Clarify how repository state and implementation commits are recorded.

The final implementation Commit SHA should be recorded only after the relevant implementation commit is established.

Avoid requiring a report to contain a Commit SHA that points to a commit containing the report itself, which can create a self-reference problem.

The exact Git verification procedure should be defined separately and mechanically enforced where possible.

### 6.4 CompletionReport

Clarify the distinction between:

- Task completion report
- Plan completion evaluation
- Workflow completion report

A Task completion report must not imply that the entire Plan or Workflow is complete.

---

## 7. Artifact Handoff

**New template:** `docs/templates/ArtifactHandoff.md`

Introduce a common artifact handoff structure for transferring outputs between roles and workflow stages.

It should identify:

- Handoff ID
- Source and destination roles
- Related Request / Plan / Task IDs
- Artifact IDs and revisions
- Paths or URIs
- Artifact status
- Required follow-up actions
- Validation results
- Blocking issues

The handoff should reference artifacts rather than copy their contents unnecessarily.

The template must support both manual handoff and future Runtime-driven ToolCalling.

---

## 8. Template Governance and Common Conventions

**Targets:**
- `docs/DocumentationGovernance.md`
- `docs/templates/README.md`

### 8.1 Common Template Metadata

Define common metadata fields across templates where appropriate:

- Template Version
- Artifact ID
- Artifact Revision
- Artifact Status
- Created By
- Created Date
- Last Updated
- Related Artifact References

Do not assume every artifact needs every field. Define applicability by artifact type.

### 8.2 Requiredness Classification

Standardize field requirement labels:

- `Required`: Always required.
- `Conditional`: Required when a defined condition applies.
- `Optional`: May be omitted.

The condition for a Conditional field must be explicit.

### 8.3 Not Applicable Representation

Define a common representation for non-applicable fields.

Prefer an explicit status and reason over an empty field.

The exact Markdown representation and future JSON representation should be consistent.

### 8.4 Placeholder Convention

Define one placeholder convention for templates.

The convention must make it possible for a Validator to distinguish:

- Unfilled placeholders
- Explicitly unknown values
- Not-applicable values
- Valid completed values

Submitted artifacts must not contain unresolved placeholders.

### 8.5 Common Vocabulary

Introduce a shared vocabulary specification for values such as:

- Artifact Status
- Priority
- Likelihood
- Impact
- Proposed Handling
- Verification Status
- Approval Decision
- Role Names

Do not independently redefine the same vocabulary in multiple templates.

### 8.6 Template Versioning

Define Template Version separately from artifact Revision.

A Template Version change must not silently alter the meaning of an existing artifact.

---

## 9. Runtime and Tool Architecture

**Target:** Future Runtime / Tool specifications

These are future design requirements, not immediate changes to the current templates.

### 9.1 Renderer

The Renderer should convert canonical structured information into human-readable artifacts.

Examples:

- Task Candidate details into overview tables.
- Structured references into Markdown links or tables.
- Approval records into read-only approval status views.

Rendered views must not become independent sources of truth.

### 9.2 Validator

The Validator should mechanically check:

- Required fields
- Placeholder remnants
- ID uniqueness
- Reference resolution
- Requirement-to-PAC coverage
- PAC-to-VER coverage
- TC-to-REQ references
- Candidate dependency validity
- Dependency cycles
- Approval revision and digest consistency
- Source references during Task formalization
- Artifact handoff completeness

The Validator should report errors separately from warnings.

### 9.3 Runtime State Enforcement

Runtime should enforce:

- Artifact state transitions
- Revision immutability after submission
- Approval scope
- Execution authorization
- Task registration and assignment prerequisites
- Required handoff conditions

The LLM must not be the sole enforcement mechanism for these rules.

### 9.4 Structured Data and Rendering

The eventual structured representation may use JSON or YAML, with Markdown as a human-readable rendered artifact.

The choice of canonical storage format should be made as part of Runtime architecture design, not assumed by this proposal.

---

## 10. Implementation Priority

| Priority | Target | Proposed Work |
|---|---|---|
| P0 | PlanProposal | Complete logical structure and authority separation |
| P1 | RPT Model | Clarify Plan Proposal, Task Candidate, and formal Task relationships |
| P1 | TaskDefinition / TaskAssignment | Define Candidate-to-Task promotion and traceability |
| P1 | ApprovalRequest / Decision | Define authoritative approval reference and scope |
| P1 | Workflow Specification | Define approval integrity and promotion workflow |
| P2 | Report Templates | Add consistent traceability and evidence references |
| P2 | ArtifactHandoff | Introduce structured artifact transfer |
| P2 | Agent Contracts | Clarify proposal, decision, and enforcement responsibilities |
| P2 | Documentation Governance | Define common template conventions |
| P3 | Runtime Architecture | Implement Renderer, Validator, and state enforcement |
| P3 | Schema | Define machine-readable field schemas and enumerations |

Priorities are provisional and subject to PM review.

---

## 11. Scope and Limitations

This proposal does not authorize immediate modification of all listed documents.

Before modifying each target:

1. Inspect the current document.
2. Identify existing rules that already satisfy the proposed requirement.
3. Identify contradictions or duplication.
4. Prepare a targeted change proposal.
5. Obtain the applicable approval.
6. Apply the change and verify references.

Do not change the RPT model, role authority, approval policy, or Workflow semantics merely to accommodate a template.

The purpose is to make the templates consistent with the existing project model while identifying genuine model gaps for separate consideration.