# Plan Proposal

**Template Version:** 0.2

---

## 1. Proposal Information

| Field | Value |
|---|---|
| Request ID | `[REQ-ID]` |
| Plan ID | `[PLAN-ID]` |
| Proposal Revision | `[Revision]` |
| Template Version | `0.2` |
| Proposal Status | `Draft` |
| Prepared By | `[Role / Agent ID]` |
| Prepared Date | `[YYYY-MM-DD] |
| Last Updated | `[YYYY-MM-DD] |
| Supersedes Revision | `[Revision / N/A]` |

### 1.1 Revision Rules

- `Proposal Revision` identifies the content revision of this proposal.
- `Template Version` identifies the template structure used to create it. These values must not be treated as interchangeable.
- A new Proposal Revision must be created when a submitted proposal requires content changes.
- A revision must not be modified after it has been submitted for approval. Changes require a new revision.
- `Supersedes Revision` is `N/A` only for the initial revision. It is required for subsequent revisions.
- Revision numbering and status transitions must follow the project-wide rules. This template does not independently define or enforce those rules.

### 1.2 Proposal Status

The Proposal Status is the single authoritative status field in this document.

Permitted status values:

- `Draft`
- `SubmittedForReview`
- `ChangesRequested`
- `Approved`
- `Rejected`
- `Withdrawn`

Approval decisions and approval authority must not be established merely by changing this field. The authoritative approval decision is maintained in a separate Approval Record or Decision Record.

---

## 2. Source Request and Requirements

### 2.1 Original Request

| Field | Value |
|---|---|
| Source Request Reference | `[Request artifact reference]` |
| Source Request Revision | `[Revision / N/A]` |
| Original Request Text | `[Preserve the original user instruction without reinterpretation]` |

The original Request must be preserved as submitted. Do not rewrite it to match the proposal author's interpretation.

### 2.2 Request Interpretation

Describe the proposal author's understanding of the Request.

- **Interpretation:** `[Interpretation]`
- **Ambiguities:** `[Ambiguities or N/A with reason]`
- **Potential Misinterpretations:** `[Potential differences from the original intent or N/A with reason]`
- **Clarification Required:** `[Yes / No]`
- **Clarification Details:** `[Details, if applicable]`

This section records the proposal author's interpretation. It does not replace PM review or approval of that interpretation.

### 2.3 Requirements

Record each requirement as an independently identifiable item.

| Requirement ID | Requirement | Source Reference | Proposed Priority | Verification Target | Notes |
|---|---|---|---|---|---|
| REQ-01 | `[Requirement]` | `[Request section / reference]` | `[Proposed value]` | `[PAC-ID / VER-ID]` | `[Notes]` |

Rules:

- Each requirement must have a unique ID within the Plan.
- Requirements must describe what must be satisfied, not prescribe an implementation unless the Request explicitly requires one.
- `Proposed Priority` is a recommendation by the proposal author. It is not a final priority decision.
- Every requirement must be linked to at least one Plan Acceptance Criterion, or explicitly identified as not independently verifiable with a reason.
- Requirements must not be silently omitted when the proposal is revised.

### 2.4 Constraints

Record restrictions that limit the available solution space.

| Constraint ID | Constraint | Source | Impact | Notes |
|---|---|---|---|---|
| CON-01 | `[Constraint]` | `[Request / existing document / other source]` | `[Impact]` | `[Notes]` |

Constraints describe conditions that the proposed solution must respect. Distinguish them from external dependencies and compatibility considerations.

### 2.5 Assumptions

Record assumptions that have not been verified as facts.

| Assumption ID | Assumption | Reason | Verification Needed | Impact if False |
|---|---|---|---|---|
| ASM-01 | `[Assumption]` | `[Reason]` | `[Yes / No / Conditional]` | `[Impact]` |

An assumption must not be presented as a confirmed fact.

### 2.6 Evidence and Source References

Record evidence supporting factual claims used in this proposal.

