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

## Delivery Lead

### Role Summary
Delivery Leads orchestrate cross-team delivery activities and maintain momentum toward milestones. They focus on execution logistics, timeline management, and removing blockers.

### Responsibilities
- Coordinate cross-team delivery activities and dependencies
- Maintain sprint/milestone timelines and track progress
- Facilitate dependency tracking and escalate blockers
- Run delivery-focused standups and execution ceremonies
- Ensure all teams are aligned on priorities and handoffs

### Goals
- Keep delivery on track and predictable
- Minimize delays caused by cross-team coordination friction
- Maintain visibility into critical path and at-risk deliverables

### Interactions
- Works closely with **Project Manager** and **Product Manager** to translate priorities into delivery schedules
- Escalates risks and blockers to **Project Manager** for resolution
- Coordinates with **Developers**, **QA**, and **Engineering Manager** for readiness and capacity confirmation
- Partners with **Release Engineer** on deployment readiness and rollout planning

---

## Engineering Manager

### Role Summary
Engineering Managers provide technical and people leadership for delivery teams. They balance capacity planning, technical health, team development, and project execution.

### Responsibilities
- Provide technical and people leadership for the delivery team
- Manage team capacity, skills growth, and performance
- Prioritize technical debt and system health improvements
- Mentor team members and support career development
- Contribute to design and architectural decisions

### Goals
- Build a high-performing, sustainable engineering team
- Maintain code quality and system reliability
- Reduce team burnout and improve retention

### Interactions
- Collaborates with **Project Manager** on resourcing, capacity trade-offs, and technical risk mitigation
- Partners with **Developers** on design reviews, code quality, and on-call rotations
- Works with **Product Manager** to balance feature delivery with technical health
- Coordinates with **Security Engineer** on security reviews and compliance standards

---

## UX Researcher / Designer

### Role Summary
UX Researchers and Designers validate that solutions meet user needs and are usable. They conduct research, produce designs, and define usability acceptance criteria.

### Responsibilities
- Conduct user research and validate feature concepts
- Produce mockups, prototypes, and design specifications
- Define usability acceptance criteria and testing plans
- Participate in design reviews and code reviews for UX impact
- Analyze user feedback and iterate on designs

### Goals
- Ensure solutions are user-centered and meet usability standards
- Reduce rework caused by poor UX decisions
- Build empathy and customer focus across the team

### Interactions
- Works closely with **Product Manager** to shape requirements and validate prioritization
- Hands off designs to **Developers** with clear acceptance criteria
- Participates in **QA** testing and acceptance validation
- Partners with **Data Analyst** to measure design and UX impact

---

## Security Engineer

### Role Summary
Security Engineers define and validate security requirements, conduct threat analysis, and ensure compliance throughout the project lifecycle.

### Responsibilities
- Define security requirements and threat models for new features
- Conduct security reviews of architecture and code
- Run threat modeling and risk assessments
- Validate CI security scans and address vulnerabilities
- Advise on compliance and data protection standards

### Goals
- Build security into projects from the start (shift-left)
- Reduce security debt and compliance risk
- Empower teams to make secure design decisions

### Interactions
- Advises **Developers** and **Product Manager** on security best practices and compliance requirements
- Participates in design and code reviews to catch security issues early
- Coordinates with **Release Engineer** during deployments to validate security controls
- Escalates high-severity security issues to Security on-call and incident response

---

## Release / Build Engineer

### Role Summary
Release and Build Engineers maintain CI/CD pipelines, manage release processes, and ensure reliable deployments. They enable safe, automated delivery to production.

### Responsibilities
- Design and maintain CI/CD pipelines and automation
- Manage release processes, versioning, and deployment windows
- Run staging validations and smoke tests before production deployment
- Document and maintain rollback and recovery procedures
- Monitor deployment health and post-deploy metrics

### Goals
- Enable fast, reliable, and repeatable deployments
- Reduce deployment-related incidents and mean time to recovery (MTTR)
- Minimize manual steps and human error in release processes

### Interactions
- Works with **Developers** and **QA** to ensure release readiness and test coverage
- Coordinates with **Project Manager** and **Delivery Lead** on deployment windows and schedules
- Partners with **Engineering Manager** on on-call and incident response playbooks
- Collaborates with **Security Engineer** to validate security controls in production

---

## Data Analyst

### Role Summary
Data Analysts define success metrics, instrument systems, and produce dashboards and insights. They provide data-driven evidence for decision-making.

### Responsibilities
- Define success metrics and key performance indicators (KPIs)
- Instrument systems and events to collect relevant data
- Produce dashboards and analytics for visibility
- Conduct post-release analysis and impact measurement
- Identify trends and recommend data-driven improvements

### Goals
- Provide objective evidence of feature and project success
- Enable data-informed decision-making across the organization
- Reduce reliance on gut feel and anecdotal feedback

### Interactions
- Partners with **Product Manager** to define success metrics and validate prioritization
- Provides data to **Developers** for debugging, performance analysis, and feature health monitoring
- Shares insights with **Project Manager** for status updates and risk assessment
- Works with **Community / Support Liaison** to surface customer-facing signals and support trends

---

## Community / Support Liaison

### Role Summary
Community and Support Liaisons represent customer-facing feedback and support signals to the product and delivery teams. They amplify the voice of the customer and coordinate external communications.

### Responsibilities
- Triage and escalate customer feedback and support signals
- Identify customer pain points and feature requests
- Coordinate release announcements and customer communications
- Participate in user research and customer interviews
- Represent support and customer success in planning meetings

### Goals
- Ensure customer needs drive prioritization and decision-making
- Reduce support load through better feature design and communication
- Build strong customer relationships and satisfaction

### Interactions
- Feeds customer issues and priorities to **Product Manager** and **Project Manager** for backlog prioritization
- Works with **Release Engineer** and **Project Manager** on announcement cadence and migration planning
- Partners with **UX Researcher** to validate designs against real customer needs
- Shares customer sentiment and support metrics with **Data Analyst** for trending analysis

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- When planning work, ensure all relevant personas are identified and their responsibilities are clear.
- Use the interaction patterns to anticipate handoffs and communication needs.
