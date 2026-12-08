
# Test and Verification Report

## 1. Report Information

- **Report ID:** [Required]
- **Task ID:** [Required]
- **Authoring Role:** Debugger / Tester
- **Receiving Role:** [Required]
- **Related Task IDs:** [Optional]
- **Report Status:** [Draft / Submitted / Revised]
- **Created:** [Required]
- **Last Updated:** [Required]

## 2. Verification Target

- **Task Assignment:** [Required]
- **Implementation Report:** [Required]
- **Target Commit:** [Required]
- **Target Branch:** [Required]
- **Verification Scope:** [Required]

Identify the exact implementation or artifact being verified.

## 3. Verification Objectives

[Required]

List the requirements and acceptance criteria to be independently evaluated.

## 4. Test Environment and Preconditions

[Required]

Record:

- Operating system.
- Runtime and tool versions.
- Relevant configuration.
- Dependencies.
- Test data.
- Required services.
- Preconditions.
- Known environmental limitations.

Use `Not Applicable` where appropriate.

## 5. Verification Strategy

[Required]

Describe the test approach, selected test cases, priorities, and reasons for any exclusions.

## 6. Test Results

| Test ID | Target Criterion | Test Description | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| TEST-01 | AC-01 | [Description] | [Expected] | [Observed] | [Passed / Failed / Blocked / Not Run] |

Every reported result must correspond to an actually executed test or explicitly identified non-execution.

## 7. Execution Evidence

[Required]

For each significant test, include:

- Executed command or procedure.
- Relevant input and preconditions.
- Actual output.
- Exit code where applicable.
- Log, screenshot, or artifact reference.
- Timestamp or execution identifier where available.

## 8. Acceptance Criteria Evaluation

| Criterion ID | Verification Result | Status | Evidence |
|---|---|---|---|
| AC-01 | [Finding] | [Satisfied / Not Satisfied / Partially Satisfied / Unverified] | [Reference] |

Do not modify the original acceptance criteria.

## 9. Defects and Anomalies

[Required]

List identified defects, unexpected behavior, and anomalies.

For each item, reference a separate BugReport when detailed investigation is required.

Use `None Identified` only when the relevant scope was actually examined.

## 10. Test Coverage and Limitations

[Required]

Identify:

- Untested requirements.
- Excluded test cases.
- Environmental constraints.
- Unavailable test resources.
- Areas requiring additional investigation.
- Remaining uncertainty.

## 11. Verification Conclusion

- **Overall Verification Result:** [Passed / Failed / Partially Passed / Blocked / Not Verified]
- **Acceptance Criteria Result:** [Satisfied / Partially Satisfied / Not Satisfied / Undetermined]
- **Further Work Required:** [Yes / No]
- **Recommended Next Role:** [Required]
- **Reason:** [Required]

A successful subset of tests must not be presented as proof that the entire task is correct.

## 12. Handoff

[Required]

Specify the next action and provide all evidence needed by the receiving role.

---

End of Test and Verification Report.
