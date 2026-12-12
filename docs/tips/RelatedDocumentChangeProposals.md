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

---

## 12. PlanProposal v0.3 — Additional Design Findings

**Source:** PlanProposal Template Version 0.3 draft  
**Status:** Proposed / Not Yet Approved  
**Purpose:** Record additional design findings identified while restructuring the PlanProposal template. These findings supplement the proposals above and do not independently authorize changes to project policy, RPT definitions, or Workflow behavior.

### 12.1 Separation of Proposal Content and Runtime Metadata

The PlanProposal revision identified the need to distinguish three information layers:

1. **Proposal Identity and Content Payload**
   - Information that constitutes the submitted proposal.
   - Immutable after submission.
   - Any correction requires a new Proposal Revision.

2. **Runtime Metadata**
   - Proposal lifecycle status.
   - Submission events.
   - Approval and decision references.
   - Revision history.
   - Registration and processing information.

3. **Rendered Views**
   - Human-readable representations generated from proposal content and authoritative Runtime records.
   - Must not become independent sources of truth.

The proposal document should not be the authority for its own approval status or lifecycle state.

The Runtime should maintain authoritative lifecycle and approval information. A rendered document may display this information, but changing the rendered representation must not change the underlying records.

**Related targets:**
- `docs/templates/PlanProposal.md`
- `docs/DocumentationGovernance.md`
- `docs/architecture/WorkflowSpecification.md`
- Future Runtime and Artifact specifications

### 12.2 Approval Integrity and Content Identity

Approval must identify the exact submitted proposal content to which the decision applies.

The authoritative approval record should reference at least:

- Plan ID
- Proposal Revision
- Approved content identity or digest
- Decision or Approval Record ID
- Approver
- Decision
- Applicable conditions

The digest scope should distinguish immutable proposal content from Runtime metadata.

However, the following details remain unresolved and require a separate technical specification:

- Canonical serialization rules.
- Character encoding and line-ending normalization.
- Field and collection ordering.
- Whether creation metadata such as Prepared By and Prepared Date is included in the digest.
- How template-version changes affect digest calculation.
- How rendered views are excluded from or related to the digest.

The template must not imply that a digest is technically reliable until these rules are defined.

Digest generation and verification should be implemented by Runtime, not delegated solely to LLM interpretation.

**Related targets:**
- `docs/architecture/WorkflowSpecification.md`
- Approval and Decision Record specifications
- Future Runtime architecture and schema specifications

### 12.3 Proposal Revision, Plan Revision, and Template Version

Three different version concepts must remain distinguishable:

| Version | Meaning |
|---|---|
| Proposal Revision | Revision of a submitted or draft Plan Proposal |
| Plan Revision | Revision of the official Plan after approval |
| Template Version | Version of the document structure used to create the proposal |

These values must not be treated as interchangeable.

The relationship between Proposal Revision and official Plan Revision must be explicitly defined.

In particular, the project must determine:

- Whether the initial approved Proposal Revision establishes the initial Plan Revision.
- How subsequent approved proposal changes produce a new Plan Revision.
- Whether a Proposal Revision can exist without changing the official Plan.
- How approval records identify the exact Proposal Revision and resulting Plan Revision.

The current template draft uses an integer Proposal Revision, but this is a proposed convention rather than an established project-wide versioning rule.

**Related targets:**
- `docs/architecture/RequestPlanTaskModel.md`
- `docs/architecture/WorkflowSpecification.md`
- `docs/DocumentationGovernance.md`

### 12.4 Logical ID Continuity Across Revisions

Local identifiers require two separate concepts:

1. **Uniqueness scope:** The scope in which an identifier must be unique.
2. **Logical continuity:** Whether an identifier continues to represent the same logical item across revisions.

For example, a Task Candidate may retain its Candidate ID across Proposal Revisions when it continues to represent substantially the same unit of work.

Therefore, uniqueness rules must not accidentally prohibit legitimate ID continuity across revisions.

The project should define:

- Which IDs are local to a Plan.
- Which IDs are persistent across revisions.
- When an existing ID may be retained.
- When a new ID is required.
- How withdrawn, superseded, or replaced items remain traceable.
- How references distinguish a historical revision from the current logical item.

A qualified reference format such as:

`[Plan ID]@[Proposal Revision]#[Local ID]`

may be useful for identifying a specific historical item. However, this format should remain a proposal until a common project-wide reference convention is approved.

**Related targets:**
- `docs/architecture/RequestPlanTaskModel.md`
- `docs/DocumentationGovernance.md`
- `docs/templates/README.md`
- Future Common ID and Reference specification

