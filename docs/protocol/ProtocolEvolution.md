# Protocol Evolution — LocalLlmCodingAgent

**Status:** Approved 
**Document Type:** Protocol Change Governance  
**Location:** `docs/protocol/ProtocolEvolution.md`  
**Protocol Version:** Proposed — `0.1.0`

## 1. Purpose

This document defines the procedure for proposing, evaluating, approving, applying, and verifying changes to the Development Protocol and related AI operating rules.

Its purpose is to ensure that protocol improvements are:

- Based on identifiable operational problems.
- Supported by relevant evidence.
- Evaluated for their expected impact.
- Consistent with authoritative project documents.
- Approved by the appropriate authority.
- Applied within a clearly defined scope.
- Traceable through project records.

AI agents may analyze and propose protocol changes but must not independently approve or activate them.

## 2. Scope

### 2.1 Applicable Protocol Documents

This procedure applies to:

- `docs/protocol/DevelopmentProtocol.md`
- `docs/protocol/AIInteractionProtocol.md`
- `docs/protocol/ProtocolEvolution.md`

It also applies to changes in AI operating instructions when those changes materially alter protocol-defined behavior.

### 2.2 Related Governing Documents

Changes to the following documents may be related to Protocol Evolution but remain subject to their own authority and approval rules:

- `docs/ProjectCharter.md`
- `docs/DocumentationGovernance.md`
- `docs/agents/AgentBaseContract.md`
- Role-specific Agent Contracts.
- `docs/architecture/WorkflowSpecification.md`

A Protocol change must not silently override any of these documents.

If a proposed change affects project-wide policy, agent authority, security, architecture, or documentation governance, the relevant approval requirements must also be satisfied.

### 2.3 Out of Scope

This document does not independently define:

- Application feature development.
- Ordinary bug fixes.
- Routine documentation corrections.
- Runtime implementation details.
- Automatic protocol modification by AI.
- Permission to bypass user approval.

Those activities remain governed by their applicable project procedures.

## 3. Protocol Change Principles

### 3.1 Evidence-Based Changes

A proposed protocol change should be based on an identifiable problem.

Possible evidence includes:

- Repeated task failures.
- Ambiguous instructions.
- Conflicting agent responsibilities.
- Missing or inconsistent reports.
- Repeated documentation errors.
- Verification gaps.
- Unnecessary execution overhead.
- Workflow deadlocks or invalid transitions.
- Confirmed discrepancies between protocol and actual operations.

An agent must distinguish observed facts from hypotheses and subjective assessments.

### 3.2 Minimal Necessary Change

A proposal should make the smallest change sufficient to address the identified problem.

Unrelated restructuring, broad rewrites, and unnecessary abstraction should be avoided.

### 3.3 No Self-Authorization

AI agents may prepare and review proposals within their assigned responsibilities.

Only the user may provide final approval for changes to governing Protocol rules unless an explicitly approved project policy defines another authority for a narrower class of changes.

No AI agent may treat its own proposal, review, or implementation as approval.

### 3.4 Consistency Across Documents

A proposed change must identify affected documents and evaluate possible conflicts.

A change to one Protocol document must not create contradictory instructions in another Protocol document or in an authoritative Agent Contract.

### 3.5 Separation of Proposal and Application

A proposal is not an active rule.

A proposed change becomes authoritative only after the required approval and document update procedures have been completed.

## 4. Protocol Change Proposal

### 4.1 Required Change Information

Each formal Protocol change proposal must contain the following information.

| Field | Description |
|---|---|
| Change ID | Unique identifier for the proposal |
| Current Protocol Version | Current approved Protocol Suite version |
| Proposed Version | Candidate version for the proposed change |
| Change Reason | Reason the change is being considered |
| Problem Description | Description of the observed problem |
| Supporting Evidence | Relevant task records, reports, examples, or other evidence |
| Proposed Change | Exact intended rule or document changes |
| Expected Impact | Expected benefits and potential negative effects |
| Affected Documents | Documents requiring modification or consistency review |
| Compatibility Impact | Whether existing tasks, prompts, or procedures are affected |
| Approval Status | Current proposal approval state |
| Verification Plan | How the applied change will be evaluated |
| Effective Scope | Tasks, agents, and period to which the change will apply |
| Related Records | Related Task IDs, decision records, and reports |

The formal template should be defined under `docs/templates/` when the template system is established.

Until then, the temporary documentation procedure defined by Documentation Governance applies.

### 4.2 Change Identification

Each proposal must have a unique Change ID.

The identifier should remain stable throughout proposal review, approval, application, and verification.

A rejected or withdrawn proposal must not have its identifier reused for an unrelated change.

### 4.3 Problem Description

The problem description must identify:

- The affected process or rule.
- The observed behavior.
- The expected behavior.
- The difference between expected and actual behavior.
- The scope and frequency of the problem where known.
- The evidence supporting the finding.
- Relevant uncertainty or alternative explanations.

