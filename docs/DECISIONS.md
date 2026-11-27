\# Educational Platform — Architecture Decision Records



This document records important product and technical decisions.



Decisions marked as Accepted should not be changed without an explicit discussion.



\## ADR-001: Modular Monolith Architecture



\*\*Status:\*\* Accepted



\*\*Decision:\*\*



The application will use a modular monolith architecture.



The system will be deployed as one application with clearly separated functional modules.



\*\*Reason:\*\*



This architecture is sufficient for the MVP, reduces operational complexity, and allows the application to evolve without introducing unnecessary microservices.



\## ADR-002: Technology Stack



\*\*Status:\*\* Accepted



\*\*Decision:\*\*



\- Backend: Laravel (PHP)

\- Frontend: React + TypeScript

\- Application integration: Inertia.js

\- Database: PostgreSQL

\- Styling: Tailwind CSS

\- UI components: shadcn/ui

\- Version control: Git and GitHub Private



\*\*Reason:\*\*



This stack provides a maintainable foundation for a full-stack educational platform.



\## ADR-003: Workspace-Based Multi-Tenancy



\*\*Status:\*\* Accepted



\*\*Decision:\*\*



The workspace is the primary tenant context.



Initially, each teacher receives an individual workspace.



The architecture must support future organizations with multiple teachers and administrators.



Courses and workspace-specific resources belong to a workspace.



\*\*Reason:\*\*



This allows the platform to support individual teachers and organizations without redesigning the entire data model.



\## ADR-004: Separation of User Accounts and Contextual Roles



\*\*Status:\*\* Accepted



\*\*Decision:\*\*



User identity is independent of roles in individual workspaces and courses.



\- Platform administrator permissions are managed at platform level.

\- Teacher and organization permissions are managed through workspace\_members.

\- Student participation is managed through course\_enrollments.



The same user account can have different roles in different contexts.



\*\*Reason:\*\*



A person may teach in one workspace and study in courses belonging to another workspace.



Global teacher/student role flags would unnecessarily restrict this model.



\## ADR-005: Teacher Registration by Invitation



\*\*Status:\*\* Accepted



\*\*Decision:\*\*



Teacher registration is restricted to invitations issued by a platform administrator.



The initial subscription payment is verified manually before an invitation is issued.



Invitations must use secure, expiring, single-use tokens and support revocation.



\*\*Reason:\*\*



The platform initially operates with controlled teacher onboarding and manual subscription verification.



\## ADR-006: Open Student Registration



\*\*Status:\*\* Accepted



\*\*Decision:\*\*



Students can register independently and join courses using an invitation link or access code.



One student account can participate in multiple courses.



Duplicate enrollment must be prevented.



\*\*Reason:\*\*



Students should not need separate accounts for different teachers or courses.



\## ADR-007: Manual Subscription Payments in the MVP



\*\*Status:\*\* Accepted



\*\*Decision:\*\*



Teacher subscriptions are verified manually by a platform administrator.



Online payment integration is postponed.



\*\*Reason:\*\*



Manual processing reduces initial implementation complexity.



\## ADR-008: Student Payments



\*\*Status:\*\* Accepted



\*\*Decision:\*\*



Students do not pay the platform.



Teachers manage their own course access and any external payment arrangements.



The platform does not charge students or deduct payment commissions in the MVP.



\*\*Reason:\*\*



The platform is an educational tool for teachers, not a course marketplace.



\## ADR-009: File Storage Abstraction



\*\*Status:\*\* Accepted



\*\*Decision:\*\*



The application must use a storage abstraction.



\- Local filesystem storage is used during development.

\- S3-compatible object storage is planned for production.



File contents are stored outside PostgreSQL. File metadata and references are stored in the database.



\*\*Reason:\*\*



This allows storage infrastructure to change without rewriting business logic.



\## ADR-010: Course Landing Page



\*\*Status:\*\* Accepted



\*\*Decision:\*\*



The MVP uses one standard course landing page template.



A full visual page builder is not included in the initial scope.



\*\*Reason:\*\*



A consistent template reduces development complexity while providing the essential course information.



\## ADR-011: Subscription Pricing



\*\*Status:\*\* Open



\*\*Current consideration:\*\*



An annual subscription price of 100,000 KZT was mentioned as an initial estimate.



\*\*Decision:\*\*



The final price and subscription plans have not been approved.



Pricing will be evaluated separately using market research, operating costs, and customer needs.



\## ADR-012: Subscription Expiration and Grace Period



\*\*Status:\*\* Open



\*\*Decision required:\*\*



The platform must define what happens when a teacher's subscription expires.



A grace period is planned, but its duration and restrictions have not been decided.



Student access rules must be considered separately.



\## ADR-013: Student Course Access Duration



\*\*Status:\*\* Open



\*\*Decision required:\*\*



The platform must define whether student access:

\- Is unlimited.

\- Expires on a specified date.

\- Depends on the teacher's subscription.

\- Follows another course-specific rule.



No final rule has been approved.



\## ADR-014: Primary Key Strategy



\*\*Status:\*\* Open



\*\*Decision required:\*\*



Choose between BIGINT and UUID identifiers before finalizing database migrations.



The choice must be consistent across the database.



\## ADR-015: Background Processing and Redis



\*\*Status:\*\* Accepted for MVP



\*\*Decision:\*\*



Redis and background workers are not required at the initial setup stage.



They may be introduced when background processing, caching, or other specific requirements justify them.



\## ADR-016: Production Hosting



\*\*Status:\*\* Planned



\*\*Decision:\*\*



The planned production environment is an Ubuntu VPS located in Kazakhstan.



The exact hosting provider and infrastructure configuration have not yet been selected.



\## ADR-017: Database Role Model



\*\*Status:\*\* Accepted



\*\*Decision:\*\*



The users table will not use a global teacher/student role distinction.



The platform-level role field will be reserved for platform administration.



Workspace roles and student course participation will be represented through their respective relationship tables.



\*\*Required documentation update:\*\*



DATABASE.md must reflect this decision.

