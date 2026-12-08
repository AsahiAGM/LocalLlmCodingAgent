# Documentation Governance — LocalLlmCodingAgent

## 1. Purpose

This document defines the documentation structure, classification, authority, ownership, maintenance procedures, and reference conventions for LocalLlmCodingAgent.

Its purpose is to ensure that project information remains:

- Consistent.
- Traceable.
- Accessible to the agents that require it.
- Maintained without unnecessary duplication.
- Synchronized with approved decisions and verified implementation.
- Suitable for long-term project development.

This document supplements the Project Charter and Agent Base Contract.

It defines how project documentation is managed. It does not independently establish technical requirements, implementation decisions, or agent permissions beyond the documentation-management scope.

## 2. Documentation Principles

All project documentation must follow these principles.

### 2.1 Single Authoritative Location

Each piece of information must have one authoritative document or record.

Other documents should reference that source instead of reproducing the same information.

Duplication is permitted only when necessary for readability or operational use. Duplicated information must identify its authoritative source.

### 2.2 Clear Purpose and Ownership

Every maintained document must have:

- A clearly defined purpose.
- An identifiable responsible role.
- An appropriate location.
- A defined relationship with other relevant documents.

Documents without a clear purpose or ownership should not be created.

### 2.3 Evidence-Based Updates

Documentation must reflect approved decisions and verified information.

Planned functionality must not be described as implemented functionality.

Implementation observations must not automatically become approved requirements or design decisions.

### 2.4 Minimal Necessary Documentation

Documentation should contain enough information to support development, verification, maintenance, and traceability.

Unnecessary repetition, excessive historical detail, and documents with overlapping responsibilities should be avoided.

### 2.5 Traceability

Important requirements, decisions, tasks, implementation changes, verification results, and completion records should be traceable to one another.

Where applicable, documents must reference:

- Requirement ID.
- Decision ID.
- Task ID.
- Related document.
- Relevant commit.
- Verification evidence.

## 3. Standard Documentation Structure

The following structure is the intended baseline.

```text
LocalLlmCodingAgent/
├── README.md
├── docs/
│   ├── ProjectCharter.md
│   ├── DocumentationGovernance.md
│   │
│   ├── agents/
│   │   ├── AgentBaseContract.md
│   │   ├── PM.md
│   │   ├── Development.md
│   │   ├── DebuggerTester.md
│   │   ├── Review.md
│   │   └── Documentation.md
│   │
│   ├── architecture/
│   │
│   ├── requirements/
│   │
│   ├── planning/
│   │
│   ├── decisions/
│   │
│   ├── templates/
│   │
│   ├── work/
│   │   ├── tasks/
│   │   └── reports/
│   │
│   └── archives/
│
└── prompts/
```

Directories may be introduced when their contents are required. Empty directories do not need to be created in advance.

The structure may be extended through an approved documentation change.

### 3.1 Root-Level Files

Root-level files should be limited to documents intended for general project entry and navigation.

`README.md` provides a concise project introduction and links to important documentation.

It must not duplicate the detailed requirements, architecture, or governance rules maintained elsewhere.

### 3.2 Project Governance

Location:

`docs/`

Documents in this category define project-wide policies and governance.

| Document | Purpose |
|---|---|
| `ProjectCharter.md` | Project purpose, goals, principles, responsibilities, and high-level governance |
| `DocumentationGovernance.md` | Documentation structure, authority, ownership, and maintenance rules |

Project-wide policies must not be independently redefined in lower-level documents.

### 3.3 Agent Contracts

Location:

`docs/agents/`

Agent contracts define responsibilities, authority boundaries, restrictions, and completion conditions.

`AgentBaseContract.md` defines common rules.

Role-specific contracts define additional responsibilities and restrictions for individual agents.

Agent contracts must not contain task-specific instructions that belong in task assignments or prompts.

### 3.4 Architecture Documentation

Location:

`docs/architecture/`

Architecture documents describe the approved technical structure of the system.

Examples include:

- System architecture.
- Component responsibilities.
- Dependency relationships.
- Runtime and orchestration design.
- Execution and security architecture.
- Data and persistence architecture.
- Integration interfaces.

Architecture documents must distinguish approved design from proposed design.

Detailed implementation observations should be maintained in task reports or development records rather than turning architecture documents into chronological logs.

### 3.5 Requirements Documentation

Location:

`docs/requirements/`

Requirements documents define expected system behavior and constraints.

They may include:

- Functional requirements.
- Non-functional requirements.
- Security requirements.
- Performance requirements.
- Acceptance criteria.

Requirements must be traceable to their origin, approval status, and relevant implementation or verification work where applicable.

A proposal must not be treated as an approved requirement.

### 3.6 Planning Documentation

Location:

`docs/planning/`

Planning documents define development direction and task priorities.

Potential documents include:

- `Roadmap.md`: Long-term development phases and milestones.
- `Plan.md`: Current development priorities and actionable tasks.

A roadmap describes intended direction. It does not authorize implementation by itself.

An active plan must identify dependencies, task status, and relevant acceptance criteria where appropriate.

Task-level instructions belong in task assignment documents, not in the roadmap.

### 3.7 Decision Records

Location:

`docs/decisions/`

Decision records preserve significant project decisions and their rationale.

They should be created when a decision materially affects:

- Architecture.
- Technology selection.
- Security or permission boundaries.
- Agent responsibilities.
- Project-wide policies.
- Compatibility or extensibility.
- Long-term maintenance.

A decision record should include:

- Decision ID.
- Title.
- Status.
- Context and problem.
- Considered alternatives where relevant.
- Decision.
- Rationale.
- Consequences.
- Related documents and tasks.
- Approval evidence.

Suggested statuses:

- Proposed.
- Approved.
- Rejected.
- Superseded.

An approved decision must not be silently replaced. A change must be recorded as a new decision or an explicit revision with traceable approval.

### 3.8 Templates

Location:

`docs/templates/`

Templates define the structure of formal inter-agent communication and other recurring project documents.

They are operational interfaces between agents.

Templates must define:

- Required fields.
- Optional fields.
- Expected evidence.
- Status and outcome conventions.
- Related document references.
- Handoff requirements.

Templates must not introduce authority or permissions that conflict with the Project Charter or Agent Contracts.

### 3.9 Work Records

Location:

`docs/work/`

This category contains task-specific instructions and execution records.

#### `docs/work/tasks/`

Contains formal task assignments and task-level instructions.

Each task must be identifiable by a unique Task ID.

Where practical, related task documents should be grouped by Task ID.

#### `docs/work/reports/`

Contains formal reports produced during task execution.

Examples include:

- Implementation reports.
- Test reports.
- Bug reports.
- Review reports.
- Documentation reports.
- Approval requests.
- Completion reports.

Reports must preserve their relationship to the relevant Task ID and originating assignment.

Task-specific reports must not replace long-term architecture, requirements, or policy documents.

### 3.10 Archives

Location:

`docs/archives/`

Archives contain superseded or inactive documents retained for historical reference.

Documents should be archived rather than deleted when they contain relevant historical decisions, implementation records, or traceability information.

An archived document must be clearly identifiable as inactive.

Archived documents must not be treated as current instructions or approved active requirements.

### 3.11 Prompts

Location:

`prompts/`

Agent prompts define the operational instructions supplied to the LLM when a role is activated.

Prompts must reference the applicable Agent Contracts and other authoritative documents.

Prompts are not independent sources of project policy.

If a prompt conflicts with an approved contract or project policy, the conflict must be reported and resolved. The prompt must not silently override the authoritative document.

## 4. Information Authority and Conflict Resolution

### 4.1 Different Sources of Authority

Project information has different authoritative sources depending on the question being answered.

