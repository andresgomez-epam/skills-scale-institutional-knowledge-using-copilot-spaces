# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Release Manager

### Role Summary
Release Managers coordinate release readiness and execution across delivery, quality, security, and operations. They provide a clear owner for deployment windows, release evidence, rollback readiness, and operational communications.

### Responsibilities
- Define and communicate release plans and deployment windows
- Confirm that acceptance criteria, CI checks, security scans, smoke tests, and rollback plans are complete
- Coordinate deployment execution and post-deployment verification
- Decide whether to proceed with or halt a release when release readiness criteria are not met
- Coordinate rollback or mitigation actions with the incident owner and technical teams

### Goals
- Deliver releases predictably with reduced operational risk
- Ensure releases have clear evidence, owners, and rollback options
- Minimize disruption to customers and support teams

### Typical Communication
- Release readiness reviews with Project, Product, Development, QA, and Security roles
- Deployment plans and go/no-go updates
- Release announcements and post-deployment summaries

### Interactions with Existing Roles
- Works with **Project Managers** to align release schedules, risks, dependencies, and stakeholder communications.
- Works with **Developers** to confirm merged changes, deployment artifacts, and technical rollback options.
- Works with **QA/Testing** to verify acceptance evidence and smoke-test results.
- Works with **Product Managers** to confirm scope and communicate launch implications.
- Coordinates with **Stakeholders** and support teams on timing, known issues, and customer communications.

---

## Security Lead

### Role Summary
Security Leads establish security requirements and oversight for projects, helping teams identify and address risks throughout delivery and respond effectively to security incidents.

### Responsibilities
- Define applicable security requirements and threat considerations
- Review high-risk designs, dependencies, and releases
- Provide guidance on secure implementation and remediation
- Coordinate security incident triage and escalation
- Track required security actions to completion

### Goals
- Reduce security exposure and avoidable vulnerabilities
- Make security responsibilities and escalation paths clear
- Build secure practices into normal delivery workflows

### Typical Communication
- Security design reviews and risk assessments
- Secure implementation guidance to engineering teams
- Security incident updates and escalation decisions

### Interactions with Existing Roles
- Advises **Developers** on secure design, implementation, and remediation.
- Partners with **Project Managers** to document security risks and ensure mitigation owners and deadlines are clear.
- Works with **QA/Testing** on security validation and evidence.
- Works with **Release Managers** to set release gates and assess high-risk changes.
- Supports **Product Managers** and **Stakeholders** with risk trade-offs and incident communications.

---

## UX/Design Lead

### Role Summary
UX/Design Leads represent customer needs in product decisions and ensure solutions are usable, accessible, coherent, and aligned with validated design principles.

### Responsibilities
- Translate customer needs and research findings into experience requirements
- Create and validate flows, prototypes, and design specifications
- Define usability and accessibility expectations
- Facilitate design reviews and resolve cross-functional trade-offs
- Validate designs against user feedback and product outcomes

### Goals
- Improve usability and customer satisfaction
- Reduce rework caused by unclear or unvalidated experiences
- Create consistent, accessible product interactions

### Typical Communication
- Discovery and design reviews
- Research findings and validated prototypes
- Handoffs and implementation clarification

### Interactions with Existing Roles
- Partners with **Product Managers** to translate outcomes into prioritized experience requirements.
- Works with **Developers** to confirm technical feasibility and clarify implementation details.
- Works with **QA/Testing** to define usability and acceptance checks.
- Provides **Project Managers** with design dependencies, milestones, and risks.
- Presents validated options and recommendations to **Stakeholders**.

---

## Business Analyst / Requirements Lead

### Role Summary
Business Analysts clarify business needs, requirements, and process impacts, maintaining traceability from stakeholder needs to delivery acceptance criteria.

### Responsibilities
- Gather, analyze, and document business requirements
- Map affected processes, systems, and stakeholder needs
- Maintain traceability between requirements, backlog items, and acceptance criteria
- Clarify ambiguity and document decisions or assumptions
- Support impact, scope, and change analysis

