# OctoAcme Project Management Docs

Welcome to OctoAcme's project management process documentation. This folder contains lightweight, iterative guides for running projects from initiation through continuous improvement.

## OctoAcme Project Management Overview

OctoAcme follows a structured five-phase project lifecycle designed to balance flexibility with governance:

### Project Lifecycle
1. **Initiation** — Validate business needs and create a Project One-pager that defines the problem statement, success metrics, stakeholders, and initial timeline. Move forward only when success criteria and stakeholder alignment are confirmed.

2. **Planning** — Break work into shippable increments, establish a prioritized backlog with acceptance criteria, identify dependencies and risks, and define the team's Definition of Done. This phase produces a clear roadmap and release plan.

3. **Execution** — Deliver through iterative sprints using small pull requests (≤400 lines), daily standups, and weekly delivery syncs. Run automated tests, linting, and security scans in CI before review. Maintain a project board with clear status tracking.

4. **Release** — Verify pre-release requirements (acceptance criteria met, CI passing, security scans clean, rollback plan documented). Deploy to staging for smoke tests, then production. Run post-deploy verifications and announce to stakeholders.

5. **Close & Retrospective** — Capture learnings through structured retrospectives. Convert action items into project backlog entries with clear owners and due dates. Measure the impact of improvements.

### Core Roles & Responsibilities
- **Project Manager (PM)** — Coordinates delivery, manages schedules, risks, and communications. Ensures transparency and alignment across stakeholders.
- **Product Manager (PdM)** — Defines outcomes, prioritizes the backlog, and measures success through data-driven decisions.
- **Developers** — Design, build, test, and deliver software. Collaborate on estimating, identifying technical risks, and code quality.
- **QA/Testing** — Validate quality and acceptance criteria. Execute manual QA when needed.
- **Stakeholders** — Provide inputs, approvals, and strategic guidance.

### Communication Cadence
- **Daily** — Team standups (15 min) focused on progress, blockers, and dependencies.
- **Weekly** — PM + PdM alignment sync; Delivery team standups; Risk register review.
- **Monthly** — Stakeholder updates and roadmap briefings.
- **Ad-hoc** — Blocker escalation: Team-level → PM → Product Lead → Sponsor.

### Quality & Testing Strategy
- Unit tests for new logic; Integration tests where applicable
- End-to-end smoke tests for critical flows before release
- Security scanning in CI; Manual QA for feature acceptance when needed
- Small, focused PRs with issue links and acceptance criteria
- Require at least one approval and passing CI before merging

### Risk Management
Maintain a Risk Register throughout the project lifecycle:
- **ID** | **Description** | **Impact** | **Likelihood** | **Owner** | **Mitigation Plan** | **Status**

Risks are identified during planning and ongoing execution, assessed, mitigated, and monitored at weekly syncs.

### Continuous Improvement
Hold retrospectives after each sprint, release, or milestone:
- What went well?
- What could be improved?
- 2–3 prioritized action items with clear owners and due dates
- Follow up on previous action items in weekly PM syncs

---

## Process Documents

### Quick Links
- [Project Management Overview](octoacme-project-management-overview.md) — High-level introduction to OctoAcme's approach, roles, and key artifacts.
- [Project Initiation Guide](octoacme-project-initiation.md) — Steps to validate and authorize work, align stakeholders, and create a lightweight plan.
- [Project Planning](octoacme-project-planning.md) — Turn an approved initiative into an actionable plan and backlog for delivery.
- [Execution & Tracking](octoacme-execution-and-tracking.md) — Guidance for managing day-to-day execution and tracking progress toward milestones.
- [Risk Management & Communication](octoacme-risks-and-communication.md) — How to identify, manage, and communicate risks and dependencies.
- [Release & Deployment](octoacme-release-and-deployment.md) — Standardize how OctoAcme releases features to production to reduce risk and improve observability.
- [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md) — Capture learnings and convert them into actionable improvements.
- [Roles & Personas](octoacme-roles-and-personas.md) — Detailed definitions of typical roles and responsibilities used in OctoAcme projects.

---

## How to Use These Docs

### For New Team Members
Start with the **Project Management Overview** for context, then dive into the specific phase (Initiation, Planning, Execution, etc.) that's relevant to your current project.

### For Project Managers
Use this README as the single entry point for process discovery. Reference specific phase guides during kickoffs, planning, and retrospectives. Keep the Risk Register and stakeholder communications up to date.

### For Product Managers
Focus on **Initiation** and **Planning** for defining scope and success metrics. Use **Execution & Tracking** to monitor velocity and progress. Participate in retrospectives to measure impact.

### For Developers
Reference **Execution & Tracking** for branching, PR workflow, and testing requirements. Review **Release & Deployment** before shipping features.

### For Stakeholders
Check the **Risk Management & Communication** guide for update cadences and escalation paths. Review monthly stakeholder briefings and roadmap updates.

---

## Key Principles

- **Customer-first** — Prioritize customer value and usability in all decisions.
- **Iterative delivery** — Deliver small, testable increments rather than large, monolithic releases.
- **Clear ownership** — Every project has a named PM and Product Lead responsible for outcomes.
- **Data-informed decisions** — Measure impact and iterate based on evidence.
- **Psychological safety** — Encourage feedback, learning, and continuous improvement.

---

## Keeping These Docs Current

Process docs should evolve with your team's experiences. When you identify gaps, improvements, or best practices:
1. Create an issue using the **"Add Content to Project Management Process Docs"** template in `.github/ISSUE_TEMPLATE/`.
2. Propose the change with rationale and suggested content.
3. Get stakeholder feedback (if needed) and merge updates collaboratively.
4. Update links in this README if documents are renamed or moved.

---

**Last Updated:** June 2026  
**Maintained By:** OctoAcme Project Management Team
