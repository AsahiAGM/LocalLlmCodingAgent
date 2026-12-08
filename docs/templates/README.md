
# Agent Communication Templates

## 1. Purpose

This directory contains templates for formal communication and work records exchanged between agents in LocalLlmCodingAgent.

Templates are operational interfaces. They define the information required to assign work, report results, request decisions, and evaluate completion.

They do not independently grant permissions, change agent responsibilities, or authorize workflow transitions.

## 2. Applicable Documents

Templates must be used together with:

- `docs/ProjectCharter.md`
- `docs/DocumentationGovernance.md`
- `docs/agents/AgentBaseContract.md`
- The applicable role-specific Agent Contract.
- `docs/protocol/DevelopmentProtocol.md`
- `docs/protocol/AIInteractionProtocol.md`
- `docs/architecture/WorkflowSpecification.md`

If a template conflicts with an authoritative document, the authoritative document takes precedence. The conflict must be reported rather than silently resolved.

## 3. Template Index

| Template | Primary Author | Primary Recipient | Purpose |
|---|---|---|---|
| `TaskAssignment.md` | PM | Assigned Agent | Formal task assignment |
| `ImplementationReport.md` | Development | PM / Next Assigned Agent | Implementation results |
| `TestReport.md` | Debugger / Tester | PM / Development | Independent test and verification results |
| `BugReport.md` | Debugger / Tester | Development / PM | Defect investigation and findings |
| `ReviewReport.md` | Review | PM / Responsible Agent | Independent review findings |
| `DocumentationReport.md` | Documentation | PM | Documentation changes and consistency results |
| `ApprovalRequest.md` | Requesting Agent / PM | User or Authorized Decision Maker | Request for an explicit decision |
| `CompletionReport.md` | PM | User / Project Records | Overall task completion evaluation |
| `ProtocolChangeProposal.md` | PM / Authorized Proposing Agent | User | Formal proposal for changes to AI operating protocols |

The primary author and recipient may differ when a task explicitly assigns another authorized arrangement.

## 4. Common Conventions

### 4.1 Required Information

Fields marked `[Required]` must be completed.

Fields marked `[Conditional]` are required when the described condition applies.

Fields marked `[Optional]` may be omitted.

A field must not be silently removed from a completed document.

### 4.2 Missing Information

Use the following values consistently:

- `Not Applicable`: The field does not apply.
- `Unknown`: The information is not known.
- `Unverified`: The information has not been verified.
- `Pending`: The information or action is expected but not yet available.

When a missing value blocks safe or correct work, explain the blocking condition and escalate it.

Do not use these values interchangeably.

### 4.3 Evidence and Confidence

Distinguish between:

- Confirmed facts.
- Supported conclusions.
- Hypotheses.
- Unknown information.
- Unverified conditions.

Claims about executed commands, builds, tests, file changes, commits, or runtime behavior must be supported by observable evidence.

A planned action must not be reported as an executed action.

### 4.4 Identifiers and References

Formal work documents must preserve applicable identifiers:

- Task ID.
- Related Task IDs.
- Requirement IDs.
- Decision IDs.
- Change IDs.
- Report or Document IDs.
- Relevant commit identifiers.

Use repository-relative paths for project files.

Use exact commit hashes when identifying commits.

### 4.5 Task and Document Status

Task status must follow the applicable task-management and workflow definitions.

A report's status describes the report itself and must not be confused with the overall task status.

An agent's report does not independently authorize a workflow transition or establish task completion.

## 5. Storage and Naming

Formal task assignments belong under:

`docs/work/tasks/`

Formal reports belong under:

`docs/work/reports/`

Use the Task ID in the filename to preserve traceability.

Recommended naming examples:

- `TASK-0001_Assignment.md`
- `TASK-0001_ImplementationReport.md`
- `TASK-0001_TestReport.md`
- `TASK-0001_BugReport-001.md`
- `TASK-0001_ReviewReport.md`
- `TASK-0001_DocumentationReport.md`
- `TASK-0001_ApprovalRequest-001.md`
- `TASK-0001_CompletionReport.md`

The exact identifier format must be established by PM or the project planning convention. The examples above do not independently define a mandatory Task ID format.

Multiple reports of the same type may be created when a task requires repeated execution or verification. Use a unique suffix or report identifier.

## 6. Template Usage Rules

1. Use the template corresponding to the document's primary purpose.
2. Do not combine unrelated report types merely to reduce the number of files.
3. Preserve required fields.
4. Reference related documents rather than duplicating their full contents.
5. Record actual results separately from planned outcomes.
6. Keep unresolved issues visible.
7. Do not alter approved requirements or acceptance criteria through a report.
8. If a template is insufficient, report the limitation and request a controlled template revision.

## 7. Template Maintenance

The Documentation Agent maintains these templates.

Template changes must preserve compatibility with:

- Agent Contracts.
- Approved Protocols.
- Workflow Specification.
- Documentation Governance.

Changes that alter project policy, agent authority, approval requirements, or workflow behavior require the applicable approval.

Routine editorial improvements may follow the ordinary documentation maintenance procedure.

---

End of Template Guide.
