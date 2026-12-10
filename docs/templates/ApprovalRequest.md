
# Approval Request


## 1. Request Information

- **Approval Request ID:** [Required]
- **Request ID:** [Required]
- **Related Plan ID:** [Conditional]
- **Related Task ID:** [Conditional]
- **Requesting Role:** [Required]
- **Decision Authority:** [Required]
- **Related Task IDs:** [Optional]
- **Related Decision IDs:** [Optional]
- **Request Status:** Pending
- **Created:** [Required]
- **Last Updated:** [Required]

### 1.1 Reference Requirements

- `Approval Request ID` uniquely identifies this approval request.
- `Request ID` identifies the originating user Request.
- `Related Plan ID` must be provided when the decision concerns a specific Plan.
- `Related Task ID` must be provided when the decision concerns a specific Task.
- `Related Plan ID` and `Related Task ID` are not required for decisions that occur before the corresponding entity is created.
- When a decision concerns multiple Tasks, list them under `Related Task IDs`.
- References must identify existing records. A reference to an entity that has not yet been created must not be fabricated.


## 2. Decision Required

[Required]

State the exact decision or authorization being requested.

The request must distinguish between:

- Approval of a requirement or design.
- Approval of a proposed change.
- Authorization to perform an operation.
- Acceptance of a documented risk.
- Clarification of an unresolved requirement.

Do not combine unrelated decisions into one request.

## 3. Background

[Required]

Explain why the decision is necessary.

Include the relevant task context and authoritative references.

The approval request may concern a Request, a Plan, a Task, or a project-level matter associated with the originating Request.

A Task ID must not be required when the decision is requested before Task generation.

The background must identify the decision scope and explain which workflow activity depends on the decision.


## 4. Current Situation

[Required]

Describe confirmed facts, current conditions, and relevant evidence.

Separate facts from hypotheses and unverified information.

## 5. Available Options

[Required]

For each option, explain:

- Description.
- Benefits.
- Disadvantages.
- Risks.
- Consequences.
- Dependencies.

If there is only one viable option, explain why alternatives are unavailable.

## 6. Requesting Agent's Recommendation

[Required]

State the recommended option and explain the rationale.

The recommendation is not an approval.

## 7. Impact Assessment

[Required]

Describe the potential impact on:

- Requirements.
- Architecture.
- Implementation.
- Security and permissions.
- Schedule and dependencies.
- Existing work.
- Documentation.
- Future maintenance.

## 8. Consequences of No Decision

[Required]

Explain what will happen if the request is rejected, deferred, or left unanswered.

Identify whether work must remain blocked.

## 9. Supporting References

[Required]

List relevant documents, reports, source files, commits, logs, and other evidence.

## 10. Requested Decision

- **Requested Decision:** [Required]
- **Requested Option:** [Required]
- **Decision Deadline:** [Optional]
- **Can Work Continue Without This Decision?:** [Yes / No / Partially]
- **Affected Work:** [Required]

## 11. Decision Record

This section must be completed only by the authorized decision maker or recorded from an explicit decision.

- **Decision:** [Pending / Approved / Rejected / Deferred / Requires Revision]
- **Selected Option:** [Conditional]
- **Decision Maker:** [Required when decided]
- **Decision Date:** [Required when decided]
- **Rationale:** [Required when decided]
- **Conditions or Restrictions:** [Required when applicable]
- **Related Decision Record:** [Conditional]

Submitting this request does not authorize the requested action.

Silence or lack of response must not be interpreted as approval.

## 12. Follow-up

[Required]

Specify the next action after the decision and the responsible role.

---

End of Approval Request.
