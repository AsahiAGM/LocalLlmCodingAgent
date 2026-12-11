# TASK-04 — Formal Task Assignment

## 1. Task Information

- **Task ID:** TASK-04
- **Plan ID:** PLAN-20261211-001
- **Title:** README Verification
- **Request ID:** REQ-20261211-001
- **Requesting Role:** PM
- **Assigned Role:** Debugger / Tester
- **Related Task IDs:** TASK-01, TASK-02, TASK-03, TASK-05
- **Related Decision IDs:** PM-TD-16, PM-TD-17, CI-01, CI-02, CI-03
- **Priority:** Normal
- **Task Status:** PendingRegistration
- **Created:** 2026-12-11
- **Last Updated:** 2026-12-11

### 1.1 Task Registration and Assignment Status

This Task follows the status progression defined in `docs/templates/TaskAssignment.md` and the PM Agent Contract.

- `PendingRegistration`: The Formal Assignment document has been generated, but its repository registration has not yet been verified by PM.
- `ReadyForAssignment`: PM has verified that this document is registered in the repository, but formal assignment has not yet been issued.
- `NotStarted`: PM has formally assigned the Task to Debugger / Tester. Execution has not yet started.

Creating, saving, or committing this document does not independently authorize execution.

PM must verify registration before changing the Task status to `ReadyForAssignment`.

PM must formally issue the assignment before changing the Task status to `NotStarted` and authorizing execution.

## 2. Objective

Perform objective verification of the README.md Draft created under TASK-02.

Verify Markdown structure and formatting, relative link resolution, repository structure descriptions, documented Workflow stages and their ordering, and per-Task PM completion approval gates.

Evaluate Plan Acceptance Criteria AC-01 through AC-10 within the objective verification boundaries defined in this assignment.

Provide reproducible verification evidence and explicitly identify failed, inconclusive, and unverified conditions.

This Task must not take over the semantic and policy review responsibility assigned to TASK-03.

## 3. Background and Context

### 3.1 Approved Plan and Previous Tasks

The following work has been completed and approved by PM:

- Plan `PLAN-20261211-001`, Revision 0.3: Approved.
- TASK-01 Repository and Documentation Investigation: Completed / Approved.
- TASK-02 README Draft Creation: Completed / Approved.
- TASK-03 README Independent Review: Completed / Approved.

TASK-03's review result was:

| Item | Result |
|---|---|
| Review Result | Pass |
| Actual Findings | 0 |
| Optional Improvement Suggestions | 2 |
| AC-01 through AC-10 | Pass |
| Review Date | 2026-12-11 (JST) |

The two Optional Improvement Suggestions are not mandatory corrections and are not established defects.

TASK-04 must perform its own objective verification. TASK-03's approval does not establish that Markdown, links, repository structure, or other mechanically verifiable conditions have passed.

### 3.2 Verification Target

The README Draft target is fixed as follows:

| Item | Value |
|---|---|
| Repository | AsahiAGM/LocalLlmCodingAgent |
| Branch | master |
| File | README.md |
| Full Commit SHA | `56fcafae840e5aed63dd03c499ff591e0ccd3775` |

This is the exact immutable snapshot created under TASK-02 and reviewed under TASK-03.

TASK-04 must use this same full Commit SHA.

A later README commit, an uncommitted Working Tree version, or a locally modified copy must not be substituted.

### 3.3 Applicable PM Decisions

The following decisions remain applicable:

- **CI-01:** Contents of documents with Undetermined approval status may be described with clear attribution, but must not be represented as approved project policy.
- **CI-02:** The current `DevelopmentProtocol.md` approval status remains Undetermined.
- **CI-03:** The Task Definition metadata discrepancy is a record-management issue. The later PM-verified formal assignment is the authorization record for the previously completed Tasks.
- **PM-TD-16:** Common Finding Severity Criteria apply to actual defects identified during verification.
- **PM-TD-17:** TASK-04 is read-only and must record repository state at verification start and end.

## 4. Scope

### 4.1 In Scope

