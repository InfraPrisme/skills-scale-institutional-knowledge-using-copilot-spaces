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

## UX/UI Designer

### Role Summary
UX/UI Designers own the user experience and interaction design. They translate customer needs and product intent into usable flows, wireframes, and interface specifications.

### Responsibilities
- Research user needs and usability expectations
- Define information architecture, workflows, prototypes, and UI specifications
- Review implementations for interaction and visual consistency
- Incorporate accessibility and usability requirements into acceptance criteria
- Identify UX risks and propose testable design improvements

### Goals
- Improve usability, accessibility, and task completion
- Make product decisions consistent with customer needs
- Reduce rework caused by unclear or unusable designs

### Typical Communication
- Design reviews and usability feedback sessions
- Wireframes, prototypes, design specifications, and interaction notes
- Handoff reviews with Developers and acceptance-criteria reviews with Product Managers

### Interactions with Existing Roles
- With **Product Managers**, UX/UI Designers clarify customer problems, success measures, and trade-offs, and turn validated needs into design requirements.
- With **Project Managers**, they identify design dependencies and review effort and schedule impacts.
- With **Developers**, they define interaction intent, review implementation quality, and resolve design constraints early.

---

## QA/Quality Engineer

### Role Summary
QA/Quality Engineers establish and execute the quality strategy. They validate that acceptance criteria are testable and that delivered increments meet agreed quality standards.

### Responsibilities
- Define test strategy, coverage, and acceptance-validation approach
- Review requirements for testability and missing edge cases
- Create and maintain automated and manual test coverage
- Triage defects and verify fixes before release
- Track quality signals and recommend defect-prevention improvements

### Goals
- Detect defects early and reduce escaped defects
- Keep acceptance criteria measurable and consistently validated
- Improve testability and release confidence

### Typical Communication
- Test plans and defect reports
- Sprint acceptance reviews and quality-risk updates
- Testability reviews with Developers and release-readiness reviews with Project and Product Managers

### Interactions with Existing Roles
- With **Developers**, QA/Quality Engineers partner on test design, automation, reproducible defects, and fixes.
- With **Product Managers**, they clarify acceptance criteria and report whether customer and quality expectations are being met.
- With **Project Managers**, they identify testing dependencies, quality risks, and release blockers.

---

## Release/Delivery Manager

### Role Summary
Release/Delivery Managers coordinate release readiness from planning through deployment and stakeholder communication.

### Responsibilities
- Plan deployment windows and coordinate release dependencies
- Confirm release gates, rollback plans, and mitigation options
- Coordinate staging and production verification
- Prepare release communications and announcements
- Track unresolved release issues and escalate blockers

### Goals
- Deliver releases predictably and with minimal operational disruption
- Maintain clear rollback and recovery options
- Keep stakeholders informed about timing and impact

### Typical Communication
- Release plans and readiness checklists
- Deployment schedules and stakeholder announcements
- Go/no-go reviews with Product, Project, and engineering leads

### Interactions with Existing Roles
- With **Project Managers**, they align scope, milestones, dependencies, risks, and release decisions.
- With **Product Managers**, they confirm business readiness, release scope, messaging, and known trade-offs.
- With **Developers** and operations personnel, they coordinate implementation, verification, rollback, and post-deployment checks.

---

## Site Reliability/Operations Engineer

### Role Summary
Site Reliability/Operations Engineers improve deployability, availability, observability, and incident readiness.

### Responsibilities
- Define monitoring, alerting, capacity, and service-level expectations
- Improve deployment and recovery automation
- Support capacity and operational-readiness reviews
- Coordinate incident response and mitigation
- Capture operational risks and follow-through on corrective actions

### Goals
- Improve service reliability and recovery time
- Make operational risks visible before release
- Establish sustainable ownership of production systems

### Typical Communication
- Operational readiness reviews and runbooks
- Service dashboards and incident updates
- Capacity and incident retrospectives with engineering and Project Managers

### Interactions with Existing Roles
- With **Developers**, they improve observability, deployment automation, and incident fixes.
- With **Project Managers**, they surface operational dependencies and escalation needs.
- With **Product Managers**, they translate reliability and capacity constraints into delivery priorities and service decisions.

---

## Data/Analytics Lead

### Role Summary
Data/Analytics Leads define how project outcomes and product behavior are measured. They ensure instrumented data is trustworthy and usable for decisions.

### Responsibilities
- Translate success metrics into measurable events and reporting needs
- Validate instrumentation and data quality
- Analyze usage, adoption, and outcome data
- Provide evidence for prioritizing improvements and resolving trade-offs
- Communicate findings and limitations to project stakeholders

### Goals
- Ensure decisions are supported by reliable evidence
- Connect delivered work to measurable customer and business outcomes
- Identify improvements that can be validated incrementally

### Typical Communication
- Measurement plans and analytics specifications
- Dashboards, experiment results, and outcome reviews
- Metric-definition reviews with Product, Project, and engineering leads

### Interactions with Existing Roles
- With **Product Managers**, they define success metrics, evaluate hypotheses, and recommend priority changes based on evidence.
- With **Developers** and UX/UI Designers, they specify instrumentation and validate that events and experiments reflect intended behavior.
- With **Project Managers**, they identify measurement dependencies and report progress toward outcomes.

---

## Customer/Support Representative

### Role Summary
Customer/Support Representatives bring customer needs and operational feedback into planning and delivery. They help teams understand real-world impact and support users through changes.

### Responsibilities
- Represent recurring customer needs, questions, and feedback
- Triage customer-impacting issues and communicate severity
- Document support knowledge and common workarounds
- Validate that release messaging and user guidance are usable
- Contribute customer evidence to retrospectives and prioritization

### Goals
- Reduce customer friction and improve issue response
- Keep delivery decisions connected to user impact
- Improve release readiness and customer communication

### Typical Communication
- Customer feedback summaries and issue trends
- Support documentation and release-facing guidance
- Triage and retrospective reviews with Product, Project, and engineering teams

### Interactions with Existing Roles
- With **Product Managers**, they provide customer evidence and help clarify the impact and priority of reported needs.
- With **Project Managers**, they communicate support dependencies, customer-risk escalations, and release communications.
- With **Developers** and UX/UI Designers, they share reproducible issues, workarounds, and feedback on usability and fixes.

---

## Security/Compliance Representative

### Role Summary
Security/Compliance Representatives advise on threats, security requirements, and compliance controls throughout delivery and release.

### Responsibilities
- Participate in threat modeling and security risk reviews
- Define applicable security and compliance requirements
- Review findings, remediation plans, and evidence
- Advise on release gates and exception handling
- Coordinate security incidents and required mitigations

### Goals
- Reduce security and compliance risk during delivery
- Make control and mitigation ownership clear
- Prevent unresolved findings from reaching release without appropriate review

### Typical Communication
- Threat models and compliance control mappings
- Security findings and remediation tracking
- Release-gate and risk reviews with Project Managers and engineering leads

### Interactions with Existing Roles
- With **Developers**, they clarify threat and control requirements, review findings, and agree on practical mitigations.
- With **Project Managers**, they track security dependencies, approvals, and unresolved release risks.
- With **Product Managers**, they explain constraints and trade-offs that affect scope or delivery timing.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