### 12.5 Request Preservation and Requirement Traceability

The proposal should preserve the original Request separately from the proposal author's interpretation.

These serve different purposes:

- Original Request: authoritative record of the user's instruction.
- Request Interpretation: the proposal author's understanding.
- Requirement: a structured obligation derived from the Request.
- Plan Acceptance Criterion: a verifiable condition used to evaluate the Plan's outcome.

Duplicating the original Request text in the proposal may support manual handoff, but the source Request artifact must remain authoritative.

The project should decide whether the original text is:
- Embedded in the proposal as a convenience copy.
- Retrieved through a stable artifact reference.
- Rendered from the authoritative Request artifact.

If a copy is embedded, its relationship to the original must be clear, and it must not silently diverge from the source.

Requirement-to-PAC traceability should be checked mechanically where possible. Requirements that cannot be independently verified must have an explicit rationale rather than being silently omitted.

The exact relationship between Requirement, PAC, and Verification must remain consistent across the RPT model, templates, and Validator rules.

**Related targets:**
- `docs/architecture/RequestPlanTaskModel.md`
- `docs/templates/PlanProposal.md`
- Future Requirement and Acceptance Criteria specifications

### 12.6 Candidate Lifecycle and Candidate-to-Task Lineage

Task Candidates are provisional planning elements. They do not have execution authority.

The proposal structure should distinguish:

- Candidate proposal.
- Candidate withdrawal.
- Candidate supersession.
- Formal Task creation.
- Task registration.
- Task assignment.
- Execution authorization.

A Candidate ID should remain traceable even after withdrawal or supersession.

The promotion from a Task Candidate to a formal Task must preserve the source information and avoid unnecessary LLM regeneration of already-approved content.

The TaskDefinition-to-TaskAssignment promotion should be treated as a controlled transformation:

`Approved Task Candidate`
`    -> TaskDefinition`
`    -> TaskAssignment`
`    -> Registration`
`    -> Formal Assignment`

The transformation should preserve approved information and record any changes explicitly.

A TaskDefinition is a provisional formalization artifact; it must not itself authorize execution.

A TaskAssignment is the formal assignment artifact and must preserve the source Candidate and TaskDefinition references.

The exact registration and assignment state transitions remain governed by Workflow specifications.

**Related targets:**
- `docs/architecture/WorkflowSpecification.md`
- `docs/templates/TaskDefinition.md`
- `docs/templates/TaskAssignment.md`
- Candidate-to-Task mapping specification

### 12.7 External Decisions and Proposal Recommendations

A Plan Proposal contains recommendations, not authoritative decisions.

The following information should be distinguished:

- Proposed priority.
- Proposed exclusion.
- Proposed technical approach.
- Proposed approval or escalation point.
- PM evaluation.
- Authorized decision.
- Approval record.

PM confirmation and approval outcomes should be maintained in authoritative external records rather than mutable fields inside an immutable submitted proposal.

The proposal may identify decisions requested from PM, but it must not claim that a decision has been made.

Decision identifiers should follow the common project-wide ID convention.

The proposed `DRQ` prefix for decision requests and `OPN` for open items should be evaluated as part of common ID standardization. Their introduction in one template must not independently establish project-wide naming policy.

**Related targets:**
- `docs/templates/ApprovalRequest.md`
- Decision Record specification
- `docs/DocumentationGovernance.md`
- Common ID and Vocabulary specification

### 12.8 Manual Handoff and Future ToolCalling Compatibility

The current development process is manually orchestrated. Runtime automation is a future capability.

Templates and artifacts should therefore support both:

1. **Manual operation**
   - A human transfers the relevant document and references between roles.
   - Roles can understand the artifact without relying on hidden Runtime state.
   - Required information is explicit enough for independent review.

2. **Runtime-driven operation**
   - Runtime retrieves structured information.
   - Renderer generates canonical human-readable documents.
   - Validator checks structural and relational constraints.
   - Runtime manages registration, state transitions, and handoff.

The manual process should act as a practical test of future automation boundaries.

A user manually performing a Runtime responsibility during the current development phase does not mean that the responsibility permanently belongs to the user.

The design should identify the responsible component or role independently of whether the operation is currently automated.

**Related targets:**
- `docs/architecture/WorkflowSpecification.md`
- `docs/agents/AgentBaseContract.md`
- Role-specific agent contracts
- Future Runtime and ToolCalling specifications

### 12.9 Renderer and Validator Responsibility Boundaries

Renderer and Validator should be treated as distinct Runtime capabilities.

