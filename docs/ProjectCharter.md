# Project Charter — LocalLlmCodingAgent

## 1. Project Overview

### 1.1 Project Name

LocalLlmCodingAgent

### 1.2 Purpose

LocalLlmCodingAgent is a locally operated AI coding agent system powered primarily by local Large Language Models (LLMs).

The project aims to provide an autonomous development environment in which AI agents can analyze software projects, plan development tasks, modify source code, execute development tools, investigate defects, validate results, maintain project documentation, and manage development progress.

The system is intended to be independently controlled, maintained, and improved by its user without depending on subscription-based AI coding services for its normal development workflow.

### 1.3 Core Philosophy

The project follows these principles:

1. Local-first operation.
2. User control over development activities and permissions.
3. Explicit separation of agent responsibilities.
4. Evidence-based implementation and verification.
5. Persistent and traceable development state.
6. Reusable architecture and extensibility.
7. Controlled autonomy rather than unrestricted agent execution.

## 2. Project Goals

The project aims to provide the following capabilities:

- Analyze an existing software project and its structure.
- Understand source code, dependencies, documentation, and project conventions.
- Maintain project-specific knowledge for future tasks.
- Analyze user requirements and produce actionable development plans.
- Execute source-code modifications through development tools.
- Build, test, debug, and review software.
- Investigate defects independently from the implementation process.
- Maintain documentation and development history.
- Manage Git operations and development progress.
- Pause execution when user approval or additional information is required.
- Resume interrupted work from a persisted state.
- Verify completion against predefined acceptance criteria.

The long-term objective is to support development tasks from initial requirements through verified completion.

## 3. Non-Goals and Limitations

The project does not aim to:

- Guarantee reasoning quality equivalent to the strongest cloud-based models.
- Eliminate the need for user decisions in ambiguous or high-impact situations.
- Execute arbitrary commands without permission controls.
- Treat LLM-generated statements as verified facts.
- Guarantee that all software defects can be detected automatically.
- Depend on multiple simultaneously running LLM instances.
- Automatically overwrite or discard user changes without authorization.

The system must acknowledge the limitations of its selected local models and compensate where possible through structured workflows, external tools, project knowledge, and verification.

## 4. Operating Principles

### 4.1 Local-First Operation

Normal inference and development operations should be performed locally.

Project source code, private project documents, and development context must not be transmitted to external AI services as part of the normal workflow.

Network access may be required for explicitly permitted operations such as:

- Initial model downloads.
- Package and dependency downloads.
- Access to configured Git remotes.
- Access to explicitly authorized external resources.

External access must be distinguishable from local operations.

The project must not describe itself as completely cost-free. Hardware, electricity, storage, and software licensing may impose costs or restrictions.

### 4.2 User Authority

The user retains ultimate authority over the project.

Agents must stop and request user input when:

- Requirements are ambiguous and materially affect implementation.
- A decision exceeds the agent's assigned authority.
- A potentially destructive operation requires approval.
- A permission boundary is reached.
- A required resource or dependency cannot be safely accessed.
- Conflicting requirements cannot be resolved from existing project documentation.

Agents must not silently reinterpret user requirements to avoid requesting clarification.

### 4.3 Evidence-Based Development

Implementation and completion claims must be supported by evidence.

Examples include:

- Source-code changes.
- Build output.
- Test results.
- Runtime observations.
- Logs.
- Git status and commit identifiers.
- Documentation references.

An agent's assertion that an operation succeeded is not sufficient evidence by itself.

### 4.4 Controlled Autonomy

The system should automate routine development operations while maintaining explicit boundaries around permissions, execution, and completion.

The LLM proposes actions and produces analysis. The runtime and associated tools enforce execution rules, state transitions, and permission checks.

The LLM must not be the sole authority for validating its own permissions or changing protected execution states.

## 5. Agent Organization

The system uses role-separated agents.

### 5.1 Project Manager (PM)

Responsible for:

- Requirement analysis.
- Development planning.
- Task decomposition and assignment.
- Progress management.
- Resolving task dependencies.
- Evaluating task and project completion.

### 5.2 Development Agent

Responsible for:

- Source-code investigation.
- Technical implementation.
- Build and initial testing.
- Debugging implementation issues.
- Applying code corrections.
- Git commit creation.
- Reporting implementation results.

### 5.3 Debugger / Tester Agent

Responsible for:

- Independent test planning and execution.
- Defect reproduction.
- Defect isolation and root-cause investigation.
- Evidence collection.
- Fix recommendations.
- Regression testing.
- Verification of Development Agent corrections.

### 5.4 Review Agent

Responsible for independent review of:

- Architecture and design.
- Implementation quality.
- Requirement compliance.
- Test coverage and verification quality.
- Documentation consistency where assigned.

### 5.5 Documentation Agent

Responsible for:

- Maintaining project documentation.
- Updating specifications, plans, and development records.
- Checking consistency between documentation and verified implementation.
- Maintaining documentation references and traceability.

Detailed responsibilities and permissions are defined in the role-specific agent contracts.

## 6. Development Workflow

The intended development lifecycle is:

1. User requirement intake.
2. Requirement analysis and planning by PM.
3. Documentation and specification preparation.
4. Implementation by Development.
5. Independent verification by Debugger / Tester.
6. Independent review by Review.
7. Documentation synchronization.
8. Completion evaluation by PM.
9. Progression to the next task or final completion.

When defects are found, the relevant task returns to the responsible agent for correction.

The lifecycle may include additional investigation, clarification, or approval stages when required.

The workflow must be implemented as controlled state transitions rather than unrestricted LLM-directed execution.

## 7. Agent Communication and Document Standards

### 7.1 Template-Based Communication