- Confirm the exact target Commit SHA.
- Verify Markdown structure and formatting.
- Verify relative link resolution against the target repository snapshot.
- Verify existence of referenced files and paths.
- Compare README repository structure descriptions with the target snapshot.
- Verify required Workflow stages and their ordering.
- Verify the presence of per-Task PM completion approval gates.
- Evaluate Plan Acceptance Criteria AC-01 through AC-10 within the boundaries in Section 8.
- Record reproducible verification evidence.
- Record initial and final repository state under PM-TD-17.
- Identify failed, inconclusive, and unresolved checks.
- Submit the Verification Report and supporting evidence directly to PM.

### 4.2 Out of Scope

- Rewriting or correcting README.md.
- Modifying any repository file.
- Modifying branches, commits, tags, or Git history.
- Repeating TASK-03 semantic or policy review.
- Making independent project-policy judgments.
- Treating syntactic correctness as proof of factual correctness.
- Treating link existence as proof that a referenced document is authoritative or approved.
- Creating or committing verification reports.
- Performing application build or runtime tests.
- Expanding the verification scope without PM approval.

## 5. References

| Reference | Relevance |
|---|---|
| Approved Plan `PLAN-20261211-001`, Revision 0.3 | Defines the README objective, scope, and Plan Acceptance Criteria. |
| `docs/work/tasks/TASK-04_Assignment.md`, Revision 1.0 | Registered TASK-04 definition and its twelve acceptance criteria. |
| This Formal Assignment | Defines the execution scope, constraints, evidence, and reporting requirements. |
| TASK-02 Completion Report | Confirms README creation and the designated target Commit SHA. |
| TASK-03 Review Report | Provides the independent content-review result and semantic-review boundary. |
| TASK-03 Review Report Supplement | Confirms Review Date: 2026-12-11 (JST). |
| TASK-03 PM Completion Approval | Confirms TASK-03 completion and approval. |
| `README.md` at `56fcafae840e5aed63dd03c499ff591e0ccd3775` | Exact verification target. |
| `docs/templates/TaskAssignment.md` | Defines the required Formal Assignment structure. |
| `docs/templates/TestReport.md` | Defines the required Verification Report structure. |
| `docs/templates/README.md` | Defines template usage and storage conventions. |
| `docs/agents/AgentBaseContract.md` | Defines common agent authority, evidence, and execution restrictions. |
| `docs/agents/DebuggerTester.md` | Defines Debugger / Tester responsibilities and reporting requirements. |
| `docs/agents/PM.md` | Defines PM assignment, status management, and completion approval responsibilities. |
| `docs/architecture/WorkflowSpecification.md` | Provides the documented Workflow and Task lifecycle reference; its current status is Draft. |
| `docs/architecture/RequestPlanTaskModel.md` | Provides the Request, Plan, and Task model; its current status is Draft. |
| PM decisions CI-01, CI-02, CI-03 | Define applicable interpretations from TASK-01. |
| PM-TD-16 | Common Finding Severity Criteria. |
| PM-TD-17 | Read-only verification evidence requirements. |

A Draft or Undetermined document may be used as a reference for the specific verification context established by PM. It must not be independently elevated to Approved policy.

## 6. Constraints and Restrictions

1. Verify only the exact README commit identified in Section 3.2.
2. Do not substitute a later README version or an uncommitted Working Tree version.
3. Do not modify README.md or any other repository file.
4. Do not modify branches, commits, tags, or Git history.
5. Do not repeat or replace TASK-03's semantic and policy review.
6. Do not independently approve project policies or document approval statuses.
7. Do not treat valid Markdown or links as proof of content correctness.
8. Do not report failed, inconclusive, or unexecuted checks as Pass.
9. Do not claim local Working Tree status without observable evidence.
10. Do not create additional repository files for reports or verification evidence.
11. Do not begin TASK-05.
12. If a scope change is necessary, stop and request PM approval before proceeding.
13. If a required condition cannot be verified, report it as Unverified or Not Verified and explain the limitation.
14. Follow the applicable Test and Verification Report template.