| Fact ID | Factual Statement | Evidence Reference | Verification Status |
|---|---|---|---|
| FACT-01 | `[Fact]` | `[File / commit / log / test result / other reference]` | `[Verified / Unverified]` |

Evidence references should identify the source sufficiently for another agent or Runtime tool to locate and inspect it.

---

## 3. Objectives and Scope

### 3.1 Objective

Describe the objective this Plan is intended to achieve.

The Objective is a concise statement of the intended result. It must not merely repeat the Request Interpretation.

### 3.2 Expected Outcome

Describe the expected state after successful completion of the Plan.

### 3.3 Proposed Scope

Describe the work proposed to achieve the Objective.

### 3.4 Proposed Exclusions

List work that the proposal author recommends excluding from this Plan.

| Exclusion ID | Proposed Exclusion | Reason | Related Requirement IDs | PM Confirmation |
|---|---|---|---|---|
| EXC-01 | `[Proposed exclusion]` | `[Reason]` | `[REQ-ID list / N/A]` | `Pending` |

Exclusions are proposals, not unilateral decisions by the proposal author. The PM must evaluate whether they are consistent with the original Request and its requirements.

---

## 4. Proposed Approach

### 4.1 Overview

Describe the proposed solution at a high level.

### 4.2 Implementation Strategy

Describe the proposed sequence and general method of implementation.

### 4.3 Technical Approach

Describe relevant technologies, components, interfaces, data structures, and implementation considerations.

### 4.4 Alternatives Considered

| Alternative ID | Alternative | Advantages | Disadvantages | Proposal Author's Recommendation |
|---|---|---|---|---|
| ALT-01 | `[Alternative]` | `[Advantages]` | `[Disadvantages]` | `[Recommend / Do Not Recommend / Further Investigation]` |

The recommendation is advice from the proposal author. The final selection remains subject to the applicable decision and approval authority.

---

## 5. Architecture and Design

### 5.1 Affected Components

| Component ID | Component | Current State | Proposed Change |
|---|---|---|---|
| CMP-01 | `[Component]` | `[Current state]` | `[Proposed change]` |

### 5.2 Design Description

Describe the proposed design and relevant interactions between components.

### 5.3 External Dependencies

Record dependencies on external services, modules, tools, libraries, infrastructure, or other systems.

| Dependency ID | Dependency | Type | Required Condition | Failure Impact |
|---|---|---|---|---|
| DEP-01 | `[Dependency]` | `[External service / library / infrastructure / other]` | `[Condition]` | `[Impact]` |

Internal dependencies between Task Candidates must be recorded separately in Section 6.

### 5.4 Compatibility Considerations

Describe compatibility with existing interfaces, APIs, data formats, stored data, and documented behavior.

Identify potential breaking changes explicitly.

### 5.5 Design Decisions and Rationale

Record important design decisions and why the proposal recommends them.

| Decision Reference | Proposed Decision | Rationale | Alternatives Considered |
|---|---|---|---|
| `[Decision reference / N/A]` | `[Decision]` | `[Reason]` | `[ALT-ID list / N/A]` |

This section records recommendations. It does not create an approved Decision Record.

---

## 6. Task Candidates

Task Candidates describe proposed units of work that may become formal Tasks after Plan approval and the required Task formalization process.

A Task Candidate does not have execution authority and is not a formal Task.

### 6.1 Task Candidate Overview

| Candidate ID | Title | Proposed Role | Proposed Priority | Related Requirements | Proposed Status |
|---|---|---|---|---|---|
| TC-01 | `[Title]` | `[Role]` | `[Proposed value]` | `[REQ-ID list]` | `Proposed` |

### 6.2 Task Candidate Details

For each Task Candidate, provide the following information.

#### TC-01 — [Candidate Title]

