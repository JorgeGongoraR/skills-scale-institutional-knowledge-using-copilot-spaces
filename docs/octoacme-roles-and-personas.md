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

## Release Managers

### Role Summary
Release Managers coordinate release planning, deployment execution, rollback readiness, and communications for production changes.

### Responsibilities
- Plan release windows and deployment sequences
- Confirm merge, verification, rollback, and communication readiness
- Coordinate deployments and post-deployment checks
- Track release status, issues, and stakeholder timing

### Goals
- Deliver releases with minimal operational risk
- Ensure every release has clear readiness criteria and rollback options
- Provide timely, accurate release information

### Interactions with Existing Roles
- Collaborate with Project Managers on schedules, milestones, and cross-team risks
- Work with Developers to confirm merge readiness and implementation details
- Partner with the QA/Test Lead on verification and release gates
- Coordinate with Product Managers and Support/Operations Leads on release communications, known issues, and customer impact

### Typical Communication
- Release readiness reviews
- Deployment plans and runbooks
- Release status and stakeholder announcements

---

## QA Leads / Test Managers

### Role Summary
QA Leads define the test strategy and quality gates that demonstrate whether work meets acceptance criteria and is safe to release.

### Responsibilities
- Define test approaches, coverage expectations, and quality gates
- Coordinate functional, integration, end-to-end, and regression testing
- Track defects and assess release readiness
- Improve testability and quality practices across the delivery team

### Goals
- Prevent defects from reaching customers
- Make quality status visible and evidence-based
- Ensure acceptance criteria are testable and consistently verified

### Interactions with Existing Roles
- Partner with Developers on testability, automated coverage, and defect resolution
- Work with Product Managers to clarify and validate acceptance criteria
- Support Project Managers by identifying quality risks and testing milestones
- Coordinate with Release Managers on release gates and with Security Leads on security testing

### Typical Communication
- Test plans and quality dashboards
- Defect triage and readiness reviews
- Sprint and release testing updates

---

## Security Leads / Security Engineers

### Role Summary
Security Leads define security requirements, assess threats, and coordinate security reviews and incident escalation.

### Responsibilities
- Define applicable security requirements and controls
- Participate in threat and risk assessments
- Review designs and conduct or coordinate security testing
- Guide remediation and security incident escalation

### Goals
- Reduce security risk throughout delivery
- Ensure controls are designed and implemented consistently
- Provide clear, timely security guidance and escalation

### Interactions with Existing Roles
- Work with Developers on secure implementation and remediation
- Partner with QA Leads on security test coverage and evidence
- Advise Project Managers on security risks and release gates
- Coordinate with Technical/Architecture Leads on secure architecture and with Release Managers on security exceptions

### Typical Communication
- Security reviews and threat models
- Risk and remediation updates
- Security incident and escalation summaries

---

## Scrum Masters / Delivery Facilitators

### Role Summary
Scrum Masters and Delivery Facilitators improve team flow by facilitating ceremonies, removing impediments, and reinforcing agreed delivery practices.

### Responsibilities
- Facilitate standups, planning, reviews, retrospectives, and other agreed ceremonies
- Identify and help remove team-level impediments
- Reinforce working agreements and transparent team practices
- Encourage continuous improvement of flow and delivery health

### Goals
- Improve predictability and team effectiveness
- Reduce avoidable blockers and process friction
- Create a psychologically safe environment for feedback

### Interactions with Existing Roles
- Work with Project Managers on delivery risks, dependencies, and escalations
- Help Developers identify flow constraints and improve collaboration
- Support Product Managers by keeping backlog refinement and priorities visible
- Coordinate with Stakeholders through reviews and demonstrations as needed

### Typical Communication
- Sprint ceremonies and retrospectives
- Impediment lists and delivery observations
- Team working agreements and improvement actions

---

## Business Analysts / Requirements Analysts

### Role Summary
Business Analysts clarify business needs and translate stakeholder requirements into actionable, validated scope.

### Responsibilities
- Analyze stakeholder needs and constraints
- Define requirements and acceptance details with measurable outcomes
- Identify assumptions, dependencies, gaps, and conflicting priorities
- Support validation of delivered solutions