### 6.1 Finding Severity — PM-TD-16

Apply these criteria to actual defects:

- **Critical:** A serious misrepresentation or misunderstanding of project purpose, authority, process, or another fundamental matter that could cause severe operational problems.
- **Major:** A materially incorrect or omitted fact, requirement, or Workflow element that materially impairs the README objective.
- **Minor:** A limited error or ambiguity without major impact on README use.
- **Informational:** An observation or supplement that does not require correction.

If severity is ambiguous, explain the rationale and supporting evidence.

Optional improvements must be separated from actual defects and must not receive defect severity.

### 6.2 Read-only Evidence — PM-TD-17

TASK-04 is strictly read-only.

Record repository status at both the beginning and end of verification:

- Target Commit SHA.
- Repository and branch.
- Initial Working Tree status.
- Final Working Tree status.
- Whether differences exist between the initial and final observations.
- Differences and causes, if any.
- Whether any repository modifications occurred during verification.

Distinguish pre-existing changes from changes observed or caused during verification.

If local Working Tree status is unavailable, report that limitation explicitly. Do not substitute GitHub commit state for local Working Tree evidence.

## 7. Required Activities

The Debugger / Tester must perform the following activities in sequence where applicable.

1. Confirm access to the designated repository and branch.
2. Record the initial repository and Working Tree state.
3. Confirm that the target README Commit SHA is exactly `56fcafae840e5aed63dd03c499ff591e0ccd3775`.
4. Confirm that the target SHA matches the TASK-02 Completion Report and TASK-03 review target.
5. Inspect the README at the designated immutable commit.
6. Verify Markdown structure and formatting.
7. Extract and verify relative links against the target repository snapshot.
8. Compare the README's repository structure description with the actual target snapshot.
9. Verify the presence and ordering of the required Workflow stages.
10. Verify the presence of per-Task PM completion approval gates.
11. Evaluate Plan AC-01 through AC-10 within the boundaries specified in Section 8.
12. Evaluate TASK-04 AC-01 through AC-12.
13. Record reproducible verification evidence and all inconclusive or failed checks.
14. Record the final repository and Working Tree state.
15. Confirm whether any repository modifications occurred.
16. Prepare the Verification Report using `docs/templates/TestReport.md`.
17. Submit the Verification Report and supporting evidence directly to PM.

Do not make corrective changes to README.md or other repository files.

## 8. Acceptance Criteria

### 8.1 TASK-04 Acceptance Criteria

The following criteria reproduce TASK-04 Task Definition Revision 1.0.

| ID | Acceptance Criterion | Verification Method | Mandatory |
|---|---|---|---|
| AC-01 | Verification target is identified by the exact full TASK-02 Commit SHA. | Compare report target metadata with TASK-02 Completion Report and target commit. | Yes |
| AC-02 | Verification target is identical to the TASK-03 review target. | Compare the full 40-character SHA with TASK-03 target metadata. | Yes |
| AC-03 | Markdown structure and formatting are checked. | Inspect Markdown structure and use an appropriate Markdown parser or linter where available. Record the method and result. | Yes |
| AC-04 | Relative links are checked against actual repository paths. | Extract relative links and resolve each against the target repository snapshot. | Yes |
| AC-05 | Repository structure descriptions are checked against the target snapshot. | Compare README directory and file descriptions with the repository tree at the target commit. | Yes |
| AC-06 | Workflow stages and per-Task PM approval gates are checked. | Inspect the documented sequence and verify the presence and ordering of required stages and approval gates. | Yes |
| AC-07 | All Plan AC-01 through AC-10 receive an explicit result. | Provide a complete Plan Acceptance Criteria result matrix. | Yes |
| AC-08 | Semantic and policy judgments remain within the TASK-03 boundary. | Compare the verification scope and conclusions with TASK-03's approved review boundary. | Yes |
| AC-09 | Not Verified and Not Applicable results include explanations. | Inspect the Plan AC result matrix and supporting explanations. | Yes |
| AC-10 | Failed or inconclusive checks are not reported as passed. | Cross-check reported results against execution evidence and test records. | Yes |
| AC-11 | Results are supported by reproducible evidence. | Inspect commands, procedures, outputs, references, and reproduction instructions. | Yes |
| AC-12 | No repository files are modified during verification. | Compare initial and final repository state and report any observed differences and causes. | Yes |

