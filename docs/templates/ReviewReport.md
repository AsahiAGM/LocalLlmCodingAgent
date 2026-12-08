
# Review Report

## 1. Report Information

- **Report ID:** [Required]
- **Task ID:** [Required]
- **Authoring Role:** Review
- **Receiving Role:** [Required]
- **Related Task IDs:** [Optional]
- **Report Status:** [Draft / Submitted / Revised]
- **Created:** [Required]
- **Last Updated:** [Required]

## 2. Review Target

- **Task Assignment:** [Required]
- **Implementation Report:** [Required]
- **Target Commit:** [Required]
- **Target Branch:** [Required]
- **Files or Artifacts Reviewed:** [Required]

Identify the exact revision under review.

## 3. Review Scope

[Required]

List the areas evaluated, such as:

- Requirement compliance.
- Architecture and design.
- Correctness.
- Maintainability.
- Security.
- Error handling.
- Test quality.
- Documentation consistency.
- Compatibility.

Identify excluded areas explicitly.

## 4. Applicable References

[Required]

List relevant requirements, architecture documents, decisions, Agent Contracts, Protocols, and acceptance criteria.

## 5. Review Method

[Required]

Describe the inspection and evaluation performed.

Include tools, source inspection, tests, or other methods where relevant.

Do not claim that tests were executed if the review only inspected their definitions or existing results.

## 6. Findings

| Finding ID | Severity | Category | Location | Summary |
|---|---|---|---|---|
| REV-01 | [Critical / High / Medium / Low / Informational] | [Category] | [Path and location] | [Summary] |

For each finding, provide the following details.

### Finding: [Finding ID]

- **Evidence:** [Required]
- **Expected Condition:** [Required]
- **Observed Condition:** [Required]
- **Impact:** [Required]
- **Confidence:** [Confirmed / Strongly Supported / Hypothesis]
- **Recommendation:** [Required]
- **Requires Correction:** [Yes / No / Undetermined]
- **Related Bug ID:** [Conditional]

Distinguish confirmed defects from risks, suggestions, and unresolved questions.

## 7. Positive Observations

[Optional]

Record relevant aspects that were verified to satisfy the intended requirements or design.

Avoid unsupported general statements.

## 8. Review Coverage and Limitations

[Required]

List:

- Reviewed areas.
- Areas not reviewed.
- Missing evidence.
- Unavailable tools or resources.
- Remaining uncertainty.

## 9. Review Conclusion

- **Overall Result:** [Approved / Approved with Observations / Changes Required / Blocked]
- **Critical Findings:** [Count or Not Applicable]
- **Unresolved Findings:** [List or None]
- **Further Action Required:** [Yes / No]
- **Recommended Next Role:** [Required]

The review result is an independent assessment. It does not independently authorize changes or bypass PM's completion evaluation.

## 10. Handoff

[Required]

Specify the next action and reference all findings and supporting evidence.

---

End of Review Report.
