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

## QA Leads / Test Managers

### Role Summary
QA Leads own the testing strategy, quality gates, defect management, and release-readiness assessment.

### Responsibilities
- Define the test strategy and traceability approach
- Establish quality gates and acceptance criteria for testing
- Coordinate test execution and defect triage
- Advise teams on release readiness and residual risk

### Goals
- Prevent defects and improve confidence in releases
- Make quality status visible and measurable
- Maintain effective test coverage and reusable test assets

### Interactions with Existing Roles
- Partner with Developers on testability, defect reproduction, and fixes.
- Collaborate with Product Managers to clarify acceptance criteria and expected outcomes.
- Work with Project Managers to communicate quality risks and milestone readiness.
- Provide verification input to Release Managers before and after deployment.

---

## Release Managers

### Role Summary
Release Managers coordinate release planning, deployment activities, rollback readiness, and stakeholder timing.

### Responsibilities
- Plan release windows and deployment sequencing
- Verify that release prerequisites and quality gates are met
- Coordinate deployment and post-deployment checks
- Maintain rollback or mitigation plans and release communications

### Goals
- Deliver releases safely and predictably
- Reduce deployment risk and downtime
- Keep stakeholders informed of release status

### Interactions with Existing Roles
- Align schedules and risks with Project Managers.
- Confirm merge and readiness criteria with Developers.
- Obtain verification and sign-off inputs from QA Leads.
- Coordinate support messaging and known issues with Support/Operations Leads and Product Managers.

---

## Security Leads / Security Engineers

### Role Summary
Security Leads own security requirements, threat assessment, security reviews, and escalation of security risks.

### Responsibilities
- Define applicable security requirements and controls
- Perform or coordinate threat assessments and security reviews
- Assess security findings and recommend mitigations
- Coordinate incident escalation and follow the security incident runbook

### Goals
- Reduce security risk throughout the delivery lifecycle
- Make ownership of security findings clear
- Support secure, compliant releases

### Interactions with Existing Roles
- Guide Developers on secure design and implementation.
- Coordinate security testing with QA Leads.
- Escalate significant risks and release gates to Project Managers and the Sponsor as needed.
- Work with Technical/Architecture Leads on system-wide controls and threat boundaries.

---

## Scrum Masters / Delivery Facilitators

### Role Summary
Scrum Masters facilitate delivery ceremonies, remove team-level impediments, and reinforce agreed working practices.

### Responsibilities
- Facilitate standups, planning, reviews, and retrospectives
- Identify and remove team-level blockers
- Coach teams on flow, prioritization, and working agreements
- Surface delivery risks and cross-team dependencies

### Goals
- Improve team predictability and flow
- Increase collaboration and continuous improvement
- Minimize avoidable impediments and process friction

### Interactions with Existing Roles
- Coordinate delivery risks and dependencies with Project Managers.
- Help Developers refine work, identify blockers, and improve flow.
- Support Product Managers with backlog readiness and discovery of constraints.
- Encourage Stakeholders to participate effectively in reviews and feedback cycles.

---

## Business Analysts / Requirements Analysts

### Role Summary
Business Analysts clarify business needs and translate stakeholder context into actionable requirements that can be validated and delivered.

### Responsibilities
- Gather and analyze stakeholder needs
- Develop and maintain functional and process requirements
- Define assumptions, constraints, dependencies, and acceptance considerations
- Validate that delivered outcomes address the stated need

### Goals
- Improve requirement clarity and completeness
- Reduce rework caused by ambiguous or conflicting needs
- Maintain traceability from business needs to outcomes

### Interactions with Existing Roles
- Collaborate with Product Managers on prioritization, outcomes, and success metrics.
- Clarify feasibility and scope with Developers and Technical/Architecture Leads.
- Gather decisions and sign-off context from Stakeholders.
- Work with Project Managers to maintain dependencies and requirement changes in plans.

---

## Stakeholders / Customer Representatives

### Role Summary
Stakeholders and Customer Representatives provide decision context, validate needs and outcomes, and communicate constraints or feedback.

### Responsibilities
- Define business context and constraints
- Participate in prioritization and milestone decisions
- Review demonstrations and provide timely feedback
- Approve decisions or escalate conflicting needs

### Goals
- Keep project outcomes aligned with customer and business needs
- Improve decision speed and feedback quality
- Maintain clear ownership of approvals

### Interactions with Existing Roles
- Set priorities and validate outcomes with Product Managers.
- Review status, approvals, and major decisions with Project Managers.
- Provide feedback to Developers and QA Leads through demos and acceptance activities.
- Surface operational or support concerns to Support/Operations Leads.

---

## Support / Operations Leads

### Role Summary
Support and Operations Leads represent operational readiness, service supportability, monitoring, and incident response.

### Responsibilities
- Assess operational readiness and support requirements
- Coordinate monitoring, runbooks, escalation, and support coverage
- Prepare support teams for releases and known issues
- Capture recurring customer impact and feed insights into improvement efforts

### Goals
- Improve service readiness and customer experience
- Reduce mean time to detect and recover
- Ensure operational ownership is clear before and after release

### Interactions with Existing Roles
- Partner with Developers and QA Leads on observability, supportability, and testing.
- Coordinate deployment, rollback, and communications with Release Managers.
- Provide operational findings and customer impact to Product Managers.
- Share risk and incident updates with Project Managers and Stakeholders.

---

## Technical / Architecture Leads

### Role Summary
Technical and Architecture Leads provide technical direction, identify integration risks, and maintain architectural quality and consistency.

### Responsibilities
- Define architecture principles and integration approaches
- Review significant technical designs and trade-offs
- Identify cross-system dependencies and technical risks
- Promote maintainable, observable, and secure solutions

### Goals
- Maintain coherent and adaptable technical architecture
- Reduce integration and operational risk
- Improve technical quality and long-term maintainability

### Interactions with Existing Roles
- Guide Developers on implementation patterns, design decisions, and technical trade-offs.
- Coordinate quality and testability strategies with QA Leads.
- Align security boundaries and controls with Security Leads.
- Help Product and Project Managers understand technical impact, dependencies, and sequencing.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