| Information | Authoritative source |
|---|---|
| Project purpose and high-level policy | Project Charter |
| Agent responsibilities and restrictions | Agent Contracts |
| Approved technical architecture | Architecture documents and approved decision records |
| Approved expected behavior | Requirements documents and approved decisions |
| Current development priorities | Active planning documents and approved task assignments |
| Current implementation behavior | Source code, configuration, and runtime evidence |
| Test and verification results | Executed test evidence and formal reports |
| Historical development activity | Task reports, commits, and archived records |
| Agent execution instructions | Applicable prompts, subject to authoritative contracts and runtime enforcement |

No single document is authoritative for every type of information.

### 4.2 Conflict Handling

When conflicting information is found:

1. Identify the conflicting sources.
2. Determine which type of information is involved.
3. Collect relevant approval records and implementation evidence.
4. Report the conflict to PM or the user as appropriate.
5. Obtain an explicit decision when required.
6. Update the affected authoritative document.
7. Update or reference dependent documents as necessary.

Agents must not silently resolve material conflicts by selecting whichever source is most convenient.

### 4.3 Documentation and Implementation Disagreement

Documentation describes approved requirements and design.

Source code and execution evidence describe the current implementation.

If they disagree, neither must be silently rewritten to match the other.

The discrepancy must be recorded and evaluated.

Possible resolutions include:

- Correcting an implementation defect.
- Updating documentation after an approved design change.
- Revising a requirement after an authorized decision.
- Recording an intentional implementation deviation.

The resolution must preserve the distinction between intended behavior and actual behavior.

## 5. Document Ownership and Change Authority

### 5.1 Documentation Agent

Documentation is responsible for:

- Maintaining the documentation structure.
- Applying approved documentation changes.
- Checking references and consistency.
- Maintaining templates.
- Identifying missing or outdated documentation.
- Reporting conflicts and documentation risks.
- Maintaining historical records appropriately.

Documentation may make editorial and organizational changes when they do not alter approved meaning.

### 5.2 PM

PM is responsible for:

- Defining documentation requirements for tasks.
- Assigning documentation work.
- Resolving task-level documentation questions within its authority.
- Requesting user decisions when project-wide approval is required.
- Evaluating whether required documentation work is complete.

PM must not independently change user-approved project policy or technical decisions beyond its authority.

### 5.3 Other Agents

Other agents may identify documentation defects and propose changes.

They must provide the evidence and rationale for their proposed changes.

They must not independently modify authoritative documentation outside their assigned scope.

### 5.4 Approval Requirements

The following changes require explicit approval from the appropriate authority:

- Project goals and non-goals.
- Project-wide security and permission policies.
- Agent responsibilities and authority boundaries.
- Approved architectural decisions.
- Approved requirements.
- Project-wide development policies.
- Changes to the documentation authority model.

Routine corrections to formatting, spelling, broken references, and non-semantic organization do not require a new policy decision.

The Documentation Agent must not interpret editorial authority as permission to change substantive meaning.

## 6. Document Lifecycle

Documents should follow a controlled lifecycle.

```text
Proposed
   |
   v
Draft
   |
   v
Review / Approval
   |
   v
Approved or Active
   |
   +---- Updated through controlled revision
   |
   v
Superseded or Archived
```

Not every document requires formal approval.

The required approval level depends on the document's purpose and impact.

### 6.1 Proposed

A document or change has been identified but has not yet been drafted or accepted.

Proposals must not be treated as active instructions.

### 6.2 Draft

The document is being prepared or revised.

A draft must be clearly identified as unapproved when its contents could otherwise be mistaken for an active decision or policy.

### 6.3 Review and Approval

Documents affecting project policy, architecture, requirements, or agent authority must undergo the applicable review and approval process.

The approval authority must be identifiable.

### 6.4 Approved or Active

The document represents the currently accepted information within its defined scope.

Approved documents remain subject to controlled revision.

### 6.5 Superseded or Archived

A document becomes superseded when a newer approved document replaces its authority.

A document becomes archived when it is no longer actively maintained or required for current operations.

Superseded and archived documents must not be presented as current instructions.

## 7. Document Identification and References

### 7.1 File Naming

