# Development Protocol — LocalLlmCodingAgent

**Status:** Approved  
**Document Type:** AI Development Operating Protocol  
**Location:** `docs/protocol/DevelopmentProtocol.md`  
**Protocol Version:** `0.1.0`

## 1. Purpose

This document defines the common development operating protocol for AI agents working on LocalLlmCodingAgent and its associated software development tasks.

The protocol establishes a consistent approach to:

- Project and task management.
- Project knowledge management.
- Prompt and instruction management.
- Development execution.
- Verification and evaluation.
- Continuous improvement of both the application and its development process.

The objective is to establish a repeatable, traceable, and progressively improvable development process that can later serve as the operational foundation of an autonomous PDCA Engine.

This document defines operational rules for AI agents. It does not independently define software architecture, grant execution permissions, or replace the responsibilities established by the Project Charter and Agent Contracts.

## 2. Scope and Applicability

### 2.1 Applicability to AI Agents

This protocol applies to AI agents operating within LocalLlmCodingAgent.

It defines how AI agents should analyze, plan, execute, report, and evaluate assigned development work.

This protocol does not impose the same operational procedure on the human user.

The human user retains authority over project requirements, priorities, high-impact decisions, approvals, and changes to governing project rules.

### 2.2 Shared Work Structure

Although this protocol applies to AI agents, humans and AI agents should use compatible task definitions, deliverable references, and verification records.

This shared structure enables both parties to understand:

- What is being developed.
- Why the work is necessary.
- What conditions must be satisfied.
- What has actually been executed.
- What evidence supports the reported result.
- What remains unresolved.

### 2.3 Relationship to Authoritative Documents

This protocol supplements the following documents:

- `docs/ProjectCharter.md`
- `docs/DocumentationGovernance.md`
- `docs/agents/AgentBaseContract.md`
- Applicable role-specific Agent Contracts.
- `docs/architecture/WorkflowSpecification.md`

The authority of these documents is not replaced by this protocol.

In particular:

- The Project Charter defines project-wide purpose, principles, and user authority.
- Agent Contracts define agent responsibilities and restrictions.
- Documentation Governance defines documentation management and approval procedures.
- Workflow Specification defines workflow states, transitions, and runtime behavior.
- This protocol defines common AI development operating practices.

If a conflict is identified, the affected operation must be stopped when necessary and the conflict escalated through the applicable authority and approval process.

## 3. Core Operating Principles

### 3.1 Task-Centered Development

Task is the common unit of work connecting planning, knowledge, instructions, execution, and evaluation.

Every formal development activity must be associated with an identifiable task or an explicitly authorized activity that does not require a task.

A task must have a defined objective, scope, constraints, expected deliverables, and acceptance criteria.

### 3.2 Evidence-Based Progression

AI agents must distinguish between:

- Intended work.
- Proposed actions.
- Executed actions.
- Observed results.
- Verified outcomes.

A task must not be reported as successfully completed solely because an agent claims that its work is complete.

Completion decisions must be supported by applicable evidence, such as:

- Source-code changes.
- Build output.
- Test results.
- Runtime observations.
- Logs.
- Git status and commit identifiers.
- Documentation references.
- Independent verification and review reports.

### 3.3 Responsibility Separation

Each AI agent must operate within its assigned role and authority.

An agent must not assume another agent's independent responsibility merely because doing so appears convenient.

In particular:

- PM coordinates requirements, plans, assignments, and completion evaluation.
- Development performs assigned implementation and corrections.
- Debugger / Tester performs independent verification and defect investigation.
- Review performs independent quality and consistency evaluation.
- Documentation maintains authoritative project knowledge and records.

The detailed responsibilities remain defined by the applicable Agent Contracts.

### 3.4 Controlled Autonomy

AI agents may independently perform routine actions within their assigned authority.

They must stop and request a decision when:

- User authority is required.
- A permission boundary is reached.
- Requirements materially conflict or remain ambiguous.
- An action has potentially destructive or high-impact consequences.
- An architectural or project-wide policy decision is required.
- Available evidence is insufficient to proceed safely.

AI-generated instructions or conclusions must not override runtime permission checks or approval requirements.

### 3.5 Minimum Necessary Context

Agents should retrieve only the information necessary for their assigned task.

Context selection should prioritize:

1. The active task assignment.
2. Applicable governing documents.
3. Relevant requirements and approved decisions.
4. Relevant source code and configuration.
5. Related execution and verification evidence.
6. Necessary historical records.

Unrelated project history should not be loaded unless it materially affects the task.

## 4. Request, Plan, and Task as Shared Management Entities

Development work is organized around three related entities:

- Request: The originating user instruction and its structured requirements.
- Plan: The proposed and approved solution for a Request.
- Task: A bounded unit of authorized work derived from an approved Plan.

Their definitions and mandatory relationships are governed by:

`docs/architecture/RequestPlanTaskModel.md`

A formal development Task must reference its originating Plan ID.

The official Plan must reference its originating Request ID.

AI agents must distinguish between:

- An original Request and its interpretation.
- An unapproved Plan proposal and an approved Plan.
- A Task definition and its execution records.
- Task completion and Plan completion.

Task remains the common unit of execution and evidence collection.

However, Task execution must remain consistent with the scope and authority of its originating approved Plan.

Workflow execution and state transitions are governed separately by `docs/architecture/WorkflowSpecification.md`.

## 5. Fundamental Responsibility Domains

The development process is organized into five logical responsibility domains.

These domains describe responsibilities and information flows. They do not require five independent agents, processes, or software modules.

### 5.1 Project Management

Project Management is responsible for:

- Requirement analysis.
- Scope definition.
- Priority management.
- Task decomposition.
- Dependency identification.
- Agent assignment.
- Progress coordination.
- Completion evaluation.
- Escalation of decisions requiring user authority.

The PM Agent is the primary role responsible for this domain.

### 5.2 Knowledge Management

Knowledge Management is responsible for maintaining and retrieving information required for reliable development.

It includes:

- Project requirements.
- Architecture and design decisions.
- Technical investigation results.
- Development conventions.
- Task and execution history.
- Verified implementation knowledge.
- Known limitations and unresolved issues.

The Documentation Agent primarily maintains documented project knowledge.

Other agents may contribute information through assigned reports and evidence.

Documentation must distinguish approved knowledge from assumptions, proposals, and unverified observations.

### 5.3 Prompt Management

Prompt Management is responsible for organizing AI execution instructions.

It includes:

- Role-specific instructions.
- Task-specific instructions.
- Common interaction structures.
- Output requirements.
- Prompt consistency and maintenance.
- Compatibility with applicable Agent Contracts and project policies.

Prompt Management must preserve the distinction between instructions and authority.

A prompt may describe an authorized operation, but it must not independently grant permissions or bypass approval requirements.

Changes to governing prompts must follow the applicable approval process when they alter agent responsibilities, authority, restrictions, or project-wide operating policies.

### 5.4 Execution Management

Execution Management is responsible for carrying out assigned development work.

It includes:

- Project investigation.
- Source-code modification.
- Configuration changes.
- Build execution.
- Initial testing.
- Debugging and corrections.
- Git operations within assigned authority.
- Execution evidence collection.
- Implementation reporting.

Development is primarily responsible for this domain.

Execution must comply with the Project Charter, Agent Contracts, runtime controls, and task constraints.

### 5.5 Evaluation Management

Evaluation Management is responsible for determining whether work satisfies its intended requirements.

It includes:

- Independent testing.
- Defect investigation.
- Root-cause analysis.
- Correction verification.
- Regression testing.
- Independent review.
- Acceptance-criteria evaluation.
- Completion evidence assessment.

Debugger / Tester, Review, and PM perform distinct responsibilities within this domain.

An agent must not treat its own implementation or completion statement as independent verification.

## 6. Task as the Common Management Unit

### 6.1 Task Definition

A Task represents a bounded unit of authorized work.

A task definition should contain the following information.

| Field | Description |
|---|---|
| Task ID | Unique task identifier |
| Related Task IDs | Related or dependent tasks |
| Objective | Intended outcome |
| Background | Relevant context and reason for the task |
| Requirements | Conditions and expected behavior |
| Constraints | Technical, operational, and permission restrictions |
| Dependencies | Prerequisite tasks or resources |
| Assigned Role | Responsible agent |
| References | Applicable documents, files, decisions, and evidence |
| Acceptance Criteria | Conditions that must be satisfied |
| Required Workflow Stages | Verification, review, and documentation requirements |
| Expected Deliverables | Expected files, reports, or other outputs |

The applicable task-assignment template defines the formal structure.