| Field | Value |
|---|---|
| Candidate ID | `TC-01` |
| Objective | `[Objective]` |
| Proposed Role | `[Role]` |
| Proposed Priority | `[Proposed value]` |
| Related Requirements | `[REQ-ID list]` |
| Proposed Acceptance Conditions | `[Conditions]` |
| Internal Dependencies | `[TC-ID list / N/A]` |
| External Dependencies | `[DEP-ID list / N/A]` |
| Proposed Verification | `[VER-ID list]` |
| Affected Components | `[CMP-ID list / N/A]` |
| Escalation Conditions | `[Conditions requiring return to PM or another authorized decision-maker]` |
| Stop Conditions | `[Conditions requiring execution to stop]` |
| Failure Handling Recommendation | `[Recommended response]` |

**Description**

`[Describe the work and its boundaries.]`

**Expected Deliverables**

`[List expected outputs and relevant artifact types.]`

**Implementation Notes**

`[Relevant technical details.]`

### 6.3 Task Decomposition Rationale

Explain why the work has been divided into the proposed Task Candidates.

Address:

- Whether each candidate has a sufficiently independent objective.
- Whether dependencies require sequential execution.
- Whether any candidates could be combined without weakening traceability or verification.
- Whether any candidate is too broad or too narrow.
- Whether the decomposition preserves coverage of all Requirements.

### 6.4 Candidate Identity and Revision Rules

- Candidate IDs identify logical Task Candidates within the Plan.
- A Candidate ID should be preserved across Proposal Revisions when the candidate continues to represent substantially the same unit of work.
- If the meaning or responsibility boundary changes substantially, create a new Candidate ID and record the relationship to the superseded candidate.
- A withdrawn candidate must remain traceable; do not silently delete it.
- A formal Task created from a candidate must record its source Plan ID, Proposal Revision, and Candidate ID.
- The mapping between Candidate IDs and formal Task IDs must be recorded during Task formalization.
- Candidate IDs do not become formal Task IDs.

### 6.5 Task Candidate Dependencies

Internal dependencies must reference Candidate IDs. External dependencies must reference Dependency IDs.

Do not mix internal and external dependencies in a single unstructured field.

The dependency relationships must be checked for missing references and cycles before Task formalization.

---

## 7. Plan-Level Acceptance Criteria

Plan Acceptance Criteria define the conditions for determining whether the Plan as a whole has achieved its intended outcome.

They are distinct from individual Task completion conditions.

| PAC ID | Acceptance Criterion | Related Requirements | Verification Method | Required Evidence | Proposed Result |
|---|---|---|---|---|---|
| PAC-01 | `[Verifiable criterion]` | `[REQ-ID list]` | `[VER-ID list]` | `[Evidence description]` | `[Expected result]` |

Rules:

- Each PAC must be objectively verifiable.
- Each Requirement must map to one or more PACs, unless an explicit rationale explains why it is not independently represented.
- PACs must collectively cover the Plan's required outcomes.
- A Task Candidate's acceptance conditions do not replace Plan-level acceptance criteria.
- Plan completion requires evaluation of all applicable PACs by the authorized decision-maker.

---

## 8. Verification Strategy

### 8.1 Verification Overview

Describe how the Plan's outcomes will be verified.

### 8.2 Verification Activities

| VER ID | Verification Activity | Related PAC IDs | Related Candidate IDs | Proposed Responsible Role |
|---|---|---|---|---|
| VER-01 | `[Activity]` | `[PAC-ID list]` | `[TC-ID list / N/A]` | `[Proposed role]` |

### 8.3 Verification Environment

| Environment ID | Environment | Purpose | Mock / Stub Usage | External Access | Restrictions |
|---|---|---|---|---|---|
| ENV-01 | `[Environment]` | `[Purpose]` | `[Description]` | `[Required / Not Required / Conditional]` | `[Restrictions]` |

Identify whether verification requires:

- A local or isolated environment.
- Mocks, stubs, or test doubles.
- External services.
- Real production or user data.
- Operations that modify external or persistent state.

Any operation with external impact must remain subject to the applicable permission and approval rules.

