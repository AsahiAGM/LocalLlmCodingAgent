# Plan Proposal

**Template Version:** 0.4

---

## 1. Proposal Identity

| Field | Value |
|---|---|
| Request ID | `{{REQUEST_ID}}` |
| Plan ID | `{{PLAN_ID}}` |
| Proposal Revision | `{{PROPOSAL_REVISION}}` |
| Template Version | `0.4` |
| Prepared By | `{{PREPARED_BY}}` |
| Prepared Date | `{{PREPARED_DATE}}` |
| Supersedes Proposal Revision | `{{SUPERSEDES_REVISION}}` |

### 1.1 Identity and Revision Rules

- `Request ID` identifies the originating Request.
- `Plan ID` identifies the Plan associated with the Request. The PM assigns it before the initial Proposal is submitted. Its assignment does not mean that the Plan is approved.
- One Request may have only one official Plan.
- `Proposal Revision` starts at `1` and increases by one for every subsequent revision.
- `Template Version` identifies the template structure and is independent of Proposal Revision.
- `Supersedes Proposal Revision` is `N/A` for the initial revision. Subsequent revisions must identify the preceding revision.
- `Prepared Date` is the date on which this Proposal Revision was created. It is not the submission date or approval date.
- A submitted Proposal Revision must not be modified. Corrections require a new revision.

The relationship between Proposal Revision and official Plan Revision is recorded by the applicable approval and Plan records.

### 1.2 Immutable Content Boundary

This document contains:

1. Proposal Identity.
2. Proposal Content Payload.

Both are immutable after submission.

The following information is maintained outside this document as authoritative Runtime or project records:

- Submission events and timestamps.
- Proposal operational status.
- Review results.
- Approval and rejection records.
- Decision records.
- Revision history.
- Content digest and approval integrity metadata.

A rendered view may display this external information, but it must not be written back into the submitted Proposal Revision.

Approval applies to the exact Proposal Identity and Content Payload identified by the authoritative approval record.

The content digest must cover the complete Proposal Identity and complete Content Payload. It must exclude all Runtime-managed external information listed in this section.

The digest calculation and canonicalization method are defined by the applicable integrity and canonical data specifications.

---

## 2. Source Request and Requirements

### 2.1 Original Request

| Field | Value |
|---|---|
| Source Request Reference | `{{REQUEST_REFERENCE}}` |
| Source Request Revision | `{{REQUEST_REVISION}}` |
| Original Request Text | `{{ORIGINAL_REQUEST_TEXT}}` |

Preserve the original user instruction without reinterpretation.

If the original Request exists as a separate authoritative artifact, provide its reference. The reproduced text must remain consistent with that source.

### 2.2 Request Interpretation

- **Interpretation:** `{{REQUEST_INTERPRETATION}}`
- **Ambiguities:** `{{AMBIGUITIES}}`
- **Potential Misinterpretations:** `{{POTENTIAL_MISINTERPRETATIONS}}`
- **Clarification Required:** `{{CLARIFICATION_REQUIRED}}`
- **Clarification Details:** `{{CLARIFICATION_DETAILS}}`

This section records the proposal author's interpretation. It does not represent PM confirmation.

If clarification is required, at least one corresponding Decision Request (DRQ) must be recorded in Section 12.1.

An unconfirmed interpretation must not be treated as an authorized change to the original Request.

### 2.3 Requirements

| Requirement ID | Requirement | Source Reference | Proposed Priority | Notes |
|---|---|---|---|---|
| REQ-01 | `{{REQUIREMENT}}` | `{{SOURCE_REFERENCE}}` | `{{PROPOSED_PRIORITY}}` | `{{NOTES}}` |

Rules:

- Requirements describe obligations derived from the Request.
- Requirements should describe what must be satisfied, not prescribe implementation unless the Request explicitly requires it.
- Requirement IDs identify logical Requirements within the Plan and should remain stable across Proposal Revisions when the underlying obligation remains substantially unchanged.
- A materially changed, withdrawn, or replaced Requirement must remain traceable to its preceding identity.
- Requirements must not be silently omitted during revision.
- Each Requirement must be covered by one or more Plan Acceptance Criteria (PAC), or have an explicit rationale explaining why it is not independently represented.
- `Proposed Priority` must use one of the provisional values `Low`, `Medium`, `High`, `Critical`, or `Unknown`. The Validator must reject other values.

Requirements are distinct from PACs, Verification Activities, and Task Candidates.

### 2.4 Constraints

| Constraint ID | Constraint | Source | Impact | Notes |
|---|---|---|---|---|
| CON-01 | `{{CONSTRAINT}}` | `{{SOURCE}}` | `{{IMPACT}}` | `{{NOTES}}` |

Distinguish constraints from unverified assumptions and external dependencies.

### 2.5 Assumptions

| Assumption ID | Assumption | Reason | Verification Needed | Impact if False |
|---|---|---|---|---|
| ASM-01 | `{{ASSUMPTION}}` | `{{REASON}}` | `{{YES_NO_CONDITIONAL}}` | `{{IMPACT}}` |

Assumptions must not be presented as verified facts.

### 2.6 Evidence and Source Facts

| Fact ID | Factual Statement | Evidence Reference | Verification Status |
|---|---|---|---|
| FACT-01 | `{{FACT}}` | `{{EVIDENCE_REFERENCE}}` | `{{VERIFIED_UNVERIFIED}}` |

Rules:

- Material factual claims must identify their supporting evidence.
- `Verified` requires at least one relevant Evidence Reference.
- The existence of a reference does not automatically prove that it supports the claim.
- Unverified information must remain explicitly identified as unverified.

---

## 3. Objectives and Scope

### 3.1 Objective

`{{OBJECTIVE}}`

### 3.2 Expected Outcome

`{{EXPECTED_OUTCOME}}`

### 3.3 Proposed Scope

`{{PROPOSED_SCOPE}}`

### 3.4 Proposed Exclusions

| Exclusion ID | Proposed Exclusion | Reason | Related Requirement IDs |
|---|---|---|---|
| EXC-01 | `{{EXCLUSION}}` | `{{REASON}}` | `{{REQUIREMENT_IDS_OR_NA}}` |

Exclusions are recommendations, not authorized decisions.

Every proposed exclusion must have a corresponding DRQ in Section 12.1. The PM must evaluate whether the exclusion is consistent with the Request, Requirements, and governing project rules.

The resulting decision must be recorded externally.

---

## 4. Proposed Approach

### 4.1 Overview

`{{APPROACH_OVERVIEW}}`

### 4.2 Implementation Strategy

`{{IMPLEMENTATION_STRATEGY}}`

### 4.3 Technical Approach

`{{TECHNICAL_APPROACH}}`

### 4.4 Alternatives Considered

| Alternative ID | Alternative | Advantages | Disadvantages | Recommendation |
|---|---|---|---|---|
| ALT-01 | `{{ALTERNATIVE}}` | `{{ADVANTAGES}}` | `{{DISADVANTAGES}}` | `{{RECOMMENDATION}}` |

Recommendations do not constitute approved decisions.

---

## 5. Architecture and Design

### 5.1 Affected Components

| Component ID | Component | Current State | Proposed Change |
|---|---|---|---|
| CMP-01 | `{{COMPONENT}}` | `{{CURRENT_STATE}}` | `{{PROPOSED_CHANGE}}` |

### 5.2 Design Description

`{{DESIGN_DESCRIPTION}}`

### 5.3 External Dependencies

| Dependency ID | Dependency | Type | Required Condition | Failure Impact |
|---|---|---|---|---|
| DEP-01 | `{{DEPENDENCY}}` | `{{DEPENDENCY_TYPE}}` | `{{REQUIRED_CONDITION}}` | `{{FAILURE_IMPACT}}` |