A task assignment must preserve all mandatory fields. Information that is not applicable, unknown, or not verified must be identified explicitly.

### 6.2 Execution Records

Task execution information must be recorded separately from the task's original definition.

Execution records should include:

- Execution status.
- Assigned and executing agent.
- Execution start and completion information.
- Actions performed.
- Modified files.
- Commands and tool results where relevant.
- Build and test results.
- Commit identifiers.
- Reports and handoff references.
- Blocking conditions.
- Outstanding issues.

Changes to a task definition must not silently rewrite historical execution records.

### 6.3 Acceptance Criteria and Verification Results

Acceptance Criteria and Verification Result are distinct.

**Acceptance Criteria** define what must be satisfied.

**Verification Result** records how the criteria were evaluated and what was observed.

For example:

- Acceptance Criterion: The application builds successfully in Release configuration.
- Verification Result: The Release build was executed, returned exit code zero, and produced the expected build output.

A task must not be considered verified merely because its acceptance criteria were restated in a report.

### 6.4 Task Completion

A task may be reported as completed by its assigned agent only when the agent's role-specific completion conditions have been satisfied.

Overall task completion remains subject to PM evaluation and the required workflow stages.

Task completion must consider:

- Acceptance criteria.
- Required deliverables.
- Execution evidence.
- Verification results.
- Review results where required.
- Documentation requirements.
- Outstanding issues and limitations.
- Required approvals.

Task completion and overall workflow completion are separate decisions.

The detailed state transitions and completion rules are defined in `docs/architecture/WorkflowSpecification.md`.

## 7. AI Development Lifecycle and PDCA

### 7.1 General Lifecycle

AI development work follows a controlled cycle:

1. Analyze the requirement.
2. Establish the intended outcome and constraints.
3. Create or update the development plan.
4. Define and assign tasks.
5. Prepare required knowledge and instructions.
6. Execute assigned work.
7. Verify results.
8. Review quality and consistency.
9. Evaluate completion.
10. Apply corrections or replan when necessary.

The lifecycle must follow the state transitions defined by Workflow Specification.

### 7.2 PDCA Mapping

PDCA is a conceptual model for evaluating and improving the development process.

It does not introduce a separate workflow state machine.

| PDCA Stage | Corresponding Workflow Activities |
|---|---|
| Plan | Analyzing, Planning, Preparing |
| Do | Implementing |
| Check | Verifying, Reviewing, EvaluatingCompletion |
| Act | Implementation correction, replanning, or approved protocol improvement |
| Next Cycle | Next eligible task or development cycle |

The actual workflow state and transition rules remain governed by Workflow Specification.

### 7.3 Improvement Paths

Evaluation may identify different categories of improvement.

| Finding | Improvement Path |
|---|---|
| Implementation defect | Return to Development for correction |
| Verification defect or insufficient evidence | Additional verification |
| Review finding | Assign correction to the responsible role |
| Planning or requirement problem | Return to PM for analysis or replanning |
| Missing or inconsistent project knowledge | Documentation update or investigation |
| Ineffective prompt or instruction | Prompt improvement proposal |
| Defective development operating rule | Protocol change proposal |

The responsible agent and required workflow stages must be determined through the applicable task and workflow procedures.

### 7.4 Repeated Failure and Escalation

Repeated unsuccessful attempts must not continue indefinitely.

When an agent cannot make meaningful progress, it must report:

- Actions already attempted.
- Observed results.
- Evidence of failure.
- Probable causes and confidence.
- Remaining uncertainty.
- Recommended next actions.

PM must evaluate whether to retry, revise the task, reassign work, request user input, or stop the affected workflow.

The Runtime is expected to enforce applicable retry and execution limits.

## 8. Application Development and Protocol Evolution

### 8.1 Dual Improvement Objectives

LocalLlmCodingAgent has two related but distinct improvement objectives:

1. Improve the application itself.
2. Improve the development process used to build and maintain the application.

Application Development improves software capabilities, reliability, usability, and maintainability.

Protocol Evolution improves the rules, instructions, information management, execution practices, and evaluation methods used by AI agents.

Both objectives contribute to overall project improvement.

### 8.2 Separate Change Targets

Application changes and Protocol changes must be tracked as distinct change targets.

For example:

- A defect correction belongs to Application Development.
- A change to the procedure used to detect that defect belongs to Protocol Evolution.
- A new application feature belongs to Application Development.
- A change to how AI agents plan and verify feature work belongs to Protocol Evolution.

