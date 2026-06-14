# OctoAcme Project Management Docs

This README is the central index for OctoAcme's project management process documents stored in the docs/ folder. It includes a comprehensive summary of our processes and direct links to each document.

## Project Management Processes Overview

### Lifecycle & Core Workflows
OctoAcme follows a structured project lifecycle spanning five phases: **Initiation**, **Planning**, **Execution**, **Release**, and **Close & Retrospective**. 

- **Initiation**: Validates business needs and stakeholder alignment through a lightweight Project One-pager, risk identification, and a go/no-go decision gate.
- **Planning**: Breaks work into shippable increments with prioritized backlogs, acceptance criteria, and a Definition of Done.
- **Execution**: Teams work in time-boxed sprints using a project board (Backlog → Ready → In Progress → In Review → QA → Done). Pull requests follow strict conventions—small PRs (≤400 lines), linked to issues, and requiring at least one approval before merging.
- **Release & Deployment**: Emphasizes pre-deployment verification including smoke tests, security scans, and rollback planning.
- **Retrospectives & Continuous Improvement**: Captures learnings and converts them into actionable improvements with clear owners and due dates.

### Roles, Responsibilities & Communication
OctoAcme defines clear ownership through distinct personas:
- **Project Managers**: Coordinate schedules, risks, and communications
- **Product Managers**: Define outcomes, prioritize backlogs, and measure success
- **Developers**: Implement features while collaborating on design and testability
- **QA/Testing**: Validates quality against acceptance criteria

Communication follows a regular cadence:
- Daily standups (15 minutes) focus on progress and blockers
- Weekly PM-PdM syncs align delivery strategy
- Weekly stakeholder updates provide visibility
- Ad-hoc escalations address urgent issues

Risk escalation follows a structured path: team-level triage in standups → PM escalation to Product Lead → sponsor-level escalation for business-impacting issues.

### Quality Assurance & Risk Management
Quality is embedded throughout execution:
- Unit tests for new logic
- Integration tests where applicable
- End-to-end smoke tests for critical flows before release
- Security scanning in CI pipelines
- Manual QA for feature acceptance when needed

Risk management operates continuously—risks are captured in a register (with ID, description, impact, likelihood, owner, and mitigation plan), reviewed at weekly syncs, and monitored until resolved. A single source of truth keeps stakeholders informed of status, risks, and blockers.

## Documents

- [Project Management Overview](octoacme-project-management-overview.md) — High-level introduction to OctoAcme's approach, roles, and key artifacts
- [Project Initiation Guide](octoacme-project-initiation.md) — Initial steps to validate and authorize work, align stakeholders, and create a lightweight plan
- [Project Planning](octoacme-project-planning.md) — Turn an approved initiative into an actionable plan and backlog for delivery
- [Execution & Tracking](octoacme-execution-and-tracking.md) — Manage day-to-day execution and track progress toward milestones
- [Risks & Communication](octoacme-risks-and-communication.md) — Identify, manage, and communicate risks and dependencies
- [Release & Deployment](octoacme-release-and-deployment.md) — Standardize how OctoAcme releases features to production
- [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md) — Capture learnings and convert them into actionable improvements
- [Roles & Personas](octoacme-roles-and-personas.md) — Define typical roles and responsibilities in OctoAcme projects

## How to Use These Docs

- **Getting Started**: New team members should start with the [Project Management Overview](octoacme-project-management-overview.md) and [Roles & Personas](octoacme-roles-and-personas.md) to understand the framework.
- **Starting a Project**: Follow the [Project Initiation Guide](octoacme-project-initiation.md) to validate and authorize work.
- **Planning Work**: Use the [Project Planning](octoacme-project-planning.md) guide to break down work and create a delivery plan.
- **Day-to-Day Execution**: Reference the [Execution & Tracking](octoacme-execution-and-tracking.md) guide for workflows, quality standards, and reporting.
- **Managing Risk**: Use the [Risks & Communication](octoacme-risks-and-communication.md) guide to identify, escalate, and track risks.
- **Releasing Features**: Follow the [Release & Deployment](octoacme-release-and-deployment.md) checklist for pre-release requirements and deployment steps.
- **Learning & Improving**: Conduct retrospectives using the [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md) guide.

## Contributing to Process Docs

To propose updates or additions to OctoAcme's process documentation:

1. Use the ["Add Content to Project Management Process Docs"](../.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml) issue template
2. Describe the update, rationale, and suggested content
3. Submit for team review and discussion
4. Keep this README updated when new process docs are added or file names change
