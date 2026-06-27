# OctoAcme Project Management Docs

This README provides a brief summary of OctoAcme's project management processes and direct links to the detailed documents in this repository's docs/ folder.

## What OctoAcme focuses on

OctoAcme operates a structured, lifecycle-driven project management approach centered on five core phases: **Initiation, Planning, Execution, Release, and Retrospective**. Each phase has defined artifacts, checklists, and decision gates to ensure alignment and reduce risk. The organization prioritizes:

- **Customer-first delivery** and data-informed decision making
- **Iterative delivery** with clear acceptance criteria and definition of done
- **Clear ownership**: PM + Product Manager, with defined developer and QA responsibilities
- **Regular cadences**: daily standups (15 min), weekly delivery syncs, demos, and retrospective-driven improvements
- **Embedded quality and risk management** throughout execution (unit/integration tests, CI with security scanning, risk registers)

## Core Roles & Responsibilities

- **Developers**: Implement features and fixes, write tests, participate in design and code reviews, help identify technical risks
- **Product Managers**: Define what should be built, prioritize the backlog, validate solutions, measure impact
- **Project Managers**: Coordinate delivery, manage schedules and risks, facilitate meetings, ensure transparency
- **QA/Testing**: Validate quality and acceptance criteria, ensure feature acceptance
- **Stakeholders**: Provide inputs, approvals, and feedback on priorities

Communication is intentional and rhythmic: daily standups surface blockers, weekly syncs align PM and PdM on progress and risks, and monthly stakeholder updates keep sponsors informed.

## Key Workflows & Artifacts

- **Project Charter / One-pager**: Problem statement, goals, success metrics, stakeholders, timeline, risks, and team
- **Backlog & Sprint Planning**: Prioritized work with acceptance criteria, estimates, and clear ownership
- **Project Board**: Kanban-style tracking (Backlog → Ready → In Progress → In Review → QA → Done)
- **Risk Register**: Tracks ID, description, impact, likelihood, owner, and mitigation for each risk
- **Release Plan**: Deployment window, smoke tests, rollback plan, and post-deploy verification
- **Retrospective Notes**: Captures learnings and generates 2–3 prioritized action items with owners and due dates

## Quality & Testing Standards

- Unit tests for new logic and integration tests where applicable
- Automated CI with linting and security scanning before merge
- Small PRs (≤400 lines) with linked issues and acceptance criteria
- Require at least one approval before merging
- End-to-end smoke tests for critical flows before release
- Manual QA for feature acceptance when needed

## Links to detailed process docs

- [Project Management Overview](octoacme-project-management-overview.md) — Concise introduction to OctoAcme's approach, roles, and key artifacts
- [Project Initiation Guide](octoacme-project-initiation.md) — Steps to validate, authorize work, align stakeholders, and create a lightweight plan
- [Project Planning](octoacme-project-planning.md) — Turn an approved initiative into an actionable plan and backlog for delivery
- [Execution & Tracking](octoacme-execution-and-tracking.md) — Manage day-to-day execution, track progress toward milestones, and escalate blockers
- [Risks & Communication](octoacme-risks-and-communication.md) — Identify, manage, and communicate risks and dependencies; escalation paths
- [Release & Deployment Guide](octoacme-release-and-deployment.md) — Standardize how features are released to production with reduced risk and improved observability
- [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md) — Capture learnings and convert them into actionable improvements
- [Roles & Personas](octoacme-roles-and-personas.md) — Detailed role descriptions and responsibilities for project team members

## How to use these docs

- **Start here**: Use this README as the entry point for understanding OctoAcme's processes
- **Onboarding**: Share this README with new team members and stakeholders to speed up understanding
- **Process references**: Each detailed doc covers specific phases or aspects of project delivery
- **Proposing updates**: If you have suggestions or want to update existing content, use the ["Add Content to Project Management Process Docs"](../.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml) issue template

## Continuous Improvement

These docs are living artifacts. As processes evolve or gaps are identified, the team uses the issue template above to propose and review updates. All changes are captured in version control and communicated to stakeholders.
