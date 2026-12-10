
# Task Assignment

## 1. Task Information

- **Task ID:** [Required]
- **Plan ID:** [Required]
- **Title:** [Required]
- **Request ID:** [Required]
- **Requesting Role:** [Required]
- **Assigned Role:** [Required]
- **Related Task IDs:** [Optional]
- **Related Decision IDs:** [Optional]
- **Priority:** [Required]
- **Task Status:** PendingRegistration
- **Created:** [Required]
- **Last Updated:** [Required]

### 1.1 Task Registration and Assignment Status

A Task document may be created before it is formally registered and assigned.

The following status progression applies:

- `PendingRegistration`: The Task document has been generated but its registration has not yet been verified by PM.
- `ReadyForAssignment`: PM has verified that the Task is registered and ready for formal assignment.
- `NotStarted`: PM has formally assigned the Task to the responsible agent, and execution has not yet started.

Creating or saving a Task document does not authorize execution.

A Task must not enter `NotStarted` before formal assignment.

## 2. Objective

[Required]

Describe the intended outcome of this task.

The objective must be specific, bounded, and consistent with approved project requirements.

## 3. Background and Context

[Required]

Explain why the task is necessary and provide the minimum context required for execution.

Distinguish confirmed information from assumptions or unresolved questions.

## 4. Scope

### 4.1 In Scope

[Required]

List the work explicitly assigned to the agent.

### 4.2 Out of Scope

[Required]

List related activities that must not be included in this task.

Use `Not Applicable` if no explicit exclusion is necessary.

## 5. References

[Required]

List the authoritative documents, previous reports, source files, commits, or other resources relevant to this task.

For each reference, briefly state why it is relevant.

## 6. Constraints and Restrictions

[Required]

Specify applicable:

- Technical constraints.
- File and directory boundaries.
- Agent responsibility boundaries.
- Execution restrictions.
- Dependency restrictions.
- Security requirements.
- Approval requirements.
- Prohibited operations.

Do not weaken restrictions defined by authoritative project documents.

## 7. Required Activities

[Required]

List the activities expected from the assigned agent.

The sequence should be specified when execution order matters.

## 8. Acceptance Criteria

[Required]

Define objectively assessable conditions that determine whether the task outcome is acceptable.

| ID | Acceptance Criterion | Verification Method | Mandatory |
|---|---|---|---|
| AC-01 | [Criterion] | [Method / Evidence] | Yes / No |

Acceptance criteria describe required outcomes. They must not be replaced with implementation plans or test results.

## 9. Expected Deliverables

[Required]

List the artifacts and reports expected from the assigned agent.

For each deliverable, identify:

- Expected document or artifact.
- Expected location or format.
- Required information.
- Intended recipient.

## 10. Reporting Requirements

[Required]

- **Required Report Template:** [Template name]
- **Report Recipient:** [Role]
- **Required Evidence:** [Evidence]
- **Required Commit Information:** [Yes / No / Conditional]
- **Required Handoff Information:** [Details]

## 11. Dependencies and Blocking Conditions

### 11.1 Dependencies

[Required]

List prerequisite tasks, decisions, resources, or external conditions.

Use `Not Applicable` if none exist.

### 11.2 Blocking Conditions

[Required]

Describe conditions that require the assigned agent to stop and report to PM or request user input.

## 12. Completion Conditions

[Required]

Describe the conditions the assigned agent must satisfy before submitting its report.

The agent's report is a handoff. It does not independently establish overall task completion.

## 13. Authorization and Approval

- **Assignment Authorized By:** [Required]
- **Authorization Reference:** [Required]
- **Additional Approval Required Before Execution:** [Yes / No]
- **Approval Reference:** [Conditional]

This section records assignment authority. It must not be interpreted as authorization for operations that require separate approval.

## 14. PM Notes

[Optional]

Additional coordination information that does not alter the approved objective, scope, or acceptance criteria.

---

End of Task Assignment.