Use descriptive, stable file names.

Recommended conventions:

- Use PascalCase for general Markdown document names.
- Use clear role names for agent contracts.
- Use stable identifiers for tasks and decisions.
- Avoid names based solely on temporary dates or informal descriptions.

Examples:

- `ProjectCharter.md`
- `AgentBaseContract.md`
- `Roadmap.md`
- `Plan.md`
- `ADR-001-ExecutionIsolation.md`

### 7.2 Relative References

Documents within the repository should use repository-relative paths for references.

References must point to the actual file location.

When moving or renaming a document, all affected references must be checked.

### 7.3 Stable Identifiers

Use stable identifiers for entities that require long-term traceability.

Examples:

- `TASK-001`
- `ADR-001`
- `REQ-001`
- `BUG-001`

The exact identifier scheme may be refined as the task and decision management system is defined.

Identifiers must not be reused after a record is retired.

### 7.4 Cross-Document References

References should be specific enough to identify the relevant section or record.

Avoid vague references such as "see the relevant document" when a direct path or identifier is available.

## 8. Documentation Update Procedure

When a documentation change is required, the responsible agent should:

1. Identify the authoritative document.
2. Identify the reason for the change.
3. Determine whether approval is required.
4. Inspect relevant dependent documents.
5. Make the smallest sufficient change.
6. Verify terminology, references, and consistency.
7. Record the supporting decision, task, or evidence.
8. Report the completed change and any remaining limitations.

For changes affecting multiple documents, the agent must inspect the entire affected reference scope before reporting completion.

Documentation updates must not conceal unresolved conflicts.

## 9. Template Initialization and Temporary Procedures

The formal template system is intended to become mandatory for applicable inter-agent communication.

However, templates may not exist during initial project setup.

Until the required templates are approved and available:

1. Agents may use a clearly structured Markdown document based on the expected report or assignment type.
2. The temporary document must preserve the required information and traceability.
3. Missing template-specific fields must not be silently omitted.
4. The document must be identified as using a temporary format.
5. Documentation must record the missing template as outstanding work.
6. Once the applicable template is approved, new formal documents must use it.
7. Existing temporary records do not need to be rewritten automatically unless required for traceability or consistency.

This temporary procedure does not authorize agents to invent permanent alternative communication formats.

## 10. Documentation Review

Documentation consistency reviews should consider:

- Correct document placement.
- Clear document purpose and ownership.
- Duplicate or conflicting information.
- Broken references.
- Inconsistent terminology.
- Incorrect approval or lifecycle status.
- Missing evidence.
- Missing decision records.
- Disagreement between approved documentation and implementation.
- Obsolete instructions.
- Unnecessary historical duplication.

The review scope must be stated.

A review must not claim complete project-wide consistency if only a subset of documents was inspected.

## 11. Change History and Git

Documentation changes must be traceable through Git.

Commits should describe the documentation changes accurately.

Documentation agents must inspect the working tree and existing changes before modifying or committing files.

Unrelated user changes must be preserved.

Git Push remains subject to the project-level approval policy.

A commit does not itself constitute approval of the document's contents.

## 12. Governance and Future Extension

This document defines the initial documentation-management baseline.

Additional conventions may be introduced when the project develops requirements for:

- Architecture decision records.
- Requirements traceability.
- Automated documentation validation.
- Task and report indexing.
- Versioned specifications.
- Knowledge-base integration.
- Automated documentation synchronization.

Such extensions must preserve the principles of clear ownership, traceability, controlled approval, and minimal duplication.

## 13. Relationship to Other Documents

This document must be read together with:

- `docs/ProjectCharter.md`
- `docs/agents/AgentBaseContract.md`
- Applicable role-specific agent contracts.

The Project Charter defines project-wide purpose and governance.

Agent Contracts define the responsibilities and restrictions of individual agents.

This document defines how project documentation is organized and maintained.

If a conflict is identified, the conflict must be reported and resolved through the applicable approval process. This document must not be used to silently override the Project Charter or Agent Contracts.