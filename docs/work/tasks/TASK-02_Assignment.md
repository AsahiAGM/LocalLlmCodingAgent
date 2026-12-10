# TASK-02 — README Draft Creation

| Field | Value |
|---|---|
| Task ID | TASK-02 |
| Request ID | REQ-20261211-001 |
| Plan ID | PLAN-20261211-001 |
| Source Plan Revision | 0.3 |
| Task Definition Revision | 1.0 |
| Responsible Role | DD/PD |
| Status | PendingRegistration |
| Authorization | Not Assigned — Execution Not Authorized |

## 1. Objective

Create the initial root `README.md` content using TASK-01 investigation results and the approved structure in Plan Revision 0.3.

The target is the existing empty root `README.md`. Do not create a second README file.

The Draft must be committed before TASK-02 can be submitted as complete.

## 2. Scope

### In Scope

Create README content using these sections:

1. Project Overview
2. Core Principles
3. Project Status
4. Repository Structure
5. Development Workflow
6. Documentation

Also:

- Reflect the actual investigated repository structure.
- Distinguish project objectives from implemented functionality.
- Link to verified key documentation.
- Explain the workflow without implying planned automation is implemented.
- Commit the README Draft and record its full 40-character Commit SHA.

### Out of Scope

- Editing files other than the root `README.md`.
- Modifying project specifications or architecture.
- Adding documentation or templates.
- Changing the approved README section structure without PM authorization.

## 3. Verified Documentation Requirement

README references and status descriptions may only use documents whose existence, location, and relevant status were verified in TASK-01.

- Use only repository artifacts confirmed to exist in TASK-01.
- Use only verified paths for relative links.
- Use only status descriptions supported by TASK-01 evidence.
- Do not present `Unknown` or `Undetermined` documents as Approved.
- Do not present unverified documents as established repository artifacts.
- Do not create links based on assumed paths.
- Omit unsupported references or status claims.
- Record material uncertainty in the Draft Creation Report.

If material uncertainty prevents accurate README preparation, report it to PM rather than inventing an artifact or approval status.

## 4. Deliverables

Submit directly to PM in the corresponding conversation.

### 4.1 README.md Draft

- Updated content in the existing root `README.md`.
- A committed Draft snapshot.

### 4.2 Draft Creation Report

Include:

- Changes made.
- Information sources.
- TASK-01 evidence used.
- Documentation references and verified statuses.
- Repository branch.
- Full 40-character Draft Commit SHA.
- Unresolved information or assumptions.
- Confirmation that no other repository files were intentionally modified.

The report must not be stored as an additional repository file.

## 5. Commit Requirement

- Commit the README Draft.
- Record the full 40-character Commit SHA and branch.
- Confirm that the commit contains the intended README Draft.
- Do not include unrelated repository changes.
- An uncommitted Working Tree is not an acceptable review or verification target.
- If the required commit cannot be produced, do not submit TASK-02 as complete. Report the blocker to PM and await instruction.

## 6. Dependencies

- TASK-01 must be completed and approved by PM.
- TASK-03 and TASK-04 may begin only after PM approves TASK-02 completion.
- TASK-03 and TASK-04 must use the exact Draft Commit SHA recorded in the Draft Creation Report.

## 7. Acceptance Criteria

- AC-01: README explains the project purpose accurately.
- AC-02: Repository structure reflects the actual investigated structure.
- AC-03: Main workflow stages, including per-Task PM completion approval, are explained.
- AC-04: Documentation references are limited to verified repository artifacts.
- AC-05: Status descriptions are supported by TASK-01 evidence.
- AC-06: Unimplemented functionality is not represented as implemented.
- AC-07: README does not unnecessarily duplicate existing documentation responsibilities.
- AC-08: README provides a concise project overview and navigation.
- AC-09: No repository files other than `README.md` are modified by this Task.
- AC-10: Relative links use verified repository paths.
- AC-11: README Draft is committed and its full 40-character Commit SHA is recorded.

## 8. Constraints

- Plan Revision 0.3 is authoritative for README structure and scope.
- Existing approved documentation takes precedence over assumptions.
- Identify Draft documentation as Draft where status is relevant.
- Do not imply the entire workflow is automated.
- Do not modify other repository files to accommodate README content or links.
- Do not create links to unverified paths.
- Do not use unverified document status descriptions.
- Do not submit TASK-02 as complete without the committed Draft snapshot.

## 9. Risks and Open Issues

Record and report:

- Documentation status changes after TASK-01.
- Repository changes invalidating investigated paths.
- Concision-related omissions.
- Commit blockers caused by unrelated changes or technical conditions.

Material discrepancies with TASK-01 evidence must be reported to PM.

## 10. Completion Evidence

- README.md Draft.
- Draft Creation Report.
- Full 40-character Draft Commit SHA.
- Repository branch and commit identification.
- Evidence that the commit contains the intended README Draft.
- Repository status or change evidence showing modification scope.

## 11. Submission and Repository Policy

Only the root `README.md` may be modified by this Task. Reports and evidence must be submitted directly to PM and must not be added to the repository.

## 12. Approval Gate

TASK-02 is complete only after PM evaluates and explicitly approves its completion submission. TASK-03 and TASK-04 must not begin before that approval.

## 13. Formal Authorization

- Task Definition: Finalized by PM.
- Task Registration: Pending.
- Formal Task Assignment: Pending.
- Execution Authorization: Not Issued.

No execution may begin until registration and formal assignment have been completed.