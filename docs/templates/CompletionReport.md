
# Completion Report

## 1. Report Information

- **Report ID:** [Required]
- **Task ID:** [Required]
- **Authoring Role:** PM
- **Receiving Role:** [Required]
- **Related Task IDs:** [Optional]
- **Report Status:** [Draft / Submitted / Revised]
- **Created:** [Required]
- **Last Updated:** [Required]

## 2. Task Reference

- **Task Assignment:** [Required]
- **Task Objective:** [Required]
- **Original Scope:** [Required]

The original assignment remains the authoritative record of the task objective, scope, and acceptance criteria.

## 3. Work Summary

[Required]

Summarize the work performed by the assigned agents.

Reference their reports rather than reproducing their full contents.

## 4. Deliverable Evaluation

| Deliverable | Expected Location | Actual Reference | Result |
|---|---|---|---|
| [Deliverable] | [Expected] | [Actual] | [Accepted / Rejected / Pending / Not Applicable] |

## 5. Acceptance Criteria Evaluation

| Criterion ID | Original Acceptance Criterion | Evidence Reference | PM Evaluation |
|---|---|---|---|
| AC-01 | [Criterion] | [Evidence] | [Satisfied / Not Satisfied / Partially Satisfied / Undetermined] |

Do not modify the original acceptance criteria in this report.

Any approved change to acceptance criteria must be traceable to its authorization.

## 6. Verification and Review Summary

### 6.1 Independent Verification

- **Test Report:** [Required]
- **Overall Verification Result:** [Required]
- **Outstanding Verification Issues:** [Required]

### 6.2 Independent Review

- **Review Report:** [Required]
- **Overall Review Result:** [Required]
- **Outstanding Review Findings:** [Required]

Use `Not Applicable` only when the task does not require the corresponding activity under its approved scope.

## 7. Documentation Status

- **Documentation Report:** [Required]
- **Required Documentation Updates:** [Complete / Partial / Pending / Not Applicable]
- **Consistency Result:** [Verified / Partially Verified / Not Verified / Not Applicable]
- **Outstanding Documentation Issues:** [Required]

## 8. Defects and Outstanding Issues

[Required]

List unresolved defects, risks, limitations, and deferred work.

For each item, identify:

- Reference ID.
- Severity or impact.
- Current status.
- Responsible role.
- Required next action.

## 9. Approval and Authorization Status

[Required]

List required approvals and their actual status.

Reference the relevant ApprovalRequest and Decision Records.

A pending approval must not be treated as granted.

## 10. Git and Implementation State

- **Relevant Branch:** [Required]
- **Relevant Commits:** [Required]
- **Final Working Tree Status:** [Required]
- **Remote Operation Status:** [Required]

Distinguish committed changes from uncommitted changes and local state from remote state.

## 11. PM Completion Evaluation

- **Overall Task Result:** [Completed / Partially Completed / Blocked / Failed / Cancelled]
- **Acceptance Criteria:** [Satisfied / Partially Satisfied / Not Satisfied / Undetermined]
- **Mandatory Verification:** [Satisfied / Not Satisfied / Not Applicable]
- **Mandatory Review:** [Satisfied / Not Satisfied / Not Applicable]
- **Documentation Requirements:** [Satisfied / Not Satisfied / Not Applicable]
- **Required Approvals:** [Obtained / Pending / Rejected / Not Applicable]

### 11.1 Evaluation Rationale

[Required]

Explain why the selected overall result is justified by the available evidence.

A task must not be marked Completed while mandatory completion conditions remain unsatisfied.

Partially completed work must identify what remains and how it will be tracked.

## 12. Final Handoff or Project Update

[Required]

Specify:

- Next task or project stage.
- Remaining dependencies.
- Required user decisions.
- Relevant persistent records.
- Any necessary updates to the development plan.

## 13. PM Declaration

This report records PM's evaluation of the task against its approved acceptance criteria and required evidence.

It does not replace the original implementation, test, review, or documentation reports.

---

End of Completion Report.
