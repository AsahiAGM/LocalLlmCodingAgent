# Plan Proposal

**Template Version:** 0.3

---

## 1. Proposal Identity

| Field | Value |
|---|---|
| Request ID | `[REQ-ID]` |
| Plan ID | `[PLAN-ID]` |
| Proposal Revision | `[Integer: 1, 2, 3, ...]` |
| Template Version | `0.3` |
| Prepared By | `[Role / Agent ID]` |
| Prepared Date | `[YYYY-MM-DD]` |
| Supersedes Proposal Revision | `[Integer / N/A]` |

### 1.1 Identity and Revision Rules

- `Request ID` identifies the originating Request.
- `Plan ID` identifies the official Plan associated with the Request.
- `Proposal Revision` identifies a specific revision of the Plan Proposal content.
- `Template Version` identifies the template structure. It must not be treated as a Proposal Revision.
- Proposal Revision numbering starts at `1` and increases by one for each subsequent revision.
- `Supersedes Proposal Revision` is `N/A` only for the initial revision. It is required for subsequent revisions.
- A Proposal Revision must not be modified after submission for review.
- Changes to submitted content require a new Proposal Revision.
- A new revision must preserve traceability to the preceding revision.
- Proposal Revision and official Plan Revision are distinct concepts. The relationship between an approved Proposal Revision and the corresponding official Plan revision is maintained by the applicable project records and Runtime.
- Approval of a Proposal Revision establishes the approved Plan baseline only through the applicable approval process.

### 1.2 Immutability Boundary

This template contains the Proposal Identity and Content Payload.

The following rules apply:

- Proposal Identity and Content Payload are immutable after submission.
- Any correction to submitted content requires a new Proposal Revision.
- Approval status, approval records, decisions, submission events, and revision history are not editable fields in this document.
- Such information is maintained as separate authoritative records or Runtime metadata.
- Human-readable approval and revision information may be displayed in a rendered view, but must not be written back into the submitted Proposal Revision.

The canonical content and its identity must be sufficient to identify the exact object to which an approval applies.

---

## 2. Source Request and Requirements

### 2.1 Original Request

| Field | Value |
|---|---|
| Source Request Reference | `[Request artifact reference]` |
| Source Request Revision | `[Revision / N/A]` |
| Original Request Text | `[Preserve the original user instruction without reinterpretation]` |

The original Request must be preserved as submitted.

Do not rewrite, summarize, or modify the original instruction to match the proposal author's interpretation.

If the original Request is available as a separate authoritative artifact, its reference must be provided. The text reproduced here must remain consistent with that source.

### 2.2 Request Interpretation

Describe the proposal author's understanding of the Request.

- **Interpretation:** `[Interpretation]`
- **Ambiguities:** `[Ambiguities or N/A with reason]`
- **Potential Misinterpretations:** `[Potential differences from the original intent or N/A with reason]`
- **Clarification Required:** `[Yes / No]`
- **Clarification Details:** `[Details, if applicable]`

This section records the proposal author's interpretation. It does not represent confirmation by the PM.

If clarification or confirmation is required, identify it in Section 12, Submission Notes.

The proposal author must not treat an unconfirmed interpretation as an authorized change to the original Request.

### 2.3 Requirements

Record each requirement as an independently identifiable item.

| Requirement ID | Requirement | Source Reference | Proposed Priority | Verification Target | Notes |
|---|---|---|---|---|---|
| REQ-01 | `[Requirement]` | `[Request section / reference]` | `[Proposed value]` | `[PAC-ID / N/A with reason]` | `[Notes]` |

Rules:

- Requirements describe obligations derived from the Request.
- Requirements must describe what must be satisfied, not prescribe an implementation unless the Request explicitly requires one.
- Each Requirement ID must be unique within the Plan.
- `Proposed Priority` is a recommendation by the proposal author, not a final priority decision.
- Each Requirement must be linked to at least one Plan Acceptance Criterion, or explicitly identified as not independently verifiable with a reason.
- Requirements must not be silently omitted when the proposal is revised.
- If a Requirement is materially changed, withdrawn, or superseded, its relationship to the previous revision must remain traceable.

Requirements are distinct from Plan Acceptance Criteria, Verification Activities, and Task Candidates.

### 2.4 Constraints