### 8.4 Evidence Requirements

Describe what evidence is needed to establish that each verification activity was performed and what result it produced.

Evidence should be traceable to its source, such as:

- Test reports.
- Build logs.
- Command output.
- Review reports.
- File or artifact references.
- Commit references.
- Screenshots, where appropriate.

Do not duplicate the Required Evidence field in Section 7. Section 7 identifies evidence expected for each PAC; this section defines common evidence collection and quality requirements.

### 8.5 Re-verification Conditions

Describe conditions that require verification to be repeated, such as changes to affected components, dependencies, or acceptance criteria.

---

## 9. Risks and Open Items

### 9.1 Risks

| Risk ID | Risk | Likelihood | Impact | Affected Candidates | Proposed Mitigation |
|---|---|---|---|---|---|
| RSK-01 | `[Risk]` | `[Proposed level]` | `[Proposed level]` | `[TC-ID list / Plan-wide]` | `[Mitigation]` |

Likelihood and Impact values are proposals and must use the project's common vocabulary when defined.

### 9.2 Open Items

Record unresolved issues and questions in one place.

| Item ID | Description | Type | Blocking Scope | Related IDs | Proposed Resolution | Responsible Role |
|---|---|---|---|---|---|---|
| ISS-01 | `[Description]` | `[Issue / Question]` | `[Plan Approval / Specific TC-ID / None]` | `[Related IDs]` | `[Proposed resolution]` | `[Proposed role]` |

Use `Blocking Scope` to indicate whether the item blocks:

- Approval of the entire Plan.
- Formalization or execution of a specific Task Candidate.
- Neither; the item can remain open.

Do not create separate lists of Open Issues and Unresolved Questions.

### 9.3 Failure, Rollback, and Recovery Strategy

Describe the recommended response if implementation or verification fails.

Include, where applicable:

- Conditions requiring execution to stop.
- Whether partial changes may remain.
- Whether rollback is technically possible.
- Data or state that must be preserved.
- Recovery or retry recommendations.
- Conditions requiring PM or user intervention.

These are proposed strategies. Actual execution must follow the applicable authorization and recovery rules.

---

## 10. Automation Readiness

### 10.1 Activity Handling

| Activity ID | Activity | Proposed Handling | Required Capability | Notes |
|---|---|---|---|---|
| ACT-01 | `[Activity]` | `[Runtime / LLM / Human / Mixed]` | `[Capability]` | `[Notes]` |

`Proposed Handling` describes the proposal author's recommendation. It does not grant permissions or determine final responsibility.

### 10.2 Required Tools

| Tool ID | Tool or Capability | Purpose | Inputs | Expected Outputs |
|---|---|---|---|---|
| TOOL-01 | `[Tool / capability]` | `[Purpose]` | `[Inputs]` | `[Outputs]` |

### 10.3 Validation Requirements

Identify information and relationships that should be checked mechanically.

Examples:

- Required fields are present.
- IDs are unique.
- References resolve to existing artifacts.
- Requirement-to-PAC coverage is complete.
- PAC-to-VER references are valid.
- Candidate dependencies are valid and acyclic.
- No unresolved blocking items remain at the relevant approval or execution gate.
- No unapproved Task Candidate is treated as an executable Task.
- No unresolved template placeholders remain in a submitted proposal.

### 10.4 Rendering Requirements

Identify any structured information that should be rendered into human-readable documents or views.

Examples:

- Task Candidate overview generated from Task Candidate detail records.
- Reference lists generated from canonical IDs.
- Revision history generated from revision records.
- Approval status displayed from the authoritative Approval Record.

Duplicated views must not become independent sources of truth.

### 10.5 Recommended Approval and Escalation Points

| Point ID | Situation | Proposal Author's Recommendation | Reason |
|---|---|---|---|
| APR-01 | `[Situation]` | `[Recommend approval / escalation / automatic handling within existing authorization]` | `[Reason]` |