Internal dependencies between Task Candidates belong in Section 6.

### 5.4 Compatibility Considerations

`{{COMPATIBILITY_CONSIDERATIONS}}`

Identify potential breaking changes explicitly.

### 5.5 Proposed Design Decisions and Rationale

| Decision Reference | Proposed Decision | Rationale | Alternatives Considered |
|---|---|---|---|
| `{{DECISION_REFERENCE_OR_NA}}` | `{{PROPOSED_DECISION}}` | `{{RATIONALE}}` | `{{ALTERNATIVE_IDS_OR_NA}}` |

This section contains recommendations, not approved Decision Records.

---

## 6. Task Candidates

Task Candidates describe proposed units of work that may become formal Tasks after Plan approval and the required formalization process.

A Task Candidate:

- Is a provisional planning element, not an independent RPT entity.
- Is not a formal Task.
- Does not have execution authority.
- Must not be executed merely because the Proposal or Plan has been approved.

6.1 Task Candidate Overview — Rendering Instruction

This overview is a derived view generated from the canonical Task Candidate records.

It must not be included in the submitted Proposal source document.

When a human-readable overview is needed during manual operation, it must be generated outside the submitted Proposal, either as a separate artifact or as a rendered viewing copy.

Any such viewing copy must:

Identify its exact source Proposal reference, using the format [PLAN-ID]@[PROPOSAL-REVISION].

Be explicitly marked as Non-Authoritative View.

Not be treated as an independent source of truth.

Not be modified independently of its canonical source data.

The submitted Proposal must contain only the canonical Task Candidate records.

### 6.2 Task Candidate Details — Canonical Content

For each Task Candidate, provide one record.

#### TC-01 — {{CANDIDATE_TITLE}}

| Field | Value |
|---|---|
| Candidate ID | `TC-01` |
| Title | `{{TITLE}}` |
| Proposed Status | `{{PROPOSED}}` |
| Supersedes Candidate ID | `{{CANDIDATE_ID_OR_NA}}` |
| Objective | `{{OBJECTIVE}}` |
| Proposed Role | `{{ROLE}}` |
| Proposed Priority | `{{PROPOSED_PRIORITY}}` |
| Related Requirements | `{{REQUIREMENT_IDS}}` |
| Proposed Acceptance Conditions | `{{ACCEPTANCE_CONDITIONS}}` |
| Internal Dependencies | `{{CANDIDATE_IDS_OR_NA}}` |
| External Dependencies | `{{DEPENDENCY_IDS_OR_NA}}` |
| Affected Components | `{{COMPONENT_IDS_OR_NA}}` |
| Proposed Escalation Conditions | `{{ESCALATION_CONDITIONS}}` |
| Proposed Stop Conditions | `{{STOP_CONDITIONS}}` |
| Failure Handling Recommendation | `{{FAILURE_HANDLING}}` |

**Description**

`{{DESCRIPTION}}`

**Expected Deliverables**

`{{EXPECTED_DELIVERABLES}}`

**Implementation Notes**

`{{IMPLEMENTATION_NOTES}}`

Rules:

- Candidate IDs identify logical Task Candidates within the Plan.
- The same logical Candidate should retain its ID across Proposal Revisions.
- A new ID is required when the candidate's meaning or responsibility boundary changes substantially.
- `Proposed Status` must be one of `Proposed`, `Withdrawn`, or `Superseded`.
- In the initial Proposal Revision (`Proposal Revision = 1`), all Task Candidates must have `Proposed Status = Proposed`. The Validator must reject `Withdrawn` or `Superseded` in the initial revision.
- Withdrawn and superseded Candidates must remain traceable and must not be silently deleted.
- `Supersedes Candidate ID` identifies the preceding Candidate when applicable.
- Proposed stop and escalation conditions must not weaken project-wide rules.
- A formal Task must preserve its source Request ID, Plan ID, Proposal Revision, and Candidate ID.
- `Proposed Priority` must use one of the provisional values `Low`, `Medium`, `High`, `Critical`, or `Unknown`. The Validator must reject other values.