A proposal must not present an unverified assumption as an established operational defect.

### 4.4 Proposed Change

The proposal must specify the intended change sufficiently for the responsible agent to apply it without inventing additional policy.

Where practical, it should identify:

- Target document.
- Target section.
- Existing rule.
- Proposed replacement or addition.
- Required dependent-document updates.
- Rules that must remain unchanged.

## 5. Protocol Version Management

### 5.1 Protocol Suite Version

The Protocol Version identifies the approved state of the protocol document set as a whole.

It applies to:

- Development Protocol.
- AI Interaction Protocol.
- Protocol Evolution.

Individual document revisions may be tracked through Git, but they must not independently establish conflicting Protocol Suite versions.

### 5.2 Version Format

Protocol versions use the following format:

`MAJOR.MINOR.PATCH`

The format follows the general principles of semantic versioning.

- **MAJOR:** A change that materially alters existing protocol behavior, compatibility, or fundamental operating rules.
- **MINOR:** A backward-compatible addition or extension to existing protocol rules.
- **PATCH:** A correction or clarification that does not materially change intended protocol behavior.

The assigned version must reflect the actual impact of the change, not merely the number of edited files or lines.

### 5.3 Proposed Version

A candidate Proposed Version must be assigned when a formal change proposal is created.

This version is provisional and does not represent an approved protocol state.

The candidate may be revised during review when:

- The change scope expands or contracts.
- Additional affected documents are identified.
- Compatibility impact is reassessed.
- The proposed change is divided into separate changes.

### 5.4 Version Confirmation

The Proposed Version becomes the formal Protocol Version only after:

1. The proposal has received the required approval.
2. The approved document changes have been applied.
3. The affected documents have been checked for consistency.
4. Required verification has been completed or explicitly recorded as pending under an approved transition arrangement.
5. The resulting Protocol Version has been recorded.

A proposal that is rejected or withdrawn must not advance the formal Protocol Version.

### 5.5 Concurrent Proposals

PM must coordinate version candidates when multiple proposals are under review.

Two proposals must not independently assume the same next formal version without coordination.

If proposals are combined, divided, or reordered, their candidate versions must be reassessed before approval.

### 5.6 Initial Version

The initial formal Protocol Suite version is proposed as `0.1.0`.

It becomes authoritative only when the initial Protocol documents have been reviewed and approved by the user.

Until then, `0.1.0` remains a candidate version.

## 6. Review and Approval

### 6.1 Proposal Review

Before approval, a proposal must be evaluated for:

- Problem validity.
- Evidence quality.
- Clarity of the proposed rule.
- Expected benefit.
- Potential negative effects.
- Compatibility with existing protocols.
- Impact on Agent Contracts.
- Impact on Workflow Specification.
- Impact on prompts and templates.
- Implementation and maintenance cost.
- Required migration or transition work.

The review scope must be recorded.

### 6.2 Required Approval

Changes affecting governing Protocol rules require explicit user approval.

AI agents may recommend approval or rejection, but their recommendations do not constitute authorization.

Changes that also affect other authoritative documents must satisfy the applicable approval requirements for those documents.

### 6.3 Approval Status

The following conceptual approval statuses may be used:

| Status | Meaning |
|---|---|
| Proposed | A change has been identified but has not yet been prepared as a complete proposal |
| Draft | A proposal is being prepared |
| Under Review | The proposal is being evaluated |
| Approved | The user has approved the proposed change |
| Rejected | The proposal has been rejected |
| Withdrawn | The proposal has been withdrawn before application |

These statuses describe proposal approval, not document operational status.

The official document lifecycle and status conventions remain governed by Documentation Governance.

### 6.4 Rejection

When a proposal is rejected:

- The proposed rule must not be applied.
- The reason for rejection should be recorded.
- The formal Protocol Version must remain unchanged.
- Any related implementation or documentation work must be evaluated for cancellation, revision, or separation.

A rejected proposal may be revised and resubmitted as a new proposal or a formally linked revision according to the project's recordkeeping conventions.

### 6.5 Approval Scope

Approval applies only to the proposal and scope explicitly accepted by the user.

Material changes made after approval require renewed approval.

An agent must not interpret approval of one document change as approval of unrelated changes included in the same implementation work.

## 7. Application and Effective Scope

### 7.1 General Rule

An approved Protocol change must be applied to the authoritative documents before it is treated as an active rule.

The responsible agent must preserve the approved meaning and must not introduce unapproved policy changes during document editing.

### 7.2 Default Effective Scope

Unless otherwise specified, an approved change applies to tasks started after the change becomes effective.

Tasks already in progress should normally continue under the Protocol version applicable when they started.

This default reduces ambiguity caused by changing operating rules during active work.

### 7.3 Immediate Application

A change may require immediate application when it addresses:

- A security or permission issue.
- A materially unsafe operating procedure.
- A serious contradiction in governing rules.
- A condition that makes continued execution invalid.

Immediate application to active tasks requires explicit user authorization and a defined transition procedure.

The Runtime must enforce any required interruption or resumption behavior.

### 7.4 Effective Scope Record

The change record must identify:

- Effective Protocol Version.
- Effective date or recorded activation event.
- Applicable agents.
- Applicable tasks or workflows.
- Whether active tasks are affected.
- Required migration or revalidation actions.

If the effective scope is unclear, agents must request clarification rather than infer it.

## 8. Application Verification

### 8.1 Verification Objectives

After an approved change is applied, the responsible agents must verify that:

- The approved content was applied accurately.
- Required documents were updated.
- Cross-document references remain valid.
- No unintended conflicting rules were introduced.
- Related templates and prompts are identified for necessary updates.
- The resulting version and approval status are correctly recorded.

### 8.2 Verification Evidence

Verification evidence may include:

- Git diff.
- Document comparison.
- Reference checks.
- Terminology checks.
- Cross-document consistency review.
- Updated task or report examples.
- Runtime tests when applicable.

A document change must not be considered verified solely because the file was saved or committed.

### 8.3 Verification Failure

If verification identifies an unintended discrepancy:

1. Record the finding.
2. Identify the affected documents.
3. Determine whether the problem is an application error or a defect in the approved proposal.
4. Return the correction to the responsible agent.
5. Re-run the affected verification.
6. Escalate any required policy change for approval.

An implementation error must not be silently corrected by changing the approved meaning.

### 8.4 Verification Result

The final record must distinguish:

- Verified.
- Partially Verified.
- Not Verified.
- Verification Blocked.

Any remaining limitations must be disclosed.

## 9. Change Records and Documentation

### 9.1 Authoritative Record Location

Formal Protocol change records must follow Documentation Governance.

Approved decisions should be recorded in the designated decision-record structure under:

`docs/decisions/`

Task assignments, reports, and supporting evidence should be stored in their designated locations when those structures are available.

This document defines the required change information and process. It does not create a separate competing decision registry.

### 9.2 Traceability

Each change must be traceable through:

- Change ID.
- Related Task IDs.
- Approval record.
- Protocol Version.
- Affected documents.
- Relevant commits.
- Verification evidence.
- Effective scope.

### 9.3 Historical Preservation

Previously approved Protocol versions and their associated change records must remain traceable.

A new version must not silently overwrite or erase the history needed to understand earlier operating rules.

Git history and designated project records should be used together to preserve this information.

## 10. Roles and Responsibilities

### 10.1 User

The user is responsible for:

- Final approval or rejection of governing Protocol changes.
- Resolving decisions that exceed agent authority.
- Determining whether immediate application is required.
- Accepting material risks where appropriate.

### 10.2 PM

PM is responsible for:

- Coordinating Protocol change proposals.
- Assigning investigation and review work.
- Evaluating the proposal's impact on project plans and tasks.
- Ensuring required approvals are obtained.
- Coordinating application and verification.
- Recording the resulting status.

PM must not independently approve a change requiring user authority.

### 10.3 Development

Development may:

- Identify operational problems encountered during implementation.
- Provide supporting execution evidence.
- Propose improvements to development procedures.
- Apply approved changes when assigned.

Development must not independently change governing Protocol rules.

### 10.4 Debugger / Tester

Debugger / Tester may:

- Investigate failures related to Protocol execution.
- Reproduce procedural or workflow defects.
- Evaluate whether a proposed change addresses the observed problem.
- Verify relevant changes after application.

### 10.5 Review

Review may:

- Independently evaluate the proposal.
- Identify conflicts and unintended consequences.
- Evaluate compatibility and maintainability.
- Review the applied changes.

### 10.6 Documentation

Documentation is responsible for:

- Maintaining Protocol documents.
- Applying approved documentation changes.
- Checking cross-document consistency.
- Maintaining references and historical records.
- Reporting unresolved documentation issues.

Documentation must not interpret editorial authority as permission to change approved Protocol meaning.

## 11. Relationship to Other Documents

This document must be read together with:

- `docs/ProjectCharter.md`
- `docs/DocumentationGovernance.md`
- `docs/agents/AgentBaseContract.md`
- Applicable role-specific Agent Contracts.
- `docs/protocol/DevelopmentProtocol.md`
- `docs/protocol/AIInteractionProtocol.md`
- `docs/architecture/WorkflowSpecification.md`

The Project Charter defines project-wide authority and principles.

Agent Contracts define agent responsibilities and restrictions.

Documentation Governance defines document authority, lifecycle, and recordkeeping.

Development Protocol defines AI development operating practices.

AI Interaction Protocol defines the structure of AI instructions and outputs.

Workflow Specification defines runtime workflow behavior.

If a conflict is identified, it must be reported and resolved through the applicable approval process.

---

End of Protocol Evolution.