Record restrictions that limit the available solution space.

| Constraint ID | Constraint | Source | Impact | Notes |
|---|---|---|---|---|
| CON-01 | `[Constraint]` | `[Request / existing document / other source]` | `[Impact]` | `[Notes]` |

Constraints describe conditions that the proposed solution must respect.

Distinguish them from:

- Assumptions that have not been verified.
- External dependencies that must be available.
- Compatibility considerations arising from existing systems or interfaces.

### 2.5 Assumptions

Record assumptions that have not been verified as facts.

| Assumption ID | Assumption | Reason | Verification Needed | Impact if False |
|---|---|---|---|---|
| ASM-01 | `[Assumption]` | `[Reason]` | `[Yes / No / Conditional]` | `[Impact]` |

An assumption must not be presented as a confirmed fact.

If an assumption is later verified or disproved, the corresponding evidence and resulting changes must be recorded in the appropriate Proposal Revision or project record.

### 2.6 Evidence and Source References

Record factual claims that materially affect the proposal and their supporting evidence.

| Fact ID | Factual Statement | Evidence Reference | Verification Status |
|---|---|---|---|
| FACT-01 | `[Fact]` | `[Artifact ID / revision / path / commit / log / test result]` | `[Verified / Unverified]` |

Rules:

- Evidence references must identify the source sufficiently for another agent or Runtime tool to locate it.
- `Verified` requires at least one relevant Evidence Reference.
- An Evidence Reference does not automatically establish that the referenced evidence supports the factual statement. Its relevance must be evaluated.
- Unverified information must remain explicitly identified as unverified.
- Assumptions must not be converted into facts without supporting evidence.

---

## 3. Objectives and Scope

### 3.1 Objective

Describe the objective this Plan is intended to achieve.

The Objective is a concise statement of the intended result. It must not merely repeat the Request Interpretation.

### 3.2 Expected Outcome

Describe the expected state after successful completion of the Plan.

The Expected Outcome should be consistent with the original Request and its Requirements.

### 3.3 Proposed Scope

Describe the work proposed to achieve the Objective.

### 3.4 Proposed Exclusions

List work that the proposal author recommends excluding from this Plan.

| Exclusion ID | Proposed Exclusion | Reason | Related Requirement IDs | Notes |
|---|---|---|---|---|
| EXC-01 | `[Proposed exclusion]` | `[Reason]` | `[REQ-ID list / N/A]` | `[Notes]` |

Exclusions are proposals, not unilateral decisions by the proposal author.

The PM must evaluate whether each proposed exclusion is consistent with the original Request, its Requirements, and the applicable project rules.

Confirmation or rejection of an exclusion must be recorded in the applicable external review or decision record. It must not be written back into this submitted Proposal Revision.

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

The recommendation is advice from the proposal author.

The final selection remains subject to the applicable decision and approval authority.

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

### 5.5 Proposed Design Decisions and Rationale

Record important design decisions recommended by the proposal author.

| Decision Reference | Proposed Decision | Rationale | Alternatives Considered |
|---|---|---|---|
| `[Decision reference / N/A]` | `[Proposed decision]` | `[Reason]` | `[ALT-ID list / N/A]` |

This section records recommendations. It does not create an approved Decision Record.

A decision requiring separate authorization must be identified in Section 12, Submission Notes.

---

## 6. Task Candidates

Task Candidates describe proposed units of work that may become formal Tasks after Plan approval and the required Task formalization process.

A Task Candidate:

- Is a provisional planning element, not an independent RPT entity.
- Is not a formal Task.
- Does not have execution authority.
- Must not be treated as executable merely because the Proposal or Plan has been approved.

### 6.1 Task Candidate Overview

This section is a human-readable summary generated from the canonical Task Candidate detail records in Section 6.2.

It must not be maintained as an independent source of truth.

| Candidate ID | Title | Proposed Role | Proposed Priority | Related Requirements | Proposed Status |
|---|---|---|---|---|---|
| TC-01 | `[Title]` | `[Role]` | `[Proposed value]` | `[REQ-ID list]` | `Proposed` |

### 6.2 Task Candidate Details

For each Task Candidate, provide the following information.

#### TC-01 — [Candidate Title]

