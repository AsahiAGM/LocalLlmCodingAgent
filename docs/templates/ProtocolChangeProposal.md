
# Protocol Change Proposal

## 1. Proposal Information

- **Change ID:** [Required]
- **Proposal Title:** [Required]
- **Current Protocol Version:** [Required]
- **Proposed Protocol Version:** [Required]
- **Authoring Role:** [Required]
- **Requesting Role:** [Required]
- **Receiving Role:** [Required]
- **Created:** [Required]
- **Last Updated:** [Required]
- **Approval Status:** Proposed / Draft / Under Review / Approved / Rejected / Withdrawn
- **Verification Progress:** Not Started / In Progress / Completed / Blocked
- **Verification Result:** Not Verified / Verified / Partially Verified / Verification Blocked
- **Related Task IDs:** [Conditional]
- **Related Decision IDs:** [Conditional]
- **Related Change IDs:** [Conditional]

## 2. Change Reason

[Required]

Explain why this Protocol change is being considered.

Identify the operational need or problem that motivates the proposal.

Distinguish observed facts from assumptions and opinions.

## 3. Problem Description

[Required]

### 3.1 Affected Process or Rule

Identify the Protocol document, section, procedure, or operating behavior affected by the problem.

### 3.2 Expected Behavior

Describe the intended behavior under the currently approved Protocol.

### 3.3 Observed Behavior

Describe the actual behavior or operational difficulty.

### 3.4 Discrepancy

Explain the difference between expected and observed behavior.

### 3.5 Scope and Frequency

Describe the affected agents, tasks, workflows, and frequency of occurrence where known.

### 3.6 Uncertainty and Alternative Explanations

Identify unverified assumptions, incomplete evidence, or plausible alternative explanations.

Use `Unknown`, `Unverified`, or `Not Applicable` where appropriate.

## 4. Supporting Evidence

[Required]

List the evidence supporting the identified problem.

| Evidence ID | Evidence Description | Source / Reference | Evidence Type | Confidence |
|---|---|---|---|---|
| E-001 | [Description] | [Task / Report / Commit / Document] | Confirmed Fact / Supported Conclusion / Hypothesis | High / Medium / Low |

Evidence may include:

- Task assignments and execution reports.
- Test and verification results.
- Review findings.
- Git commits and diffs.
- Document inconsistencies.
- Repeated operational failures.
- Other relevant observations.

Do not describe an unverified assumption as confirmed evidence.

## 5. Proposed Change

[Required]

Describe the exact intended Protocol changes.

### 5.1 Change Summary

Summarize the proposed modifications and their intended effect.

### 5.2 Detailed Changes

For each affected document, identify the intended modification.

| Target Document | Target Section | Current Rule | Proposed Change | Reason |
|---|---|---|---|---|
| [Path] | [Section] | [Current content or summary] | [Replacement / Addition / Removal] | [Reason] |

Where practical, provide exact replacement text or sufficiently detailed instructions to apply the change without inventing additional policy.

### 5.3 Rules to Preserve

Identify existing rules, responsibilities, restrictions, or behaviors that must remain unchanged.

### 5.4 Out-of-Scope Changes

Identify related changes that are explicitly excluded from this proposal.

## 6. Expected Impact

[Required]

Evaluate the expected benefits and potential negative effects.

### 6.1 Expected Benefits

- [Benefit]

### 6.2 Potential Negative Effects and Risks

- [Risk / Negative Effect]

### 6.3 Affected Roles

Identify the agents or project roles whose responsibilities or operating procedures may be affected.

### 6.4 Maintenance Impact

Describe expected effects on documentation maintenance, operational complexity, and future compatibility.

## 7. Affected Documents

[Required]

List all documents requiring modification, review, or consistency verification.

| Document Path | Relationship to Change | Required Action |
|---|---|---|
| [Path] | Directly Affected / Dependent / Related | Modify / Review / No Change Required |

Consider at least:

- Development Protocol.
- AI Interaction Protocol.
- Protocol Evolution.
- Agent Contracts.
- Workflow Specification.
- Documentation Governance.
- Related prompts and templates.