For every criterion, report one of:

- Pass
- Fail
- Partial
- Not Verified
- Not Applicable

Explain every result other than Pass.

### 8.2 Plan Acceptance Criteria Evaluation

Provide an explicit result for every Plan Acceptance Criterion AC-01 through AC-10.

| Plan Criterion | TASK-04 Evaluation Boundary |
|---|---|
| AC-01: Project purpose accurately explained | Refer to TASK-03 for semantic accuracy; verify relevant section presence only. |
| AC-02: Actual repository structure matches | Objectively compare README descriptions with the designated repository snapshot. |
| AC-03: Workflow stages and PM approval gates explained | Verify presence and ordering; do not independently judge policy interpretation. |
| AC-04: Appropriate key-document references | Verify paths and link resolution; refer to TASK-03 for suitability and status interpretation. |
| AC-05: Draft/Approved correctly distinguished | Refer to TASK-03 for status interpretation; verify labels where applicable. |
| AC-06: Unimplemented features not misrepresented | Refer to TASK-03 for factual and semantic judgment. |
| AC-07: No excessive responsibility duplication | Refer to TASK-03. |
| AC-08: Concise overview and navigation | Verify section presence and basic navigation; overall adequacy belongs to TASK-03. |
| AC-09: No changes outside README | Verify available repository change evidence and scope. |
| AC-10: Relative links are valid | Objectively verify link resolution against the target snapshot. |

For semantic, factual, or policy judgments:

- Refer to TASK-03 where appropriate.
- If TASK-03 has not established the required judgment, report Not Verified.
- Use Not Applicable only when the criterion is genuinely outside the applicable verification scope and explain why.
- Do not declare project purpose, principles, policy interpretation, or content adequacy passed merely because Markdown structure or links are valid.

Distinguish objective verification results from TASK-03 references.

## 9. Expected Deliverables

Submit all deliverables directly to PM in the corresponding conversation.

### 9.1 Verification Report

Prepare one complete Test and Verification Report using `docs/templates/TestReport.md`.

The report must include:

- Report ID.
- Task ID and authoring role.
- Receiving role.
- Report status.
- Creation and last-updated dates.
- Task Assignment reference.
- Implementation Report reference or Not Applicable explanation.
- Exact target Commit SHA and branch.
- Verification scope.
- Verification objectives.
- Test environment and preconditions.
- Verification strategy.
- Actual test and verification results.
- Execution evidence.
- Plan AC-01 through AC-10 result matrix.
- TASK-04 AC-01 through AC-12 result matrix.
- Defects and anomalies.
- Test coverage and limitations.
- Overall verification conclusion.
- Required handoff information.

The report must distinguish executed checks from inspections or checks that were not executed.

### 9.2 Supporting Verification Evidence

Provide relevant:

- Executed commands or inspection procedures.
- Relevant input and preconditions.
- Actual output and exit codes where applicable.
- Link-check results, including unresolved targets.
- Repository path comparison evidence.
- Workflow verification evidence.
- Initial and final repository status evidence.
- Failed, blocked, or inconclusive checks.
- Reproduction instructions where appropriate.

### 9.3 Submission Location

Submit the report and evidence directly to PM in the corresponding conversation.

Do not create or commit additional repository files for the report or evidence.

## 10. Reporting Requirements

- **Required Report Template:** `docs/templates/TestReport.md`
- **Report Recipient:** PM
- **Required Evidence:** Exact target commit, Markdown verification results, relative-link results, repository structure comparison, Workflow checks, Plan AC result matrix, TASK-04 AC result matrix, and read-only state observations.
- **Required Commit Information:** Yes — full 40-character target Commit SHA.
- **Required Handoff Information:** Overall verification result, unresolved issues, evidence limitations, failed or inconclusive checks, and whether PM decisions are required.