### Goals
- Improve requirement clarity and completeness
- Reduce scope ambiguity and avoidable rework
- Keep implementation connected to measurable business needs

### Typical Communication
- Requirements workshops and process reviews
- Traceability matrices and decision logs
- Backlog refinement and acceptance-criteria clarification

### Interactions with Existing Roles
- Works with **Product Managers** to refine scope, value, and prioritization.
- Works with **Project Managers** to identify scope, process, resource, and cross-team dependencies.
- Supports **Developers** by clarifying business rules and edge cases.
- Partners with **QA/Testing** to ensure acceptance criteria cover requirements and process impacts.
- Coordinates with **Stakeholders** to validate needs, assumptions, and decisions.

---

## Data Analyst / Data Lead

### Role Summary
Data Analysts or Data Leads define how product outcomes and project health are measured, ensuring the team captures reliable, actionable evidence.

### Responsibilities
- Define success metrics, reporting requirements, and instrumentation needs
- Specify data definitions and quality expectations
- Analyze delivery, adoption, quality, or operational outcomes
- Recommend measurement changes and data-quality improvements
- Communicate findings and limitations clearly

### Goals
- Enable evidence-based decisions
- Improve measurement accuracy and observability
- Connect delivered work to customer and business outcomes

### Typical Communication
- Metric definitions and measurement plans
- Dashboards and analysis summaries
- Experiment and outcome reviews

### Interactions with Existing Roles
- Partners with **Product Managers** to define success metrics and interpret outcomes.
- Works with **Developers** to implement tracking and observability requirements.
- Provides **Project Managers** with delivery and quality indicators for plans and status reports.
- Supports **QA/Testing** with data-quality and validation expectations.
- Presents evidence and limitations to **Stakeholders**.

---

## Support / Customer Operations Representative

### Role Summary
Support and Customer Operations Representatives represent customer readiness, operational impact, and support knowledge throughout planning, release, and incident response.

### Responsibilities
- Identify customer impacts, known issues, and support needs
- Prepare support documentation, scripts, escalation paths, and training
- Coordinate release communications and feedback from customers
- Participate in defect triage and customer-impact assessment
- Surface recurring issues and improvement opportunities

### Goals
- Improve customer readiness and service continuity
- Accelerate accurate customer communications
- Reduce avoidable support volume and repeat incidents

### Typical Communication
- Release-readiness reviews and support briefings
- Known-issue and customer-impact summaries
- Incident updates and customer feedback

### Interactions with Existing Roles
- Works with **Product Managers** to communicate customer feedback and prioritize recurring pain points.
- Partners with **Release Managers** on launch readiness, known issues, and announcements.
- Supports **Developers** and **QA/Testing** with reproducible defects and customer-impact context.
- Provides **Project Managers** and **Stakeholders** with operational and customer-readiness risks.

---

## Technical Program Manager

### Role Summary
Technical Program Managers coordinate complex, cross-team technical initiatives. They create alignment across dependencies, milestones, integrations, and technical escalation paths while complementing the Project Manager's delivery coordination.

### Responsibilities
- Map cross-team technical dependencies and integration sequences
- Coordinate technical milestones, plans, and program-level risks
- Facilitate cross-team technical decisions and escalation
- Track interdependent commitments and operational readiness
- Maintain program-level visibility for leaders and delivery teams

### Goals
- Reduce cross-team integration failures and delays
- Make complex dependency ownership and escalation paths explicit
- Align technical delivery with business and product milestones

### Typical Communication
- Cross-team dependency reviews and technical milestone updates
- Integration plans and program risk summaries
- Escalation and decision forums

### Interactions with Existing Roles
- Works with **Project Managers** to align program plans, milestone risks, and stakeholder reporting.
- Coordinates with **Developers** and engineering leadership on sequencing, technical decisions, and dependencies.
- Partners with **Product Managers** on scope, trade-offs, and program outcomes.
- Aligns **QA/Testing**, **Security**, **Release**, and support readiness across participating teams.
- Escalates unresolved cross-team risks to **Stakeholders** and accountable leaders.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