Formal inter-agent instructions, reports, review results, approval requests, and completion reports must be created using the applicable templates under `docs/templates/`.

Templates define the required structure and information exchanged between agents.

Agents must not arbitrarily omit required fields.

When a field is not applicable, it must be explicitly marked as `Not Applicable`.

When information is unknown or not verified, it must be marked as `Unknown` or `Unverified`, as appropriate.

### 7.2 Traceability

Formal work documents should identify relevant information such as:

- Task ID.
- Requesting role.
- Assigned role.
- Related task or requirement.
- Relevant documentation.
- Relevant commit identifiers.
- Current status.
- Evidence and outstanding issues.

### 7.3 Documentation as Project Knowledge

Project documentation is the authoritative source for approved project requirements, design decisions, conventions, and development plans.

Implementation evidence may demonstrate that the current source code differs from the documentation. Such discrepancies must be reported and resolved rather than silently ignored.


### 7.4 AI Development Protocol

AI agents must follow the approved Development Protocol and AI Interaction Protocol when performing development activities.

These protocols define common AI operating procedures, instruction structures, and output requirements.

They supplement this charter and the applicable Agent Contracts.

They do not independently grant permissions, override user authority, or replace runtime enforcement.

The Development Protocol applies to AI agents. It does not impose the same operational procedure on the human user.

AI agents may propose improvements to governing protocols but must not independently approve or activate such changes.

Protocol changes must follow the approval and change-management procedures defined in `docs/protocol/ProtocolEvolution.md`.

## 8. Execution and Security Principles

### 8.1 Command Execution

Development commands must be executed through a controlled execution mechanism.

The intended execution environment must support:

- Working-directory restrictions.
- Command and argument validation.
- Execution timeouts.
- Cancellation.
- Standard output and standard error capture.
- Exit-code reporting.
- Execution history.
- Change inspection.

Where practical, executable paths and arguments should be passed separately instead of constructing unrestricted shell command strings.

### 8.2 File Access

Project access should be limited to explicitly authorized locations.

A project-root restriction alone must not be treated as a complete OS security boundary.

The system must account for the possibility that commands executed with the user's OS permissions may access resources outside the intended project directory.

Stronger isolation mechanisms may be introduced as the architecture evolves.

### 8.3 Dependency Management

Dependency installation and updates must be traceable.

The system should account for:

- Package source.
- Package identity and version.
- License information.
- Dependency changes.
- Potential supply-chain risks.
- Installation scripts and other execution side effects.

### 8.4 Destructive Operations

Potentially destructive actions must be subject to explicit authorization rules.

Agents must not assume that an automatic rollback is safe. Uncommitted user changes must be preserved unless the user explicitly authorizes their removal.

## 9. Git and Remote Operations

Git operations are part of the development workflow.

The intended policy is:

- Git status and diff inspection may be automated.
- Git commits may be created by authorized agents.
- Git Push requires user approval by default.
- A configurable mode may allow automatic Push approval.
- Force Push and other high-risk remote operations remain subject to separate explicit approval.
- Remote names, branches, commits, and affected files must be identified before approval.

The Push policy must be enforced by the execution layer, not merely by prompt instructions.

## 10. State Persistence and Recovery

The system should persist enough information to resume interrupted work safely.

The persisted state should include, where applicable:

- Initial user requirement.
- Approved plan.
- Current task and status.
- Agent assignments.
- Agent reports.
- Relevant document references.
- Changed files.
- Git state and commit identifiers.
- Build and test results.
- Outstanding defects.
- Pending approval requests.
- Execution history.

The system should support controlled pause, resume, cancellation, and failure handling.

An agent must not assume that its previous in-memory context is still available after a restart.

## 11. Completion Criteria

A task or project must not be considered complete solely because an agent reports completion.

Completion evaluation should consider:

1. Requirement and acceptance-criteria satisfaction.
2. Implementation evidence.
3. Build results where applicable.
4. Required test results.
5. Independent verification.
6. Review findings.
7. Documentation consistency.
8. Outstanding issues and known limitations.
9. Required user approvals.

PM is responsible for evaluating the available evidence and reporting completion status.

Unresolved issues must be explicitly disclosed.

## 12. Extensibility

The architecture should allow future expansion without requiring a redesign of the entire system.

Potential areas include:

- Additional agent roles.
- Alternative local LLM providers.
- Project-specific adapters.
- Retrieval-Augmented Generation (RAG).
- Persistent knowledge stores.
- Additional development tools.
- Stronger execution isolation.
- Automated indexing and knowledge updates.

Extensibility must not compromise existing permission boundaries or responsibility separation.

## 13. Project Success Criteria

The project is successful when it can reliably:

- Accept a software development requirement.
- Analyze the target project.
- Produce a structured development plan.
- Execute implementation tasks using controlled tools.
- Independently investigate and verify defects.
- Review implementation and project consistency.
- Maintain traceable documentation and development state.
- Pause for user decisions and resume safely.
- Demonstrate completion using verifiable evidence.

The project should progressively improve its usefulness through architecture, tools, project knowledge, and workflow improvements rather than relying solely on increasing model size.

## 14. Document Authority

This charter defines the project's high-level purpose, principles, and governance.

Detailed agent responsibilities are defined in `docs/agents/`.

Technical architecture is defined in the applicable architecture documentation.

Development priorities and task status are maintained in the project planning documents.

If a conflict is found between this charter and another project document, the conflict must be reported and resolved through an explicit documentation decision. Agents must not silently choose whichever document is more convenient.

AI development operating procedures and interaction conventions are defined in `docs/protocol/`.

These documents supplement the Project Charter and Agent Contracts and must not override their authority.