These Priority values are provisional and will be governed by the project-wide Common Vocabulary when it is established.

### 6.3 Task Decomposition Rationale

`{{TASK_DECOMPOSITION_RATIONALE}}`

Address:

- Whether each Candidate has a sufficiently independent objective.
- Whether dependencies require sequential execution.
- Whether Candidates could be combined without weakening traceability or verification.
- Whether any Candidate is too broad or too narrow.
- Whether the decomposition covers all Requirements.
- Whether independent verification is possible where appropriate.

### 6.4 Candidate Dependencies

Internal dependencies must reference Candidate IDs. External dependencies must reference Dependency IDs.

The relationships must be checked for:

- Missing references.
- References to withdrawn or superseded Candidates.
- Circular dependencies.
- Conflicts with the proposed execution sequence.

Dependencies must be validated before Task formalization.

---

## 7. Plan-Level Acceptance Criteria

Plan Acceptance Criteria define the conditions for determining whether the Plan as a whole has achieved its intended outcome.

| PAC ID | Acceptance Criterion | Related Requirement IDs | Required Evidence Description | Proposed Result |
|---|---|---|---|---|
| PAC-01 | `{{ACCEPTANCE_CRITERION}}` | `{{REQUIREMENT_IDS}}` | `{{EVIDENCE_DESCRIPTION}}` | `{{EXPECTED_RESULT}}` |

Rules:

- Each PAC must be objectively verifiable.
- The canonical relationship is recorded from PAC to Requirement.
- Reverse Requirement-to-PAC listings, if displayed, are derived views and must not be independently maintained.
- PACs must collectively cover the Plan's required outcomes.
- PACs must not contradict the original Request or its Requirements.
- Task-level acceptance conditions do not replace Plan-level acceptance criteria.
- Proposed results are expectations, not evidence of successful completion.
- The PM must review the adequacy, completeness, and verifiability of the PACs themselves.

Plan completion requires evaluation of all applicable PACs by the authorized decision-maker.

---

## 8. Verification Strategy

### 8.1 Verification Overview

`{{VERIFICATION_OVERVIEW}}`

### 8.2 Verification Activities — Canonical Relationships

| VER ID | Verification Activity | Related PAC IDs | Related Candidate IDs | Proposed Responsible Role |
|---|---|---|---|---|
| VER-01 | `{{VERIFICATION_ACTIVITY}}` | `{{PAC_IDS}}` | `{{CANDIDATE_IDS_OR_NA}}` | `{{ROLE}}` |

The canonical relationship is recorded from Verification Activity to PAC and Candidate.

Reverse PAC-to-Verification and Candidate-to-Verification listings must be derived views.

### 8.3 Verification Environment

| Environment ID | Environment | Purpose | Mock / Stub Usage | External Access | Restrictions |
|---|---|---|---|---|---|
| ENV-01 | `{{ENVIRONMENT}}` | `{{PURPOSE}}` | `{{MOCK_STUB_USAGE}}` | `{{ACCESS_REQUIREMENT}}` | `{{RESTRICTIONS}}` |

Identify whether verification requires external services, production data, persistent state changes, or operations with external impact.

Such operations remain subject to applicable permission and approval rules.

### 8.4 Evidence Requirements

`{{EVIDENCE_REQUIREMENTS}}`

Evidence may include test reports, build logs, command output, review reports, artifact references, commit references, and screenshots where appropriate.

Section 7 describes evidence expected for each PAC. This section defines general evidence collection and quality requirements.

### 8.5 Re-verification Conditions

`{{REVERIFICATION_CONDITIONS}}`

Identify conditions that require verification to be repeated, such as changes to affected components, dependencies, acceptance criteria, interfaces, or verification environments.

Where possible, identify affected PAC and VER IDs.

---