| Field | Value |
|---|---|
| Candidate ID | `TC-01` |
| Title | `[Title]` |
| Proposed Status | `[Proposed / Withdrawn / Superseded]` |
| Supersedes Candidate ID | `[TC-ID / N/A]` |
| Objective | `[Objective]` |
| Proposed Role | `[Role]` |
| Proposed Priority | `[Proposed value]` |
| Related Requirements | `[REQ-ID list]` |
| Proposed Acceptance Conditions | `[Conditions]` |
| Internal Dependencies | `[TC-ID list / N/A]` |
| External Dependencies | `[DEP-ID list / N/A]` |
| Proposed Verification | `[VER-ID list]` |
| Affected Components | `[CMP-ID list / N/A]` |
| Proposed Escalation Conditions | `[Conditions requiring return to PM or another authorized decision-maker]` |
| Proposed Stop Conditions | `[Conditions requiring execution to stop]` |
| Failure Handling Recommendation | `[Recommended response]` |

**Description**

`[Describe the work and its boundaries.]`

**Expected Deliverables**

`[List expected outputs and relevant artifact types. Identify known artifact references or target locations where applicable.]`

**Implementation Notes**

`[Relevant technical details.]`

Rules:

- Each Candidate ID must be unique within the Plan.
- Candidate IDs identify logical Task Candidates.
- `Proposed Status` describes the state of the candidate within this Proposal Revision. It is not a Runtime execution status.
- `Supersedes Candidate ID` identifies a previous candidate when the current candidate replaces it.
- A candidate with status `Withdrawn` or `Superseded` must remain traceable and must not be silently deleted.
- Proposed Escalation Conditions and Proposed Stop Conditions are recommendations. They must not weaken or replace mandatory project-wide escalation, safety, authorization, or stop rules.
- The applicable project rules take precedence over any conflicting candidate-level recommendation.
- A formal Task must preserve its source Plan ID, Proposal Revision, and Candidate ID.

### 6.3 Task Decomposition Rationale

Explain why the work has been divided into the proposed Task Candidates.

Address:

- Whether each candidate has a sufficiently independent objective.
- Whether dependencies require sequential execution.
- Whether any candidates could be combined without weakening traceability or verification.
- Whether any candidate is too broad or too narrow.
- Whether the decomposition preserves coverage of all Requirements.
- Whether the proposed decomposition supports independent verification where appropriate.

### 6.4 Candidate Identity and Revision Rules

- Candidate IDs identify logical Task Candidates within the Plan.
- A Candidate ID should be preserved across Proposal Revisions when the candidate continues to represent substantially the same unit of work.
- A new Candidate ID must be created if the meaning or responsibility boundary changes substantially.
- When a new Candidate ID replaces an existing candidate, record the previous Candidate ID in `Supersedes Candidate ID`.
- Withdrawn and superseded candidates must remain traceable.
- Candidate IDs must not be reassigned to unrelated work.
- A formal Task created from a candidate must record:
  - Source Request ID.
  - Source Plan ID.
  - Source Proposal Revision.
  - Source Candidate ID.
- The mapping between Candidate IDs and formal Task IDs must be recorded in the authoritative Task formalization or registration records.
- Candidate IDs do not become formal Task IDs.
- Approval of a Plan Proposal does not itself authorize Task execution.

### 6.5 Task Candidate Dependencies

Internal dependencies must reference Candidate IDs.

External dependencies must reference Dependency IDs.

Do not mix internal and external dependencies in a single unstructured field.

The dependency relationships must be checked for:

- Missing references.
- References to withdrawn or superseded candidates.
- Circular dependencies.
- Dependencies that conflict with the proposed execution sequence.

The dependency relationships must be validated before Task formalization.

---

## 7. Plan-Level Acceptance Criteria

Plan Acceptance Criteria define the conditions for determining whether the Plan as a whole has achieved its intended outcome.

They are distinct from:

- Requirements, which describe obligations derived from the Request.
- Task Candidate acceptance conditions, which describe proposed conditions for individual work units.
- Verification Activities, which describe how criteria are evaluated.

| PAC ID | Acceptance Criterion | Related Requirements | Verification Method | Required Evidence | Proposed Result |
|---|---|---|---|---|---|
| PAC-01 | `[Verifiable criterion]` | `[REQ-ID list]` | `[VER-ID list]` | `[Evidence description]` | `[Expected result]` |