### Goals
- Improve requirement clarity and traceability
- Reduce rework caused by misunderstanding or unclear scope
- Ensure solutions address validated business needs

### Interactions with Existing Roles
- Collaborate with Product Managers on problem statements, prioritization, and success metrics
- Work with Developers on feasibility, scope, and requirement interpretation
- Coordinate with Project Managers on dependencies and requirement decisions
- Validate needs and outcomes with Stakeholder / Customer Representatives

### Typical Communication
- Requirements and process documentation
- Stakeholder interviews and decision sessions
- Refinement, acceptance, and validation reviews

---

## Stakeholder / Customer Representatives

### Role Summary
Stakeholder and Customer Representatives provide decision context, validate requirements, communicate constraints, and share customer feedback.

### Responsibilities
- Represent business, operational, customer, or policy needs
- Participate in priority, scope, and acceptance decisions
- Provide timely feedback on plans and demonstrations
- Communicate constraints and approved decisions to their constituencies

### Goals
- Ensure proposed work reflects real user and business needs
- Improve decision quality through early, informed participation
- Validate that outcomes deliver intended value

### Interactions with Existing Roles
- Work with Product Managers on discovery, prioritization, and outcome validation
- Coordinate approvals and status with Project Managers
- Provide feedback to Developers and QA Leads through demos and acceptance reviews
- Supply domain knowledge to Business Analysts and communicate operational constraints to Support/Operations Leads

### Typical Communication
- Stakeholder updates and decision meetings
- Demos and feedback sessions
- Requirement sign-off and acceptance reviews

---

## Support / Operations Leads

### Role Summary
Support and Operations Leads represent operational readiness, serviceability, monitoring, incident response, and recurring customer impact.

### Responsibilities
- Assess support and operational readiness for new changes
- Define monitoring, runbooks, support documentation, and escalation needs
- Coordinate incident response and operational handoffs
- Aggregate support trends and recurring customer issues

### Goals
- Improve service reliability and supportability
- Ensure teams can operate and support releases effectively
- Reduce response time and recurrence of customer-impacting issues

### Interactions with Existing Roles
- Work with Developers and QA Leads before release to prepare diagnostics, monitoring, and support validation
- Coordinate deployment and rollback activities with Release Managers
- Share customer impact and recurring issues with Product Managers
- Escalate operational and service risks to Project Managers and relevant Security Leads

### Typical Communication
- Operational readiness reviews
- Runbooks and incident reports
- Support trends and service-impact updates

---

## Technical / Architecture Leads

### Role Summary
Technical and Architecture Leads provide technical direction, maintain architectural consistency, and identify integration and scalability risks.

### Responsibilities
- Define or review architecture principles and cross-system designs
- Identify integration, performance, scalability, and maintainability risks
- Guide technical trade-offs and reusable approaches
- Support technical design reviews and major implementation decisions

### Goals
- Maintain a coherent, reliable, and sustainable technical landscape
- Reduce architectural rework and integration surprises
- Improve the quality of technical decisions and documentation

### Interactions with Existing Roles
- Work with Developers on implementation approaches and design reviews
- Coordinate quality strategies with QA Leads
- Partner with Security Leads on security architecture and controls
- Explain trade-offs and dependencies to Product and Project Managers
- Support Release Managers by identifying deployment or rollback constraints in the architecture

### Typical Communication
- Architecture and design reviews
- Technical risk and dependency assessments
- Decision records and implementation guidance

---

## Role Interaction and Accountability Principles

- Each project should identify the roles needed for its scope rather than assign every role to every project.
- Accountability boundaries should be documented in project plans and decision logs.
- Project Managers coordinate delivery; they do not replace role-specific technical, product, quality, security, or operational decisions.
- Product Managers own product outcomes and prioritization; Technical, QA, Security, and Operations Leads provide role-specific decision guidance and evidence.
- Developers remain responsible for implementation quality and should escalate unclear requirements or release, quality, security, and operational risks through the appropriate role.
- Cross-role handoffs should name an owner and expected artifact or decision, especially for release readiness, acceptance, security, support, and incident response.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
