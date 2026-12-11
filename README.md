# LocalLlmCodingAgent

## 1. Project Overview

LocalLlmCodingAgent is described in the current [Project Charter](docs/ProjectCharter.md) as a locally operated AI coding-agent system powered primarily by local Large Language Models (LLMs).

The Charter describes a goal of supporting software-project analysis, development planning, implementation, testing, debugging, review, documentation, and development-progress management. These are stated project goals, not a claim that the corresponding application capabilities have already been implemented.

The Charter also states an intention for users to independently control, maintain, and improve the system without depending on subscription-based AI coding services for the normal development workflow.

## 2. Core Principles

The [Project Charter](docs/ProjectCharter.md) currently describes the following core principles:

- Local-first operation.
- User control over development activities and permissions.
- Explicit separation of agent responsibilities.
- Evidence-based implementation and verification.
- Persistent and traceable development state.
- Reusable architecture and extensibility.
- Controlled autonomy rather than unrestricted agent execution.

The Charter's approval status is **Undetermined** in the inspected repository records. The list above is therefore an attributed summary of that document, not a declaration of approved project policy.

## 3. Project Status

At the inspected repository revision, this repository primarily contains project documentation and workflow artifacts. Application implementation source files, solution files, and project files are not present in this repository snapshot.

This observation is limited to this repository revision; it does not establish whether implementation exists elsewhere.

The architecture and workflow documents currently available in the repository include Draft specifications. Document status is identified in the Documentation section below.

## 4. Repository Structure

The following is the tracked repository structure at the inspected repository snapshot:

```text
LocalLlmCodingAgent/
├── README.md
└── docs/
    ├── ProjectCharter.md
    ├── DocumentationGovernance.md
    ├── agents/
    │   ├── AgentBaseContract.md
    │   ├── DebuggerTester.md
    │   ├── Development.md
    │   ├── Documentation.md
    │   ├── PM.md
    │   └── Review.md
    ├── architecture/
    │   ├── RequestPlanTaskModel.md
    │   └── WorkflowSpecification.md
    ├── decisions/
    │   └── DEC-2026-12-09-001_Initial-Protocol-Approval.md
    ├── protocol/
    │   ├── AIInteractionProtocol.md
    │   ├── DevelopmentProtocol.md
    │   └── ProtocolEvolution.md
    ├── templates/
    │   ├── ApprovalRequest.md
    │   ├── BugReport.md
    │   ├── CompletionReport.md
    │   ├── DocumentationReport.md
    │   ├── ImplementationReport.md
    │   ├── ProtocolChangeProposal.md
    │   ├── README.md
    │   ├── ReviewReport.md
    │   ├── TaskAssignment.md
    │   └── TestReport.md
    └── work/
        ├── assignments/
        │   ├── TASK-01_Assignment.md
        │   ├── TASK-02_Assignment.md
        │   └── TASK-03_Assignment.md
        └── tasks/
            ├── TASK-01_Assignment.md
            ├── TASK-02_Assignment.md
            ├── TASK-03_Assignment.md
            ├── TASK-04_Assignment.md
            ├── TASK-04_FormalAssignment.md
            ├── TASK-05_Assignment.md
            └── TASK-05_FormalAssignment.md
```

This tree reflects the inspected repository snapshot, not the intended future directory structure.

## 5. Development Workflow

The project's documented development process is organized around a Request → Plan → Task model. The model and workflow are described in the Draft [Request, Plan, and Task Model](docs/architecture/RequestPlanTaskModel.md) and [Workflow Specification](docs/architecture/WorkflowSpecification.md).

At a high level, the documented sequence is:

```text
User Request
    |
    v
PM analyzes and structures the Request
    |
    v
DD/PD prepare a Plan proposal
    |
    v
PM reviews and approves the Plan
    |
    v
PM generates Tasks
    |
    v
User saves generated Task documents
(initial manual operation)
    |
    v
PM verifies Task registration
    |
    v
PM formally assigns each registered Task
    |
    v
Assigned agent executes the Task
    |
    v
PM evaluates and approves Task completion
    |
    +----> Next Task (repeat as required)
    |
    v
PM evaluates overall Plan completion
    |
    v
PM approves Plan completion
```

During the initial manual operation, the user saves generated Task documents to the local project. PM then verifies that the documents are registered as authoritative project records before formally assigning the Tasks. These are temporary manual execution arrangements; document handling and registration may be automated as Runtime capabilities are extended, while preserving the same approval and authorization requirements.

Plan approval alone does not authorize Task execution. A Task may begin only after its registration has been verified and formal assignment has been issued. Each Task has a separate PM completion evaluation and approval. After all mandatory Tasks have been approved as completed, PM separately evaluates the Plan's overall acceptance conditions and approves Plan completion.

This describes the documented process. It is not evidence that the workflow has been automated or implemented in a Runtime.

## 6. Documentation

The following are selected entry points to project documentation. This is not an exhaustive list of every tracked document. Status labels reflect the evidence available for the inspected repository revision.

### Project and Governance Documents

| Document | Description | Status |
|---|---|---|
| [Project Charter](docs/ProjectCharter.md) | Project purpose, goals, principles, and agent organization | Undetermined |
| [Documentation Governance](docs/DocumentationGovernance.md) | Documentation structure, authority, ownership, and maintenance | Undetermined |

The descriptions above identify the contents of the documents; they do not represent approval of their contents.

### Agent Contracts

| Document | Description | Status |
|---|---|---|
| [Agent Base Contract](docs/agents/AgentBaseContract.md) | Common rules and boundaries for agents | Undetermined |
| [PM Contract](docs/agents/PM.md) | PM responsibilities and authority | Undetermined |
| [Development Contract](docs/agents/Development.md) | Development responsibilities and restrictions | Undetermined |

Other role-specific contracts are available under [docs/agents/](docs/agents/).

### Architecture and Workflow

| Document | Description | Status |
|---|---|---|
| [Request, Plan, and Task Model](docs/architecture/RequestPlanTaskModel.md) | Information model and relationships for Requests, Plans, and Tasks | Draft |
| [Workflow Specification](docs/architecture/WorkflowSpecification.md) | Documented workflow stages, states, and approval gates | Draft |

These documents are Draft specifications and should not be treated as approved or finalized architecture.

### Protocol Documents

| Document | Description | Status |
|---|---|---|
| [AI Interaction Protocol](docs/protocol/AIInteractionProtocol.md) | Common structure and requirements for formal AI instructions and outputs | Approved |
| [Protocol Evolution](docs/protocol/ProtocolEvolution.md) | Procedure for proposing, approving, applying, and verifying protocol changes | Approved |
| [Development Protocol](docs/protocol/DevelopmentProtocol.md) | Common AI development operating procedures | Undetermined |

The current Development Protocol content is not included in the Approved document list because its approval status could not be established for the current revision.

### Other Records and Templates

- [Initial Protocol Approval Record](docs/decisions/DEC-2026-12-09-001_Initial-Protocol-Approval.md) — records approval of the initial Protocol Suite.
- [Template Index](docs/templates/README.md) — lists available document templates.
- [Task Definitions and Formal Assignments](docs/work/tasks/) — task definitions and formal assignment records.
- [Earlier Assignment Records](docs/work/assignments/) — assignment records maintained in the separate assignments directory.

---

For further details, consult the linked source documents and their stated status.