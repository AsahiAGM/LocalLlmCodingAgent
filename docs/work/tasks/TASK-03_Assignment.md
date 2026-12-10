# TASK-03 — Independent Review

| Field | Value |
|---|---|
| Task ID | TASK-03 |
| Request ID | REQ-20261211-001 |
| Plan ID | PLAN-20261211-001 |
| Source Plan Revision | 0.3 |
| Task Definition Revision | 1.0 |
| Responsible Role | Review Agent |
| Status | PendingRegistration |
| Authorization | Not Assigned — Execution Not Authorized |

## 1. Objective

Conduct an independent, content-oriented review of the README.md Draft.

Evaluate whether it accurately represents the project's purpose, principles, current status, documentation responsibilities, and development workflow.

Identify actual defects separately from optional improvement suggestions.

## 2. Scope

### In Scope

- Review the README Draft against Plan Revision 0.3.
- Check consistency with relevant authoritative project documentation.
- Evaluate distinction between project goals and current implementation status.
- Evaluate descriptions of role responsibilities and approval authority.
- Identify duplication or contradiction with existing documentation responsibilities.
- Identify misleading, ambiguous, unsupported, or incomplete statements.
- Evaluate suitability as a project entry point.
- Record supporting source references for every actual Finding.

### Out of Scope

- Markdown or link validation.
- Repository-wide structural verification.
- Modifying README.md or other repository files.
- Performing TASK-04 verification.

## 3. Review Target Identification

The Review Report must identify:

- Repository name.
- Branch name.
- Full 40-character README Draft Commit SHA.
- README file path.
- Relevant source-document Commit SHA, if different.
- Review date.

The target must be the exact Draft Commit SHA recorded in the TASK-02 Draft Creation Report.

Do not review an uncommitted Working Tree or a different README snapshot.

## 4. Finding Source Reference Requirements

Every actual content-review Finding must include, where applicable:

1. Finding ID.
2. Severity.
3. Affected README section or statement.
4. Authoritative source document.
5. Relevant source section, heading, or identifiable location.
6. Relevant source statement or requirement.
7. Explanation of the inconsistency, unsupported claim, ambiguity, or omission.
8. Recommended correction.

If an authoritative source cannot be identified, state that limitation. Do not invent a source or represent an unsupported interpretation as an established policy defect.

## 5. Finding Classification

### 5.1 Actual Findings

Actual Findings are evidence-supported issues, including:

- Factual inaccuracies.
- Contradictions with authoritative project documentation.
- Incorrect descriptions of responsibilities or approval authority.
- Unsupported claims.
- Material ambiguity.
- Missing information necessary to avoid misleading readers.

Each actual Finding must include severity and supporting evidence.

### 5.2 Optional Improvement Suggestions

Suggestions to improve clarity, readability, navigation, or presentation where no factual or policy defect has been established.

They must:

- Be explicitly identified as suggestions.
- Not receive defect severity as though they were confirmed defects.
- Not be presented as mandatory corrections.
- Include a recommendation and rationale where useful.

Do not convert stylistic preferences into mandatory corrections without a supporting requirement.

## 6. Severity Classification — PM-TD-16

Apply the following common PM criteria to actual Findings:

- **Critical:** A serious misrepresentation or misunderstanding of project purpose, authority, process, or another fundamental matter that could cause severe operational problems.
- **Major:** A materially incorrect or omitted fact, requirement, or Workflow element that materially impairs the README objective.
- **Minor:** An error or ambiguity with limited impact on README use.
- **Informational:** An observation or supplement that does not require correction.

Assign severity to actual Findings only. Optional suggestions receive no defect severity.

If classification is ambiguous, provide the rationale and supporting evidence.

## 7. Deliverable

Submit a **Review Report** directly to PM in the corresponding conversation.

It must include:

- Review target identification.
- Review scope and criteria.
- Actual Findings and severity.
- Supporting source references.
- Affected README sections.
- Recommended corrections.
- Optional Improvement Suggestions, separately listed.
- Unresolved issues.
- Overall review result.

Do not create or store the Review Report as an additional repository file.

## 8. Dependencies

- TASK-02 must be completed and approved by PM.
- TASK-03 and TASK-04 are logically independent after TASK-02.
- The initial trial executes them sequentially.
- TASK-05 requires both TASK-03 and TASK-04 to be completed and approved by PM.

## 9. Acceptance Criteria

- AC-01: Exact review target is identified by the full 40-character TASK-02 Commit SHA.
- AC-02: Content review is performed independently of TASK-04 verification results.
- AC-03: Every actual Finding has identifiable supporting evidence.
- AC-04: Source documents and relevant locations are recorded where applicable.
- AC-05: Findings distinguish factual errors, policy inconsistencies, ambiguity, unsupported claims, and incomplete statements.
- AC-06: Optional Improvement Suggestions are separated from actual defects.
- AC-07: Optional suggestions are not presented as mandatory corrections.
- AC-08: Severity is assigned consistently to actual Findings under PM-TD-16.
- AC-09: Findings include actionable recommendations where appropriate.
- AC-10: The report identifies unresolved issues and the overall review result.

## 10. Constraints

- Do not modify README.md or other repository files.
- Approved project documentation is authoritative for relevant policy and responsibility claims.
- Draft documents must not be treated as approved policy.
- Do not represent content review as structural or mechanical verification.
- Use the exact committed Draft snapshot from TASK-02.

## 11. Risks and Open Issues

Record:

- Documentation that does not fully define the intended meaning of a statement.
- Findings requiring PM interpretation.
- Inability to access or confirm the target Commit SHA.
- Suggestions outside the approved README scope.

## 12. Read-only Verification — PM-TD-17

TASK-03 is read-only.

Do not modify repository files, branches, commits, or the Working Tree. Record any observed discrepancy or unexpected repository change in the Review Report and distinguish pre-existing state from any activity attributable to the review.

## 13. Completion Evidence

- Review Report.
- Full 40-character reviewed Commit SHA.
- Actual Finding list with severity and source references.
- Separate optional improvement suggestion list.
- Overall review result.

## 14. Approval Gate

TASK-03 is complete only after PM evaluates and explicitly approves the Review Report. TASK-05 must not begin before PM approval of both TASK-03 and TASK-04.

## 15. Formal Authorization

- Task Definition: Finalized by PM.
- Task Registration: Pending.
- Formal Task Assignment: Pending.
- Execution Authorization: Not Issued.

No execution may begin until registration and formal assignment have been completed.