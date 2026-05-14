# OctoAcme Project Management Documentation

Welcome to the OctoAcme Project Management Docs—your complete guide to delivering projects consistently and effectively.

## OctoAcme's Project Management Approach

OctoAcme follows five core principles:
- **Customer-first**: Prioritize customer value and usability
- **Iterative delivery**: Deliver small, testable increments
- **Clear ownership**: Named PM and Product Lead for each project
- **Data-informed**: Measure impact and iterate based on evidence
- **Psychological safety**: Encourage feedback and learning

The project lifecycle spans five phases: **Initiation** → **Planning** → **Execution** → **Release** → **Close & Retrospective**.

## How OctoAcme Runs Projects

OctoAcme follows a structured, lifecycle-based approach to project management that emphasizes customer value, iterative delivery, and clear ownership. The organization applies five core principles—customer-first focus, iterative delivery, clear ownership, data-informed decisions, and psychological safety—across all cross-functional projects. The project lifecycle is divided into five distinct phases: Initiation (validating business need and stakeholder alignment), Planning (turning approved initiatives into actionable backlogs), Execution (day-to-day delivery with regular reviews), Release (standardized deployment with rollback safeguards), and Retrospectives (capturing learnings for continuous improvement). Each project is led by a named Project Manager who coordinates delivery and communications, working closely with a Product Manager who owns outcomes and success metrics. This dual-leadership model ensures both operational efficiency and strategic alignment.

Core workflows are grounded in lightweight but structured artifacts and regular touchpoints. During planning, teams create prioritized backlogs with clear acceptance criteria, estimate work using T-shirt sizing or story points, and document the Definition of Done. Execution relies on a pull-request-based development workflow with small, reviewable changes (≤400 lines when possible), automated CI testing and security scanning, and a project board with columns for Backlog, Ready, In Progress, In Review, QA, and Done. The team maintains a consistent rhythm of daily standups (15 min), weekly delivery syncs to surface risks and progress, and sprint or milestone-based demos. Quality assurance is integrated throughout the cycle, with unit tests for new logic, integration tests where applicable, end-to-end smoke tests before release, and manual QA for feature acceptance when needed.

Risk management and transparent communication are embedded into OctoAcme's culture. The organization maintains a Risk Register that tracks potential issues by ID, description, impact, probability, owner, and mitigation status, reviewed weekly during syncs. Escalation follows a clear path from team-level triage in standups, to PM escalation with Product Leads and dependent teams, to sponsor-level involvement for business-impacting issues. Stakeholder communication uses templates for weekly status updates (progress, next steps, risks, decisions needed) and incident reports, with a monthly cadence for broader updates. Pre-release requirements include passing CI and security scans, drafted release notes, and a documented rollback plan, ensuring that deployments to production are controlled and observable. This systematic approach to risk, quality, and communication reduces single-person dependency, accelerates onboarding, and enables the organization to deliver consistently and confidently.

## Documentation Index

| Phase | Document | Purpose |
|-------|----------|---------|
| Overview | [OctoAcme Project Management Overview](./octoacme-project-management-overview.md) | High-level introduction to roles, artifacts, and lifecycle |
| Initiation | [Project Initiation Guide](./octoacme-project-initiation.md) | Validate business need, align stakeholders, create one-pager |
| Planning | [Project Planning](./octoacme-project-planning.md) | Break work into shippable increments, identify risks |
| Execution | [Execution & Tracking](./octoacme-execution-and-tracking.md) | Day-to-day delivery, testing, quality gates, escalation |
| Risk & Communication | [Risk Management & Communication](./octoacme-risks-and-communication.md) | Identify and manage risks, stakeholder updates |
| Release | [Release & Deployment Guide](./octoacme-release-and-deployment.md) | Standardized release process and deployment checklist |
| Close | [Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md) | Capture learnings and convert to action items |
| Reference | [Roles & Personas](./octoacme-roles-and-personas.md) | Detailed role definitions and responsibilities |

## Key Roles at a Glance

- **Project Manager (PM)**: Coordinates schedules, risks, and team communications. Creates and maintains project plans, manages dependencies and resource constraints, and ensures consistent documentation and status reporting.
- **Product Manager (PdM)**: Defines outcomes, prioritizes backlog, and measures success. Owns product vision, validates solutions through research and metrics, and collaborates on strategic trade-offs.
- **Developers**: Implement features, collaborate on design and quality. Write and maintain tests, participate in code reviews, and help identify technical risks.
- **QA/Testing**: Validate acceptance criteria and quality standards. Ensure quality gates are met before release and coordinate manual acceptance testing.

## Quick Start for New Team Members

1. **Start here**: Read [OctoAcme Project Management Overview](./octoacme-project-management-overview.md) for a high-level understanding of roles, artifacts, and the project lifecycle.
2. **Understand your role**: Review the [Roles & Personas](./octoacme-roles-and-personas.md) document to see your responsibilities and typical communication patterns.
3. **Navigate by phase**: Use the Documentation Index above to find guidance for your current project phase.
4. **Keep references handy**: Bookmark the checklists and templates in each phase guide for quick reference.

## Using These Docs with Copilot Spaces

These process documents are designed to work with Copilot Spaces to provide context-specific assistance for your projects:

- **Add to your Copilot Space**: Attach the relevant process documents to your Copilot Space to get role-specific guidance and process-aware recommendations.
- **Grounding context**: The docs serve as a structured knowledge base that helps Copilot understand OctoAcme's approach, terminology, and best practices.
- **Consistency**: By grounding Copilot in these shared processes, you ensure all team members get aligned guidance regardless of when or how they access it.

See the `.github/ISSUE_TEMPLATE/` folder for templates to request updates and improvements to these process docs.

## Contributing to Process Documentation

Have a process improvement or update to suggest? Open an issue using the "Add Content to Project Management Process Docs" template in `.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml`. Your feedback helps us keep these docs current and valuable for the entire team.
