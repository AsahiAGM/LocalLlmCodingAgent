# TASK-04 — README Verification

| Field | Value |
|---|---|
| Task ID | TASK-04 |
| Request ID | REQ-20261211-001 |
| Plan ID | PLAN-20261211-001 |
| Source Plan Revision | 0.3 |
| Task Definition Revision | 1.0 |
| Responsible Role | Debugger / Tester |
| Status | PendingRegistration |
| Authorization | Not Assigned — Execution Not Authorized |

## 1. Objective

Verify the README.md Draft against objective structural, repository, link, and workflow criteria.

Provide an independent verification result without taking over the content-review responsibility assigned to TASK-03.

## 2. Scope

### In Scope

- Verify Markdown structure and formatting.
- Verify relative links against the actual repository structure.
- Verify repository structure descriptions against the designated snapshot.
- Verify required workflow stages and per-Task PM approval gates.
- Evaluate Plan Acceptance Criteria AC-01 through AC-10 within the objective boundary in Section 6.
- Record reproducible verification results.
- Identify failed and unresolved checks.

### Out of Scope

- Rewriting README content.
- Performing TASK-03 policy and content review.
- Making independent semantic or policy judgments assigned to TASK-03.
- Modifying repository files or project documentation.
- Replacing the Review Agent's judgment with mechanical checks.

## 3. Verification Target Identification

The Verification Report must identify:

- Repository name.
- Branch name.
- Full 40-character README Draft Commit SHA.
- README file path.
- Verification date.
- Methods and tools used, where applicable.

The target must be the exact Draft Commit SHA recorded in the TASK-02 Draft Creation Report and must match the TASK-03 review target.

An uncommitted Working Tree or different Commit SHA is not an acceptable target.

If the target cannot be confirmed, report a blocker rather than claiming successful verification.

## 4. Objective Verification Responsibilities

Verify objectively testable conditions, including:

- Markdown syntax and structure.
- Relative link resolution.
- Existence of referenced paths in the target snapshot.
- Repository path and directory descriptions.
- Presence and ordering of required workflow stages.
- Presence of per-Task PM approval gates.
- Repository change scope evidence, where applicable.

A syntactically valid statement is not necessarily semantically correct.

## 5. Plan Acceptance Criteria Evaluation

Provide an explicit result for every Plan Acceptance Criterion AC-01 through AC-10.

For objectively verifiable conditions, use `Pass`, `Fail`, or `Not Verified`.

For semantic, factual, or policy judgments:

- Refer to TASK-03 where appropriate.
- If TASK-03 has not established the required judgment, record `Not Verified`.
- Use `Not Applicable` only when the criterion is genuinely outside the applicable verification scope, and explain why.
- Do not declare project purpose, principles, policy interpretation, or content adequacy passed merely because Markdown structure or links are valid.

### Evaluation Boundary

| Plan Criterion | TASK-04 Evaluation Boundary |
|---|---|
| AC-01: Project purpose accurately explained | Refer to TASK-03 for semantic accuracy; verify relevant section presence only. |
| AC-02: Actual repository structure matches | Objectively compare README descriptions with the target snapshot. |
| AC-03: Workflow stages and PM approval gates explained | Verify presence and ordering; do not independently judge policy interpretation. |
| AC-04: Appropriate key-document references | Verify paths and link resolution; refer to TASK-03 for suitability and status interpretation. |
| AC-05: Draft/Approved correctly distinguished | Refer to TASK-03 for status interpretation; verify labels where applicable. |
| AC-06: Unimplemented features not misrepresented | Refer to TASK-03 for factual and semantic judgment. |
| AC-07: No excessive responsibility duplication | Refer to TASK-03. |
| AC-08: Concise overview and navigation | Verify section presence and basic navigation; overall adequacy belongs to TASK-03. |
| AC-09: No changes outside README | Verify repository change evidence and scope. |
| AC-10: Relative links are valid | Objectively verify link resolution against the target snapshot. |

The report must distinguish objective results, TASK-03 references, `Not Verified`, and `Not Applicable`.

## 6. Deliverables

Submit directly to PM in the corresponding conversation.

### 6.1 Verification Report

Include:

- Verification target identification.
- Verification scope and methods.
- Plan AC-01 through AC-10 result matrix.
- Markdown verification results.
- Link verification results.
- Repository structure comparison.
- Workflow verification results.
- TASK-03 references where applicable.
- Explanations for `Not Verified` and `Not Applicable`.
- Unresolved issues.

### 6.2 Verification Evidence

Include relevant:

- Command output or inspection results.
- Failed checks.
- Reproduction instructions where appropriate.

Neither deliverable may be created or stored as an additional repository file.

## 7. Dependencies

- TASK-02 must be completed and approved by PM.
- TASK-03 is logically independent of TASK-04.
- TASK-05 requires TASK-03 and TASK-04 completion and PM approval.
- TASK-03 and TASK-04 must use the same full 40-character TASK-02 Commit SHA.

## 8. Acceptance Criteria

- AC-01: Verification target is identified by the exact full TASK-02 Commit SHA.
- AC-02: Verification target is identical to the TASK-03 review target.
- AC-03: Markdown structure and formatting are checked.
- AC-04: Relative links are checked against actual repository paths.
- AC-05: Repository structure descriptions are checked against the target snapshot.
- AC-06: Workflow stages and per-Task PM approval gates are checked.
- AC-07: All Plan AC-01 through AC-10 receive an explicit result.
- AC-08: Semantic and policy judgments remain within the TASK-03 boundary.
- AC-09: `Not Verified` and `Not Applicable` results include explanations.
- AC-10: Failed or inconclusive checks are not reported as passed.
- AC-11: Results are supported by reproducible evidence.
- AC-12: No repository files are modified during verification.

## 9. Constraints

- Do not modify README.md or other repository files.
- A successful Markdown check does not prove content correctness.
- Do not independently claim that project purpose, principles, policy interpretation, or content adequacy have passed.
- Do not treat TASK-03 content review as a substitute for objective verification.
- Use the exact committed Draft snapshot from TASK-02.
- No application build or runtime test is required unless an unexpected technical dependency makes one necessary and PM approves a scope change.

## 10. Read-only Verification — PM-TD-17

TASK-04 is read-only.

Record repository status at both the beginning and end of verification:

- Target Commit SHA.
- Initial Working Tree status.
- Final Working Tree status.
- Whether differences exist.
- Differences and causes, if any.

Distinguish pre-existing changes from changes caused during verification. Do not modify repository files, branches, commits, or the Working Tree.

## 11. Risks and Open Issues

Record:

- Content criteria that require human judgment.
- Valid links that point to non-authoritative or unapproved documents.
- Repository changes after the target snapshot.
- TASK-03 findings that cannot be evaluated through objective verification.

## 12. Completion Evidence

- Verification Report.
- Full 40-character verified Commit SHA.
- Confirmation that the SHA matches TASK-03.
- Plan AC-01 through AC-10 result matrix.
- Relevant verification output and evidence.
- TASK-03 references where applicable.
- Initial and final repository status evidence.

## 13. Approval Gate

TASK-04 is complete only after PM evaluates and explicitly approves its completion submission. TASK-05 must not begin before PM approval of both TASK-03 and TASK-04.

## 14. Formal Authorization

- Task Definition: Finalized by PM.
- Task Registration: Pending.
- Formal Task Assignment: Pending.
- Execution Authorization: Not Issued.

No execution may begin until registration and formal assignment have been completed.