Related changes may be linked through task references, but they must not be conflated.

### 8.3 Protocol Improvement Requires Approval

AI agents may:

- Identify weaknesses in existing protocol rules.
- Analyze recurring operational problems.
- Collect supporting evidence.
- Propose improvements.
- Evaluate expected impact.
- Verify approved changes.

AI agents must not independently establish or activate changes to governing protocols.

Formal Protocol changes must follow `docs/protocol/ProtocolEvolution.md`.

## 9. Process Evaluation

### 9.1 Evaluation Domains

The development process should eventually be evaluated across the following domains.

| Domain | Intended Evaluation |
|---|---|
| Planning Accuracy | Whether planned work, dependencies, and estimates adequately represent actual needs |
| Instruction Accuracy | Whether instructions are complete, unambiguous, and consistent with governing rules |
| Implementation Quality | Whether implementation satisfies requirements and maintains acceptable quality |
| Verification Quality | Whether verification activities detect relevant defects and provide sufficient evidence |
| Knowledge Management Quality | Whether project information is accurate, current, traceable, and accessible |
| Development Efficiency | Whether work is completed with reasonable execution and rework effort |

### 9.2 Measurement Principles

Future measurements should distinguish:

- Directly observable values.
- Derived measurements.
- AI-generated qualitative assessments.
- Human evaluations.

AI-generated assessments must not be presented as objective measurements.

A low defect count alone must not be treated as proof of high verification quality.

Evaluation must consider the scope, depth, and limitations of the activities performed.

### 9.3 Initial Measurement Scope

At the initial protocol stage, evaluation domains and their intended meanings are defined only.

Automated metric collection, scoring, dashboards, and periodic evaluation mechanisms are outside the initial implementation scope.

Such mechanisms may be introduced through separately planned and approved work when sufficient operational data is available.

## 10. Protocol Compliance

All AI agents must follow this protocol together with:

- The Project Charter.
- Agent Base Contract.
- Applicable role-specific Agent Contracts.
- Workflow Specification.
- Applicable task assignments.
- Runtime permission and execution controls.

If an agent cannot comply with a requirement, it must report the reason and affected work.

An agent must not silently disregard a rule or replace it with its own preferred procedure.

## 11. Future Development Stages

The protocol and the software mechanisms that execute it are expected to mature separately.

The following stages describe the intended direction.

### Phase 1 — Protocol First

Establish and validate the operating rules.

Expected focus:

- Clear agent responsibilities.
- Standard task definitions.
- Consistent instructions and reports.
- Evidence-based completion.
- Controlled Protocol changes.
- Traceable documentation.

### Phase 2 — Semi-Automation

Introduce software support for repetitive and objectively verifiable procedures.

Potential capabilities include:

- Structured task persistence.
- Prompt assembly.
- Context retrieval.
- Command execution controls.
- Build and test orchestration.
- Evidence collection.
- Workflow transition validation.

### Phase 3 — Autonomous PDCA

Progress toward an autonomous development process that can:

- Analyze requirements.
- Plan and decompose work.
- Execute tasks.
- Verify results.
- Identify process weaknesses.
- Propose improvements.
- Resume interrupted work.
- Continue development under controlled permissions and approval boundaries.

Autonomous execution does not imply autonomous authority to change user-approved requirements, permissions, or governing protocols.

These phases are directional goals. Their implementation scope and priorities must be determined through the project's planning and approval processes.

## 12. Relationship to Other Documents

This document must be read together with:

- `docs/ProjectCharter.md`
- `docs/DocumentationGovernance.md`
- `docs/agents/AgentBaseContract.md`
- Applicable role-specific Agent Contracts.
- `docs/architecture/WorkflowSpecification.md`
- `docs/protocol/AIInteractionProtocol.md`
- `docs/protocol/ProtocolEvolution.md`

The Project Charter defines project-wide purpose and principles.

Agent Contracts define agent responsibilities and restrictions.

Documentation Governance defines documentation management and approval procedures.

Workflow Specification defines workflow state and runtime behavior.

AI Interaction Protocol defines the common structure of AI instructions and outputs.

Protocol Evolution defines the controlled process for changing this protocol and related governing AI operating rules.

If a conflict is identified, it must be reported and resolved through the applicable authority and approval process.

---

End of Development Protocol.