**Renderer responsibilities:**
- Convert canonical structured information into human-readable documents.
- Generate overview tables from detailed records.
- Display references and authoritative Runtime metadata.
- Produce consistent document layouts from templates.

**Validator responsibilities:**
- Check required and conditional fields.
- Detect unresolved placeholders.
- Check ID uniqueness within defined scopes.
- Resolve artifact references.
- Verify traceability relationships.
- Check dependency validity and cycles.
- Check approval revision and digest consistency.
- Verify required handoff information.

The LLM may interpret ambiguous content and propose corrections, but mechanical constraints should be checked by deterministic tools whenever possible.

Validation results should distinguish at least:
- Errors that prevent progression.
- Warnings requiring review.
- Informational findings.

The project must define which validation results block submission, approval, registration, assignment, or completion. A Validator finding must not independently grant or revoke decision authority unless the governing rules explicitly define that behavior.

**Related targets:**
- `docs/DocumentationGovernance.md`
- `docs/templates/README.md`
- Future Renderer and Validator specifications
- Future Runtime architecture

### 12.10 Deferred Common Specifications

The PlanProposal v0.3 design intentionally does not attempt to define every shared machine-readable convention inside one template.

The following should be handled as common specifications when their scope and dependencies are clear:

| Specification | Intended responsibility |
|---|---|
| Common ID Specification | ID formats, scope, uniqueness, continuity, and references |
| Common Vocabulary | Shared enumerated values and their meanings |
| Field Definition Specification | Field types, requiredness, conditions, and validation rules |
| Artifact Model | Artifact identity, revision, status, location, and relationships |
| Evidence Model | Evidence identity, provenance, verification, and references |
| Canonical Data Schema | Machine-readable representation and serialization rules |
| Renderer Specification | Deterministic document generation |
| Validator Specification | Mechanical validation rules and blocking behavior |

These specifications should not be introduced prematurely merely to make one template appear fully machine-readable.

The project should first identify shared requirements across multiple artifacts, then define common structures that reduce duplication without creating unnecessary complexity.

### 12.11 Additional Review Findings and Open Questions

The following issues were identified during the v0.3 restructuring and should be considered in subsequent reviews:

| ID | Finding / Question | Proposed Handling |
|---|---|---|
| PP30-01 | Prepared By and Prepared Date may be creation metadata rather than digest-bearing proposal content. | Define digest inclusion rules separately. |
| PP30-02 | Original Request text is duplicated when the source artifact is also referenced. | Decide whether embedding is required for manual handoff or should be a rendered convenience. |
| PP30-03 | Requirement-to-PAC coverage wording should be consistent across sections. | Standardize the rule and its exception conditions. |
| PP30-04 | Fields use values such as Yes/No/Conditional and Proposed/Withdrawn/Superseded before a common vocabulary is defined. | Identify provisional values and migrate to common vocabulary later. |
| PP30-05 | Expected Deliverables are not yet represented by a common structured Artifact model. | Defer detailed Deliverable IDs until the Artifact Model is defined. |
| PP30-06 | Verification activities and evidence requirements are partly expressed as prose. | Improve structure when the common Evidence Model is available. |
| PP30-07 | Validator examples do not yet distinguish universal validation rules from Plan-specific additional rules. | Define validation rule ownership and scope in the Validator specification. |
| PP30-08 | Qualified local references are not yet a project-wide convention. | Defer final syntax to the Common ID and Reference specification. |
| PP30-09 | Decision Request IDs may overlap conceptually with external Approval or Decision Records. | Define whether a separate Decision Request artifact is necessary. |
| PP30-10 | A manual workflow needs visible lifecycle information even before Runtime exists. | Define a temporary manual record or handoff convention without making the proposal payload mutable. |

### 12.12 Scope and Approval Boundary

This section records design findings and proposals derived from the PlanProposal v0.3 drafting process.

It does not:
- Approve PlanProposal v0.3.
- Establish a new RPT entity.
- Change existing role authority.
- Grant execution authority to Task Candidates or TaskDefinitions.
- Authorize changes to approval policy.
- Establish project-wide ID formats or enumerated vocabularies.
- Approve a Runtime architecture or implementation.

Each proposed change must be evaluated against the current authoritative documents before implementation.

The overall documentation consistency review should determine whether these findings are already addressed, conflict with existing rules, or require separate decisions.

---

---

## 13. PlanProposal v0.3 Review Findings

**Source:** Independent reviews of PlanProposal Template Version 0.3  
**Status:** Findings Consolidated / Proposed  
**Purpose:** Record additional findings from independent reviews. These findings supplement Section 12 and do not independently approve changes to the PlanProposal template or governing project specifications.