## 9. Risks and Open Items

### 9.1 Risks

| Risk ID | Risk | Likelihood | Impact | Affected Candidate IDs | Proposed Mitigation |
|---|---|---|---|---|---|
| RSK-01 | `{{RISK}}` | `{{LIKELIHOOD}}` | `{{IMPACT}}` | `{{CANDIDATE_IDS_OR_PLAN_WIDE}}` | `{{MITIGATION}}` |

Likelihood and Impact values are proposals. Use the applicable common vocabulary when defined. Until then, use the provisional values `Low`, `Medium`, `High`, or `Unknown`.

### 9.2 Open Items

| Open Item ID | Description | Type | Blocking Scope Type | Target Candidate ID | Related IDs | Proposed Resolution | Proposed Responsible Role |
|---|---|---|---|---|---|---|---|
| OPN-01 | `{{DESCRIPTION}}` | `{{ISSUE_OR_QUESTION}}` | `{{PLAN_APPROVAL_CANDIDATE_FORMALIZATION_NONE}}` | `{{CANDIDATE_ID_OR_NA}}` | `{{RELATED_IDS}}` | `{{RESOLUTION}}` | `{{ROLE}}` |

`Blocking Scope Type` must be one of:

- `PlanApproval`
- `CandidateFormalization`
- `None`

`Target Candidate ID` is required when the scope type is `CandidateFormalization`; otherwise use `N/A`.

Rules:

- Issues and questions must be recorded here.
- The proposal author may recommend resolutions but must not present them as authorized decisions.
- An item blocking Plan approval must not be represented as non-blocking.
- An OPN with `Blocking Scope Type = PlanApproval` must have a corresponding DRQ in Section 12.1.
- Open Items must remain traceable across Proposal Revisions until resolved or formally withdrawn.

### 9.3 Failure, Rollback, and Recovery Strategy

`{{FAILURE_ROLLBACK_RECOVERY_STRATEGY}}`

Describe relevant stop conditions, rollback feasibility, state preservation, recovery recommendations, and conditions requiring PM or user intervention.

Actual execution must follow applicable authorization, permission, and recovery rules.

---

## 10. Automation Readiness

### 10.1 Activity Handling

| Activity ID | Activity | Proposed Handling | Required Capability | Notes |
|---|---|---|---|---|
| ACT-01 | `{{ACTIVITY}}` | `{{RUNTIME_LLM_HUMAN_MIXED}}` | `{{CAPABILITY}}` | `{{NOTES}}` |

Proposed handling does not grant permissions or establish execution authority.

### 10.2 Required Tools

| Tool ID | Tool or Capability | Purpose | Inputs | Expected Outputs |
|---|---|---|---|---|
| TOOL-01 | `{{TOOL_OR_CAPABILITY}}` | `{{PURPOSE}}` | `{{INPUTS}}` | `{{OUTPUTS}}` |

Identify required capabilities for repository inspection, file operations, command execution, testing, validation, rendering, and artifact handoff.

Tool availability does not imply authorization to perform every operation supported by that tool.

### 10.3 Validation Requirements

Separate validation requirements into two categories.

**Common Validation Requirements**

These are governed by project-wide specifications and must be enforced consistently across applicable artifacts.

Examples:

- Required fields and field types.
- ID format and uniqueness.
- Reference resolution.
- Revision identity.
- Placeholder detection.
- Approval and authorization integrity.

**Plan-Specific Validation Requirements**

| Validation Rule ID | Target | Condition to Check | Severity | Blocking Gate |
|---|---|---|---|---|
| PV-01 | `{{TARGET}}` | `{{CONDITION}}` | `{{ERROR_OR_WARNING}}` | `{{GATE_OR_NONE}}` |

Plan-specific rules may add checks but must not weaken common rules.

At minimum, the Validator must check:

- Required fields are present.
- Local IDs are unique within their defined scope.
- References resolve.
- Every Requirement ID defined in Section 2.3 must be referenced by at least one PAC's Related Requirement IDs in Section 7.
- The Validator must identify Requirements that are not referenced by any PAC.
- Reverse Requirement-to-PAC listings, if generated, must be derived from the PAC-to-Requirement relationships.
- VER-to-PAC and VER-to-Candidate references are valid.
- Verified facts have relevant Evidence References.
- Candidate dependencies are valid and acyclic.
- Withdrawn or superseded Candidates are not treated as active.
- No unresolved template placeholders remain.
- No blocking Open Items remain at the relevant approval gate.
- No Task Candidate is treated as an executable Task without formalization and assignment.
- Required DRQs exist for the conditions defined in Section 12.1.

The Validator must distinguish blocking errors from non-blocking warnings.

### 10.4 Rendering Requirements

Separate rendering requirements into two categories.

**Common Rendering Requirements**

These are governed by project-wide rendering specifications.

Examples:

- Render canonical IDs and references consistently.
- Generate summaries from canonical records.
- Display authoritative approval information from external records.
- Display operational status from Runtime metadata.
- Preserve source revision traceability.

**Plan-Specific Rendering Requirements**

| Rendering Rule ID | Source Data | Desired View | Notes |
|---|---|---|---|
| PR-01 | `{{SOURCE_DATA}}` | `{{DESIRED_VIEW}}` | `{{NOTES}}` |

Rendered views must not become independent sources of truth.

A rendered document must preserve traceability to its canonical content and revision.

### 10.5 Recommended Approval and Escalation Points

| Point ID | Situation | Proposal Author's Recommendation | Reason |
|---|---|---|---|
| APR-01 | `{{SITUATION}}` | `{{RECOMMENDATION}}` | `{{REASON}}` |

Recommendations must not weaken mandatory approval requirements.

### 10.6 Automation Limitations

`{{AUTOMATION_LIMITATIONS}}`

Distinguish limitations of available tools, Runtime capabilities, LLM judgment, human judgment, and operations that are currently manual but may be automated later.

Future automation must preserve authorization, validation, traceability, and approval requirements.

---

## 11. References and Identity Rules

### 11.1 References

| Reference ID | Artifact / Source | Revision or Version | Location | Purpose |
|---|---|---|---|---|
| REF-01 | `{{ARTIFACT}}` | `{{REVISION_OR_VERSION}}` | `{{PATH_OR_URI}}` | `{{PURPOSE}}` |

References must identify the source sufficiently for another agent or Runtime tool to locate the intended artifact.

### 11.2 Qualified References

For an ID local to another Plan Proposal, use:

`[PLAN-ID]@[PROPOSAL-REVISION]#[LOCAL-ID]`

Example:

`PLAN-001@1#TC-01`

The reference identifies an exact Proposal Revision. References to `latest`, unspecified revisions, or other mutable aliases must not be used in immutable Proposal content.

For other artifact types, use their authoritative reference rules.

### 11.3 ID Scope and Stability

Until a project-wide ID specification is approved:

- Local IDs must be unique within their defined Plan Proposal scope.
- IDs must not be reused for unrelated logical items.
- Requirement, Candidate, and PAC IDs should remain stable across revisions while their logical identity remains substantially unchanged.
- Other IDs may be retained or replaced according to whether the referenced logical item remains the same.
- Withdrawn and superseded items must remain traceable.
- Cross-Plan references must identify the owning Plan and exact Proposal Revision.
- Global uniqueness and cross-artifact reference resolution are responsibilities of the future common ID specification and Runtime.

The rules in this section are local template conventions. They do not establish a complete project-wide ID standard.

---

## 12. Submission Notes

### 12.1 Decision Requests

| Decision Request ID | Question / Confirmation Required | Related IDs | Proposed Decision Authority |
|---|---|---|---|
| DRQ-01 | `{{DECISION_OR_CONFIRMATION_REQUIRED}}` | `{{RELATED_IDS}}` | `{{AUTHORITY}}` |