The report must use the template's defined result terminology.

A check that was not executed must not be reported as Passed.

## 11. Dependencies and Blocking Conditions

### 11.1 Dependencies

- TASK-02 must be Completed / Approved by PM. Satisfied.
- TASK-03 must be Completed / Approved by PM before TASK-04 formal assignment. Satisfied.
- TASK-03 and TASK-04 must use the same full 40-character TASK-02 Commit SHA. Required target: `56fcafae840e5aed63dd03c499ff591e0ccd3775`.
- TASK-05 requires TASK-03 and TASK-04 completion and PM approval.

### 11.2 Blocking Conditions

Stop and report to PM if:

- The designated repository or target commit cannot be accessed.
- The target SHA differs from the TASK-02 Completion Report.
- The target SHA differs from the TASK-03 review target.
- The README at the target commit cannot be distinguished from another version.
- Required repository evidence is unavailable to the extent that reliable verification is impossible.
- The verification environment cannot safely satisfy the read-only constraint.
- Local Working Tree state is unavailable and the required evidence cannot otherwise be obtained; report the limitation and request PM disposition.
- An unexpected repository modification or other read-only constraint violation is observed.
- A material ambiguity requires PM interpretation.
- Verification would require a scope expansion or repository modification.

Do not silently substitute another target or broaden the verification scope.

## 12. Completion Conditions

Before submitting the report, the Debugger / Tester must confirm:

1. The exact target Commit SHA has been verified.
2. The target SHA matches TASK-02 and TASK-03.
3. All in-scope objective verification activities have been performed.
4. TASK-04 AC-01 through AC-12 have been evaluated.
5. Plan AC-01 through AC-10 have been evaluated within the specified boundaries.
6. Executed checks and unexecuted checks are distinguished.
7. Results are supported by reproducible evidence.
8. Semantic and policy judgments remain within the TASK-03 boundary.
9. Failed, inconclusive, and unresolved checks are disclosed.
10. Initial and final repository status evidence is included.
11. The report follows `docs/templates/TestReport.md`.
12. No repository files have been modified during verification, or any observed discrepancy is explicitly reported.
13. The Verification Report and supporting evidence have been submitted directly to PM.

Submission is a handoff. It does not independently establish Task completion.

TASK-04 is complete only after PM evaluates and explicitly approves its completion submission.

TASK-05 must not begin before PM has approved both TASK-03 and TASK-04.

## 13. Authorization and Approval

- **Assignment Authorized By:** PM
- **Authorization Reference:** PM Formal Assignment — TASK-04 — 2026-12-11
- **Additional Approval Required Before Execution:** Yes
- **Approval Reference:** PM verification of this document's repository registration, transition to `ReadyForAssignment`, and subsequent explicit formal assignment and execution authorization.

At the time this document is generated, its status is `PendingRegistration`.

The PM must verify registration before issuing formal assignment.

No execution is authorized by the creation or commitment of this document alone.

PM must independently evaluate the Verification Report and explicitly approve TASK-04 completion.

## 14. PM Notes

- TASK-02 and TASK-03 have been Completed / Approved by PM.
- The README verification target is fixed at `56fcafae840e5aed63dd03c499ff591e0ccd3775`.
- TASK-03 identified zero actual Findings and two Optional Improvement Suggestions. Neither suggestion is a mandatory correction.
- TASK-04 is an objective verification task, not a second semantic or policy review.
- The Debugger / Tester must not modify README.md or other repository files.
- The current `WorkflowSpecification.md` and `RequestPlanTaskModel.md` are Draft documents. Do not independently treat them as Approved policy.
- PM-TD-16 and PM-TD-17 are binding execution constraints.
- The Formal Assignment must be registered and verified before execution authorization is issued.
- TASK-05 must not begin until PM has approved TASK-04 completion.
- PM retains responsibility for Task completion approval and overall Plan completion evaluation.

---

End of Formal Task Assignment.