Use `Not Applicable` where a category is genuinely unaffected.

## 8. Compatibility Impact

[Required]

Evaluate whether the proposed change affects existing operating arrangements.

### 8.1 Existing Tasks

Describe whether tasks already in progress are affected.

### 8.2 Existing Prompts and Templates

Identify required changes to prompts, templates, and other operational instructions.

### 8.3 Backward Compatibility

Describe whether existing procedures and records remain interpretable and usable.

### 8.4 Migration or Transition Requirements

Describe any migration, revalidation, or transition work required.

If no transition is required, state `Not Applicable` and explain why.

## 9. Verification Plan

[Required]

Define how the applied change will be verified.

| Verification ID | Verification Objective | Method | Expected Result |
|---|---|---|---|
| V-001 | [Objective] | [Inspection / Comparison / Test / Other] | [Expected result] |

Verification should consider:

- Accurate application of the approved change.
- Consistency across affected documents.
- Validity of cross-document references.
- Absence of unintended contradictory rules.
- Correct Protocol Version and approval status.
- Compatibility with relevant tasks, prompts, and templates.

Distinguish planned verification from verification already completed.

## 10. Effective Scope

[Required]

Define when and where the approved change is intended to apply.

- **Effective Protocol Version:** [Required]
- **Effective Date or Activation Event:** [Required]
- **Applicable Agents:** [Required]
- **Applicable Tasks / Workflows:** [Required]
- **Active Tasks Affected:** Yes / No / Requires Explicit Decision
- **Migration or Revalidation Required:** Yes / No
- **Transition Instructions:** [Conditional]

The effective scope must follow `docs/protocol/ProtocolEvolution.md`.

Approval alone does not mean that the change has already been applied or activated.

## 11. Recommendation

[Required]

Provide the proposing agent's recommendation.

- **Recommendation:** Approve / Reject / Request Revision / Defer
- **Rationale:** [Required]
- **Outstanding Concerns:** [Required]

A recommendation is not an approval decision.

## 12. Approval Tracking

[Required]

Record the formal approval process.

- **Decision Authority:** [Required]
- **Approval Request Reference:** [Conditional]
- **Decision Record Reference:** [Conditional]
- **Approval Status:** Proposed / Draft / Under Review / Approved / Rejected / Withdrawn
- **Decision Date:** [Conditional]
- **Decision Evidence:** [Conditional]

This section must not be completed as approved based solely on an agent's recommendation or implementation.

A formal decision must be recorded by the authorized decision-maker.

Significant approved decisions must also be recorded under `docs/decisions/` in accordance with Documentation Governance.

## 13. Application and Verification Tracking

[Conditional — Required after approval]

Complete this section as the approved change is applied and verified.

### 13.1 Application

- **Responsible Role:** [Required]
- **Applied Documents:** [Required]
- **Application Commit:** [Conditional]
- **Application Result:** Not Started / In Progress / Completed / Blocked
- **Application Notes:** [Required]

### 13.2 Version Confirmation

- **Previous Protocol Version:** [Required]
- **Resulting Protocol Version:** [Required]
- **Version Confirmation Evidence:** [Required]

### 13.3 Verification Results

| Verification ID | Result | Evidence / Reference | Notes |
|---|---|---|---|
| V-001 | Passed / Failed / Blocked / Not Executed | [Reference] | [Notes] |

### 13.4 Final Verification Status

- **Verification Status:** Verified / Partially Verified / Not Verified / Verification Blocked
- **Verified By:** [Required]
- **Verification Date:** [Required]
- **Unresolved Issues:** [Required]

A change must not be reported as verified solely because its documents were edited or committed.

## 14. Related Records and Handoff

[Required]

List related records and identify the next responsible role.

- **Related Task Assignments:** [Conditional]
- **Related Reports:** [Conditional]
- **Related Commits:** [Conditional]
- **Related Decision Records:** [Conditional]
- **Next Responsible Role:** [Required]
- **Required Follow-up:** [Required]

Identify any outstanding actions, unresolved questions, or conditions preventing application or verification.

---

End of Protocol Change Proposal.