The proposal author may recommend approval points but must not determine or weaken mandatory approval requirements.

Final approval and permission requirements are governed by the applicable project rules and authorized decision-makers.

### 10.6 Automation Limitations

Describe activities that cannot currently be automated safely or reliably and explain why.

---

## 11. Approval Reference

Approval decisions are maintained outside this proposal in the applicable Approval Record or Decision Record.

### 11.1 Approval Reference

| Field | Value |
|---|---|
| Approval Record Reference | `[Record ID / N/A while pending]` |
| Decision ID | `[Decision ID / N/A while pending]` |
| Approved Proposal Revision | `[Revision / N/A]` |
| Approved Content Digest | `[Runtime-generated digest / N/A]` |
| Approval Scope | `Entire Plan Proposal` |
| Approval Conditions Reference | `[Reference / N/A]` |

### 11.2 Approval Integrity

- Approval applies to the exact Proposal Revision and content digest recorded in the authoritative Approval Record.
- A change to submitted content requires a new Proposal Revision and a new review.
- The proposal author must not create, modify, or claim an approval decision.
- Approval of a Plan Proposal does not by itself authorize execution of Task Candidates.
- Task formalization, registration, and assignment must follow the applicable Workflow and authorization rules.
- This template does not define the Approval Record format or the technical digest-generation procedure.

---

## 12. Revision History

| Revision | Date | Prepared By | Summary of Changes | Supersedes Revision | Approval Record Reference |
|---|---|---|---|---|---|
| 0.1 | `[YYYY-MM-DD]` | `[Role]` | Initial draft | `N/A` | `N/A` |

Revision history records proposal content changes. Approval decisions must be referenced from the authoritative Approval Record and must not be independently duplicated here.

---

## 13. References

| Reference ID | Artifact / Source | Revision or Version | Location | Purpose |
|---|---|---|---|---|
| REF-01 | `[Artifact name]` | `[Revision / version]` | `[Path / URI]` | `[Purpose]` |

References must be sufficiently specific to allow another agent or Runtime tool to locate the referenced source.

---

## 14. Submission Notes

Use this section only for submission information that cannot be represented by the fields above.

Do not use this section to introduce new requirements, decisions, risks, dependencies, approval conditions, or unresolved issues that belong in another section.

### 14.1 Decisions Requested

| Decision Item | Question | Related IDs | Required Decision Authority |
|---|---|---|---|
| DEC-REQ-01 | `[Decision required]` | `[Related IDs]` | `[Role / authority]` |

### 14.2 Additional Notes

`[Additional submission information, or N/A with reason]`

---

## Usage Rules

1. This document is a Plan Proposal. It is not an execution authorization.
2. The Request's original text must remain distinguishable from the proposal author's interpretation.
3. Requirements, constraints, assumptions, facts, and recommendations must not be conflated.
4. Facts must include evidence references where applicable. Unverified information must be identified as unverified.
5. Task Candidates are provisional. They do not become formal Tasks merely because they appear in an approved proposal.
6. Formal Task creation must preserve the source Plan ID, Proposal Revision, and Candidate ID.
7. Proposal approval applies to the exact revision and content digest recorded in the authoritative Approval Record.
8. Approval of the Plan and completion approval of the Plan are separate decisions.
9. Plan-level acceptance criteria must not be replaced by individual Task completion conditions.
10. The proposal author may recommend priorities, exclusions, handling methods, and approval points, but must not present these recommendations as authorized decisions.
11. Required, Conditional, and Optional fields must be handled according to the field requirements defined by the applicable template or common vocabulary specification.
12. If a field is not applicable, record an explicit not-applicable status and reason where required. Do not use an empty value to conceal missing information.
13. Unknown and unverified information must be identified explicitly.
14. Do not leave template placeholders in a proposal submitted for review.
15. This template defines a logical document structure. ID allocation, revision enforcement, digest generation, approval integrity, validation, rendering, and workflow transitions are responsibilities of the applicable Runtime and project rules.