Rules:

- Each PAC must be objectively verifiable.
- Each Requirement must map to one or more PACs, unless an explicit rationale explains why it is not independently represented.
- PACs must collectively cover the Plan's required outcomes.
- PACs must not contradict the original Request or its Requirements.
- A Task Candidate's acceptance conditions do not replace Plan-level acceptance criteria.
- `Proposed Result` describes the expected result and must not be treated as evidence that the criterion has been satisfied.
- The PM must review the adequacy, completeness, and verifiability of the PACs themselves, not merely whether the proposed implementation is expected to satisfy them.
- Plan completion requires evaluation of all applicable PACs by the authorized decision-maker.

---

## 8. Verification Strategy

### 8.1 Verification Overview

Describe how the Plan's outcomes will be verified.

### 8.2 Verification Activities

| VER ID | Verification Activity | Related PAC IDs | Related Candidate IDs | Proposed Responsible Role |
|---|---|---|---|---|
| VER-01 | `[Activity]` | `[PAC-ID list]` | `[TC-ID list / N/A]` | `[Proposed role]` |

Verification Activities define how acceptance criteria are evaluated. They must not be confused with the criteria themselves.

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

Describe the evidence needed to establish that each verification activity was performed and what result it produced.

Evidence should be traceable to its source, such as:

- Test reports.
- Build logs.
- Command output.
- Review reports.
- File or artifact references.
- Commit references.
- Screenshots, where appropriate.

Section 7 identifies evidence expected for each PAC.

This section defines common evidence collection and quality requirements. Do not duplicate the Required Evidence field in Section 7.

### 8.5 Re-verification Conditions

Describe conditions that require verification to be repeated, such as changes to:

- Affected components.
- External dependencies.
- Acceptance criteria.
- Relevant interfaces or data formats.
- Verification environments or assumptions.

Where possible, identify the affected PAC IDs and VER IDs.

---

## 9. Risks and Open Items

### 9.1 Risks

| Risk ID | Risk | Likelihood | Impact | Affected Candidates | Proposed Mitigation |
|---|---|---|---|---|---|
| RSK-01 | `[Risk]` | `[Proposed level]` | `[Proposed level]` | `[TC-ID list / Plan-wide]` | `[Mitigation]` |

Likelihood and Impact values are recommendations by the proposal author.

They must use the applicable common vocabulary when defined.

### 9.2 Open Items

Record unresolved issues and questions in one place.

| Open Item ID | Description | Type | Blocking Scope | Related IDs | Proposed Resolution | Proposed Responsible Role |
|---|---|---|---|---|---|---|
| OPN-01 | `[Description]` | `[Issue / Question]` | `[Plan Approval / Specific TC-ID / None]` | `[Related IDs]` | `[Proposed resolution]` | `[Proposed role]` |

Use `Blocking Scope` to indicate whether the item blocks:

- Approval of the entire Plan.
- Formalization or execution of a specific Task Candidate.
- Neither; the item can remain open.

Rules:

- Issues and questions must be recorded in this section rather than in separate Open Issues and Unresolved Questions lists.
- The proposal author may recommend a resolution and responsible role but must not present these recommendations as authorized decisions.
- Blocking Scope is a proposal and must be reviewed by the PM.
- An item that blocks Plan approval must not be concealed as a non-blocking item.
- Open Items must remain traceable across Proposal Revisions until resolved or formally withdrawn.

### 9.3 Failure, Rollback, and Recovery Strategy

Describe the recommended response if implementation or verification fails.

Include, where applicable:

- Conditions requiring execution to stop.
- Whether partial changes may remain.
- Whether rollback is technically possible.
- Data or state that must be preserved.
- Recovery or retry recommendations.
- Conditions requiring PM or user intervention.
- Potential impact on other Tasks or components.

These are proposed strategies.

Actual execution must follow the applicable authorization, permission, and recovery rules.

---

## 10. Automation Readiness

### 10.1 Activity Handling

| Activity ID | Activity | Proposed Handling | Required Capability | Notes |
|---|---|---|---|---|
| ACT-01 | `[Activity]` | `[Runtime / LLM / Human / Mixed]` | `[Capability]` | `[Notes]` |

`Proposed Handling` describes the proposal author's recommendation.