A DRQ is a request for a decision, not a decision record.

A corresponding DRQ is mandatory when any of the following applies:

1. `Clarification Required = Yes` in Section 2.2.
2. A Proposed Exclusion exists in Section 3.4.
3. An Open Item has `Blocking Scope Type = PlanApproval` in Section 9.2.
4. Another section explicitly identifies a matter requiring an authorized decision.

The Validator must check these conditions and confirm that each has a corresponding DRQ.

A DRQ must identify the matter requiring a decision and link to the relevant Requirement, Exclusion, Open Item, or other source item.

The resulting decision must be recorded in an authoritative external Decision or Approval Record. It must not be written back into the submitted Proposal Revision.

The canonical relationship is recorded from DRQ to its related source items through `Related IDs`.

Source items must not maintain reverse DRQ references. Any reverse listing of related DRQs must be generated as a derived view.

`Proposed Decision Authority` is a recommendation only. Actual decision authority is determined by the applicable project governance rules.

### 12.2 Additional Notes

`{{ADDITIONAL_NOTES_OR_NA_WITH_REASON}}`

Do not use this section as an alternative location for Requirements, decisions, risks, dependencies, or Open Items.

---

## Usage Rules

1. This document is a Plan Proposal, not an execution authorization.
2. The original Request must remain distinguishable from the proposal author's interpretation.
3. Proposal Identity and Content Payload are immutable after submission.
4. Content changes after submission require a new Proposal Revision.
5. Proposal status, approvals, decisions, submission events, and revision history are external authoritative records.
6. Plan ID assignment does not mean that the Plan is approved.
7. Requirements, Constraints, Assumptions, Facts, and Recommendations must not be conflated.
8. Verified facts must have relevant Evidence References.
9. Task Candidates are provisional planning elements, not formal Tasks.
10. Task formalization must preserve Request ID, Plan ID, Proposal Revision, and Candidate ID.
11. Candidate-to-Task mapping must be maintained in authoritative Task formalization or registration records.
12. Plan approval and Plan completion approval are separate decisions.
13. Plan-level acceptance criteria must not be replaced by Task-level completion conditions.
14. The PM must review the adequacy and verifiability of PACs themselves.
15. Proposed exclusions, priorities, stop conditions, escalation conditions, and approval points are recommendations, not authorized decisions.
16. Proposed stop and escalation conditions must not weaken mandatory project-wide rules.
17. Required, Conditional, and Optional fields must be interpreted according to applicable field definitions and template governance rules.
18. If a field is not applicable, use `N/A` when the reason is self-evident and no explanation is needed. Use `N/A: [Reason]` when an explanation is required. Applicable field definitions determine whether a reason is mandatory. Do not use an empty value to conceal missing information.
19. Unknown and unverified information must be explicitly identified.
20. No unresolved placeholder may remain in a Proposal submitted for review. The canonical placeholder syntax is `{{UPPER_SNAKE_CASE}}`. The Validator must detect unresolved placeholders using this syntax. Square brackets used in explanatory examples, qualified references, or ordinary prose are not placeholders. When the same placeholder name appears more than once, each occurrence is identified by its document location.
21. The canonical relationships defined in this template are the authoritative relationships. Reverse listings and summaries are derived views.
22. Section 6.1 is a derived view. It must not be independently authored or maintained as canonical content.
23. Qualified references must identify an exact artifact revision.
24. Plan-specific validation and rendering rules may extend, but must not weaken, common project rules.
25. A field, tool, or automation recommendation does not grant additional authority to an agent.
26. The template supports manual artifact handoff and future Runtime-driven ToolCalling without changing approval or authorization requirements.
27. This template defines a logical document structure. Global ID allocation, common vocabulary, field definitions, canonical serialization, digest generation, approval integrity, artifact registration, and workflow transitions remain governed by their respective project specifications.

---

End of Plan Proposal Template v0.4.