### 13.1 Input Data and Rendered Document Separation

The review identified ambiguity between the canonical information authored by an agent and the human-readable Markdown representation.

The project must distinguish:

1. **Canonical Input**
   - Structured information authored or modified by an agent.
   - The authoritative data used by Runtime and Validator.
   - Must have explicitly defined fields, types, and relationships.

2. **Rendered Document**
   - Human-readable representation generated by Renderer.
   - May include derived summaries, indexes, and Runtime metadata.
   - Must not become an independent source of truth.

3. **Authoring Interface**
   - The mechanism through which an agent or human supplies or modifies canonical information.
   - May initially be Markdown-based for manual operation.
   - Must not be confused with the final rendered representation.

The project must decide whether the initial implementation uses:
- Markdown as both authoring format and canonical representation.
- Structured YAML or JSON as canonical input, with Markdown generated by Renderer.
- A transitional approach supporting both.

The long-term architecture should avoid requiring LLMs to manually maintain redundant rendered views.

**Related targets:**
- `docs/templates/PlanProposal.md`
- Template Governance
- Future Canonical Data Schema
- Renderer and Runtime specifications

### 13.2 Single Source of Truth for Relationships

The review identified redundant relationship fields that can represent the same logical relationship from opposite directions.

Examples include:

- Requirement-to-PAC relationships.
- PAC-to-Verification relationships.
- Task Candidate-to-Verification relationships.

If both sides are independently authored, inconsistent references can occur.

The project should define one authoritative direction for each relationship.

For example:

- Verification records reference the PACs and Task Candidates they verify.
- PAC and Task Candidate reverse references are derived by Runtime.
- Rendered overview tables are generated from the authoritative relationship records.

A Field Definition specification should identify, for every relationship:

- Authoritative field.
- Referenced entity type.
- Cardinality.
- Whether the relationship is authored or derived.
- Validation requirements.
- Behavior when the referenced entity is withdrawn or superseded.

The principle is to store each logical relationship once whenever practical.

### 13.3 Conditional Requirements and Validator Rules

Examples in templates must not be mistaken for mandatory validation rules.

Conditional requirements should be explicitly defined.

Examples identified during the review:

- If `Clarification Required = Yes`, at least one corresponding Decision Request must exist.
- If an Open Item has a blocking scope of Plan Approval, an associated Decision Request must exist.
- If Proposed Exclusions are present, the required decision or approval references must be provided.
- A `Verified` status must have supporting evidence.
- Required relationships must resolve to existing artifacts.

The project should distinguish:

- Required fields.
- Conditionally required fields.
- Optional fields.
- Derived fields.
- Prohibited combinations.

Validator rules should have stable Rule IDs and define:

| Attribute | Purpose |
|---|---|
| Rule ID | Stable identifier for the rule |
| Target | Artifact, field, or relationship being checked |
| Condition | When the rule applies |
| Severity | Error, Warning, or Information |
| Failure Message | Deterministic explanation |
| Blocking Stage | Whether failure blocks submission, approval, registration, assignment, or completion |

A Validator finding must not independently grant approval or execution authority.

### 13.4 Placeholder Syntax and Detection

A template containing placeholders requires a deterministic placeholder convention.

The current use of multiple forms, such as `[REQ-ID]`, `[Proposed value]`, and `[Role]`, makes reliable detection difficult.

The project should define:

- One canonical placeholder syntax.
- Escaping rules for literal text that resembles a placeholder.
- Whether optional fields use a distinct placeholder form.
- How unresolved placeholders are detected.
- Which lifecycle stages prohibit unresolved placeholders.

Qualified references and ordinary bracketed prose must not be accidentally interpreted as unresolved placeholders.

Placeholder detection should be performed mechanically rather than relying exclusively on LLM judgment.

### 13.5 Prepared Date and Submission Events

Creation metadata and submission events represent different facts.

The project must distinguish:

- Proposal preparation or revision creation date.
- Finalization date.
- Submission event timestamp.
- Approval decision timestamp.

If Prepared Date remains in immutable proposal content, its meaning must be explicitly defined, such as the date on which that Proposal Revision was created.

If it instead represents submission time, it belongs in Runtime metadata.

The digest scope must be consistent with this decision.

### 13.6 Common Vocabulary and Structured Scope Types

Shared enumerated values should be defined centrally rather than independently by each template.

Examples include:

- Priority.
- Likelihood.
- Impact.
- Verification status.
- Candidate status.
- Issue status.

Values that combine a category with an identifier should not be modeled as a single enum.

For example, a blocking scope should be represented conceptually as:

- `scope_type`: `PlanApproval`, `SpecificTaskCandidate`, or `None`.
- `target_candidate_id`: required only when the scope type is `SpecificTaskCandidate`.

The exact vocabulary and field names remain subject to the Common Vocabulary and Field Definition specifications.

### 13.7 Revision-Qualified Reference Rules

Qualified references should identify a specific immutable revision.

The project should establish the following principles:

- A reference to a revision must identify that revision explicitly.
- An alias such as `latest` should not be used in immutable approval or traceability records.
- Historical references must remain resolvable after newer revisions are created.
- Reference syntax must support different artifact types and revision schemes.
- Identifier character restrictions or escaping rules must prevent delimiter ambiguity.

The currently proposed format:

`[Plan ID]@[Proposal Revision]#[Local ID]`

is a candidate convention, not yet an approved universal reference format.

The Common ID and Reference specification should define the final syntax.

### 13.8 Plan ID Issuance and Proposal Lifecycle

The timing of Plan ID issuance must be explicit.

A Plan Proposal requires a stable identifier before formal approval if it is to be referenced by approval requests, review records, and Task Candidates.

The project should decide whether:

- Plan ID is allocated when the Request is accepted for planning.
- Plan ID is allocated when the first Proposal is created.
- Plan ID is allocated only when the Proposal is approved.

If allocated before approval, the lifecycle must distinguish a proposed Plan from an approved official Plan.

The identifier's existence must not be interpreted as evidence of Plan approval.

### 13.9 Template Rules and Agent Instructions

A large collection of Usage Rules may be useful as a comprehensive specification but inefficient as a direct LLM instruction set.

The project should distinguish:

1. **Template Structure**
   - Defines the artifact's fields and organization.

2. **Template Governance**
   - Defines authoring rules, immutability, rendering, and lifecycle constraints.

3. **Agent Instructions**
   - Defines the limited set of actions and constraints an agent must follow for a particular operation.

4. **Validator Rules**
   - Defines deterministic checks and failure conditions.

Rules should have stable identifiers so that:
- Validator messages can refer to the exact rule.
- Agent instructions can reference authoritative rules without duplicating their full text.
- Rule changes can be traced across template versions.

Design principles such as manual-handoff compatibility and future ToolCalling support belong in governance or architecture documents, not in a long list of field-authoring instructions.

### 13.10 Structured Deliverables and Evidence

Free-text descriptions remain useful for explaining implementation intent, but they are insufficient as the sole representation when Runtime must verify whether expected outputs have been produced.

The project should eventually distinguish:

- Human-readable description.
- Expected Artifact reference or identifier.
- Artifact type.
- Expected location or naming convention.
- Required evidence.
- Verification condition.

However, detailed Deliverable IDs and Evidence IDs should be introduced only after the shared Artifact and Evidence models are defined.

The project should avoid prematurely introducing separate identifiers that duplicate existing artifact identities.

### 13.11 Common Specifications Before Schema Finalization

The independent reviews support moving toward machine-readable canonical data and deterministic validation.

However, JSON Schema or equivalent formal schemas should not be finalized before shared definitions are sufficiently stable.

Recommended dependency order:

1. Define common ID and reference rules.
2. Define common vocabulary.
3. Define field types, requiredness, and relationship ownership.
4. Define Artifact and Evidence models.
5. Define canonical data structures.
6. Define Renderer and Validator contracts.
7. Create artifact-specific schemas and templates.

This sequence is intended to prevent individual templates from independently establishing incompatible conventions.

### 13.12 Lightweight Profiles and Practical Validation

A comprehensive template may impose unnecessary overhead on small Requests.

The project should investigate lightweight profiles that define which sections and rules apply to different planning scopes.

A profile must not silently weaken mandatory project-wide governance requirements.

The effectiveness of profiles should be evaluated through actual agent-generated proposals.

The project should observe:
- Empty or low-information sections.
- Repeated or contradictory information.
- Unresolved placeholders.
- Incorrect or missing references.
- Invalid status combinations.
- Excessive generation and review overhead.
- Human interventions required to correct the output.

Template quality should be evaluated using actual generated artifacts and observed failure patterns, not only by reviewing the template itself.

### 13.13 Review Disposition

The findings in this section are proposals for subsequent design work.

They do not:
- Approve PlanProposal v0.3.
- Authorize immediate JSON Schema implementation.
- Establish a canonical YAML or JSON format.
- Establish a universal ID or reference convention.
- Approve a new RPT entity.
- Change current approval or execution authority.

The next design phase should resolve shared data definitions and authoring/rendering boundaries before committing to a canonical schema.

---