It does not grant permissions, establish execution authority, or determine final responsibility.

### 10.2 Required Tools

| Tool ID | Tool or Capability | Purpose | Inputs | Expected Outputs |
|---|---|---|---|---|
| TOOL-01 | `[Tool / capability]` | `[Purpose]` | `[Inputs]` | `[Outputs]` |

Identify tools that may be needed for:

- Repository inspection.
- File reading and writing.
- Command execution.
- Testing and verification.
- Artifact generation.
- Validation.
- Rendering.
- Artifact registration and handoff.

Tool availability does not imply authorization to perform every operation supported by that tool.

### 10.3 Validation Requirements

Identify information and relationships that should be checked mechanically.

Examples:

- Required fields are present.
- IDs are unique within their defined scope.
- References resolve to existing artifacts.
- Requirement-to-PAC coverage is complete.
- PAC-to-VER references are valid.
- Verified facts have relevant Evidence References.
- Candidate-to-Requirement references are valid.
- Candidate dependencies are valid and acyclic.
- No unresolved blocking items remain at the relevant approval or execution gate.
- No unapproved Task Candidate is treated as an executable Task.
- No unresolved template placeholders remain in a submitted Proposal.
- Superseded and withdrawn candidates are not treated as active candidates.
- Approval references, revision identity, and content digest are consistent in the Runtime records.

The Validator should distinguish errors that prevent progression from warnings that require attention but do not necessarily block progression.

### 10.4 Rendering Requirements

Identify structured information that should be rendered into human-readable documents or views.

Examples:

- Task Candidate overview generated from Task Candidate detail records.
- Reference lists generated from canonical IDs.
- Approval information displayed from authoritative approval records.
- Proposal status displayed from Runtime metadata.
- Revision history generated from revision records.
- Cross-artifact references rendered as links or readable identifiers.

Rendered views must not become independent sources of truth.

A rendered document must preserve traceability to the canonical content and its revision.

### 10.5 Recommended Approval and Escalation Points

| Point ID | Situation | Proposal Author's Recommendation | Reason |
|---|---|---|---|
| APR-01 | `[Situation]` | `[Recommend approval / escalation / automatic handling within existing authorization]` | `[Reason]` |

The proposal author may recommend approval points but must not determine or weaken mandatory approval requirements.

Final approval and permission requirements are governed by the applicable project rules and authorized decision-makers.

### 10.6 Automation Limitations

Describe activities that cannot currently be automated safely or reliably and explain why.

Distinguish:

- Limitations of available tools.
- Limitations of the Runtime.
- Tasks requiring LLM judgment.
- Tasks requiring human judgment or authorization.
- Operations that are currently manual but may be automated later.

The current use of a human as a manual intermediary does not by itself establish that the activity must remain a permanent human responsibility.

Any future automation must preserve the applicable authorization, validation, traceability, and approval requirements.

---

## 11. References

| Reference ID | Artifact / Source | Revision or Version | Location | Purpose |
|---|---|---|---|---|
| REF-01 | `[Artifact name]` | `[Revision / version]` | `[Path / URI]` | `[Purpose]` |

References must be sufficiently specific to allow another agent or Runtime tool to locate the referenced source.

### 11.1 Reference Rules

- Prefer references to authoritative artifacts over copying their contents.
- Identify the artifact revision or version where applicable.
- Use a qualified reference when referring to an ID outside the current Plan Proposal.
- A reference must identify the source sufficiently to distinguish it from similarly named artifacts.
- Do not treat a display label or filename alone as proof of artifact identity.

For an ID local to another Plan Proposal, use the following logical reference form:

`[Plan ID]@[Proposal Revision]#[Local ID]`

Example:

`PLAN-001@1#TC-01`

For a reference to an artifact whose identity or revision is managed by another specification, follow that artifact type's authoritative reference rules.

### 11.2 ID Scope and Stability

Unless an applicable project-wide ID specification defines otherwise:

- Local IDs such as `REQ`, `CON`, `ASM`, `FACT`, `EXC`, `ALT`, `CMP`, `DEP`, `TC`, `PAC`, `VER`, `ENV`, `RSK`, `OPN`, `ACT`, `TOOL`, `APR`, `DRQ`, and `REF` must be unique within the relevant Plan Proposal identity and revision.
- A local ID must not be reused for a different logical item within the same Plan.
- IDs representing continuing logical entities, especially Requirement IDs, Candidate IDs, and PAC IDs, should be preserved across Proposal Revisions when their logical identity remains substantially unchanged.
- When a logical entity is materially changed, withdrawn, or replaced, its relationship to the preceding entity must remain traceable.
- Other local IDs may be retained or replaced according to whether the referenced logical item remains the same.
- References outside the current Plan must use a qualified reference that identifies the owning Plan and Proposal Revision.
- Global uniqueness and cross-artifact reference resolution are responsibilities of the applicable ID specification and Runtime.

---

## 12. Submission Notes

Use this section only for submission information that cannot be represented by the fields above.

Do not use this section to introduce new Requirements, design decisions, risks, dependencies, approval conditions, or unresolved issues that belong in another section.

### 12.1 Decisions and Confirmations Requested

Identify matters requiring review or decision by the PM or another authorized decision-maker.

| Decision Request ID | Question / Confirmation Required | Related IDs | Required Decision Authority |
|---|---|---|---|
| DRQ-01 | `[Decision or confirmation required]` | `[Related IDs]` | `[Role / authority]` |

Examples include:

- Confirmation of the Request Interpretation.
- Confirmation of proposed exclusions.
- Resolution of conflicting Requirements.
- Review of PAC adequacy and verifiability.
- Selection between proposed alternatives.
- Resolution of blocking Open Items.
- Confirmation of proposed Task decomposition where required.

These entries are requests for decisions, not decisions themselves.

The resulting review or decision must be recorded in the applicable external record.

### 12.2 Additional Notes

`[Additional submission information that does not belong in another section, or N/A with reason]`

This section must not be used as an alternative location for Requirements, decisions, risks, or Open Items.

---

## Usage Rules

1. This document is a Plan Proposal. It is not an execution authorization.
2. The Request's original text must remain distinguishable from the proposal author's interpretation.
3. Requirements, constraints, assumptions, facts, and recommendations must not be conflated.
4. Facts must include relevant Evidence References where applicable. Unverified information must be identified explicitly.
5. `Verified` must not be used without an Evidence Reference that supports the factual statement.
6. Task Candidates are provisional planning elements. They do not become formal Tasks merely because they appear in an approved Proposal.
7. Formal Task creation must preserve the source Request ID, Plan ID, Proposal Revision, and Candidate ID.
8. The Candidate-to-Task mapping must be maintained in the authoritative Task formalization or registration records.
9. Approval of a Plan Proposal applies to the exact Proposal Identity and Content Payload identified by the authoritative approval record.
10. Proposal Status, Approval Records, Decision Records, and Revision History are external Runtime-managed information. They must not be edited into a submitted Proposal Revision.
11. A submitted Proposal Revision must remain immutable. Content changes require a new Proposal Revision.
12. Approval of the Plan and completion approval of the Plan are separate decisions.
13. Plan-level acceptance criteria must not be replaced by individual Task completion conditions.
14. The PM must review the adequacy and verifiability of the PACs themselves.
15. The proposal author may recommend priorities, exclusions, handling methods, stop conditions, escalation conditions, and approval points, but must not present these recommendations as authorized decisions.
16. Proposed stop and escalation conditions must not weaken mandatory project-wide rules.
17. Required, Conditional, and Optional fields must be handled according to the applicable field definition and template governance rules.
18. If a field is not applicable, record an explicit not-applicable value and reason where required. Do not use an empty value to conceal missing information.
19. Unknown and unverified information must be identified explicitly.
20. Do not leave unresolved template placeholders in a Proposal submitted for review.
21. Local IDs must follow the applicable ID scope and stability rules. Cross-Plan references must identify their owning Plan and Proposal Revision.
22. Rendered summaries and views must be generated from canonical content and must not become independent sources of truth.
23. This template defines a logical document structure. ID allocation, revision enforcement, digest generation, approval integrity, reference validation, rendering, artifact registration, and workflow transitions are responsibilities of the applicable Runtime and project rules.
24. Runtime must enforce existing authority and approval rules. The existence of a field, tool, or automation recommendation does not grant additional authority to an agent.
25. The template must support both manual artifact handoff and future Runtime-driven ToolCalling without changing the underlying approval and authorization requirements.