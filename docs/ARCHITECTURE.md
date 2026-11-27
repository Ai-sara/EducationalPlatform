\# Educational Platform — Architecture



\## 1. Architecture Overview



The application follows a modular monolith architecture.



The system is built as one deployable application with clearly separated functional modules.



The architecture uses:



\- Laravel — backend application.

\- React + TypeScript — frontend interface.

\- Inertia.js — communication between Laravel and React.

\- PostgreSQL — relational database.

\- Tailwind CSS — styling.

\- shadcn/ui — reusable interface components.

\- GitHub — source code version control.



The application does not require microservices for the MVP.



\## 2. High-Level Application Structure



The application consists of the following logical layers:



\### 2.1 Presentation Layer



Responsible for the user interface.



Technologies:

\- React.

\- TypeScript.

\- Inertia.js.

\- Tailwind CSS.

\- shadcn/ui.



Responsibilities:

\- Display pages and components.

\- Handle user interactions.

\- Display validation errors and notifications.

\- Submit user actions to the backend.

\- Present data returned by Laravel.



\### 2.2 Application Layer



Responsible for application workflows and business operations.



Technology:

\- Laravel.



Responsibilities:

\- Process requests.

\- Validate input.

\- Apply business rules.

\- Coordinate operations between modules.

\- Enforce authorization.

\- Return responses through Inertia.js.



\### 2.3 Domain and Business Logic



Contains the rules governing platform functionality.



Main domains:

\- Authentication and users.

\- Workspaces and memberships.

\- Subscriptions.

\- Courses.

\- Course structure and content.

\- Enrollments.

\- Tests and assignments.

\- Submissions and grading.

\- Notifications.

\- Analytics.

\- File management.



Business rules should not depend directly on frontend components.



\### 2.4 Data Layer



Responsible for persistent data storage.



Technology:

\- PostgreSQL.



Laravel communicates with PostgreSQL through Eloquent ORM and database queries.



The database stores:

\- Users.

\- Workspaces.

\- Memberships.

\- Courses.

\- Lessons and content blocks.

\- Enrollments.

\- Tests and assignments.

\- Submissions and results.

\- Subscriptions.

\- Notifications.

\- Audit records.



\### 2.5 File Storage Layer



File storage is separated from application business logic through a storage abstraction.



Development:

\- Local filesystem storage.



Production:

\- S3-compatible object storage.



The application stores file metadata and storage references in PostgreSQL. File contents are stored in the configured storage system.



\## 3. Multi-Tenant Architecture



The platform uses a workspace-based multi-tenant model.



A workspace is the main boundary for teacher and organization data.



\### 3.1 Workspace Ownership



\- Every course belongs to a workspace.

\- Workspace members have assigned roles.

\- A teacher initially operates an individual workspace.

\- Future organizations can have multiple teachers and administrators in one workspace.

\- Students are independent users who can enroll in courses from different workspaces.



\### 3.2 Tenant Isolation



All workspace-specific operations must verify workspace membership and permissions on the server.



The system must prevent:

\- Access to another workspace's courses.

\- Access to another workspace's student records.

\- Unauthorized access to private files.

\- Modification of resources by changing request identifiers.

\- Unauthorized access to submissions and grades.



Frontend restrictions alone are not sufficient for security.



Authorization must be enforced in Laravel.



\## 4. User and Permission Architecture



The system distinguishes between platform-level roles and workspace-level permissions.



\### Platform-level role



\- Platform administrator.



\### Workspace-level roles



\- Workspace owner.

\- Teacher.

\- Future organization administrator or additional teacher.



\### Student access



Students participate in courses through course enrollments.



A student account is not owned by a single course or workspace.



Permissions must be checked according to the resource, user's role, and workspace membership.



\## 5. Main Application Modules



The application is divided into functional modules.



\### 5.1 Authentication Module



Responsibilities:

\- Registration.

\- Login and logout.

\- Password recovery.

\- Invitation validation.

\- Session management.



\### 5.2 User Module



Responsibilities:

\- User profiles.

\- User information.

\- Platform-level role management.



\### 5.3 Workspace Module



Responsibilities:

\- Workspace creation and management.

\- Workspace membership.

\- Workspace roles.

\- Workspace settings.

\- Workspace-level access control.



\### 5.4 Subscription Module



Responsibilities:

\- Subscription plans.

\- Teacher subscriptions.

\- Subscription status.

\- Manual payment verification.

\- Subscription limits.



\### 5.5 Course Module



Responsibilities:

\- Course creation and management.

\- Course publication.

\- Course landing pages.

\- Course access settings.

\- Course duplication and archiving.



\### 5.6 Course Content Module



Responsibilities:

\- Modules.

\- Lessons.

\- Content blocks.

\- Content ordering.

\- Lesson preview.



\### 5.7 Enrollment Module



Responsibilities:

\- Course invitations.

\- Course access codes.

\- Student enrollment.

\- Enrollment status.

\- Student removal.



\### 5.8 Assessment Module



Responsibilities:

\- Tests.

\- Test questions.

\- Test attempts.

\- Assignments.

\- Student submissions.

\- Grading and feedback.



\### 5.9 Analytics Module



Responsibilities:

\- Course statistics.

\- Student progress.

\- Test results.

\- Assignment statistics.



\### 5.10 File Module



Responsibilities:

\- File uploads.

\- File metadata.

\- Storage quotas.

\- Access permissions.

\- File deletion.



\### 5.11 Notification Module



Responsibilities:

\- In-app notifications.

\- Notification records.

\- Event-based notifications.



Additional delivery channels may be implemented later.



\### 5.12 Administration Module



Responsibilities:

\- Platform user management.

\- Workspace management.

\- Invitations.

\- Payments.

\- Plans and limits.

\- Audit logs.

\- Support operations.



\## 6. Frontend Architecture



The frontend is built with React and TypeScript.



The interface is organized into reusable components and pages.



Main interface areas:

\- Public website.

\- Authentication pages.

\- Teacher workspace.

\- Student interface.

\- Administration panel.



Frontend responsibilities:

\- Render pages.

\- Manage local interface state.

\- Submit forms.

\- Display validation results.

\- Provide reusable UI components.

\- Adapt layouts to desktop and mobile screens.



Business-critical rules and permissions must remain on the backend.



\## 7. Backend Architecture



Laravel is responsible for application processing.



The backend handles:

\- Routing.

\- Authentication.

\- Authorization.

\- Validation.

\- Business logic.

\- Database operations.

\- File access.

\- Notifications.

\- Application responses.



Controllers should coordinate requests and delegate business operations to appropriate application logic.



Complex business rules should not accumulate inside large controllers.



\## 8. Database Architecture



PostgreSQL is the primary relational database.



The database follows a relational model with explicit primary keys, foreign keys, indexes, and constraints.



Important relationships:



\- A user can belong to multiple workspaces.

\- A workspace can have multiple members.

\- A workspace can contain multiple courses.

\- A course contains modules.

\- A module contains lessons.

\- A lesson contains ordered content blocks.

\- A student can enroll in multiple courses.

\- A course can have multiple students.

\- Assignments can have multiple submissions.

\- Tests can have multiple questions and attempts.



Detailed tables, fields, constraints, and indexes are defined in DATABASE.md.



\## 9. File Storage Architecture



Files are stored separately from relational database records.



The database stores metadata such as:

\- Original filename.

\- Storage path or key.

\- MIME type.

\- File size.

\- Owner.

\- Workspace association.

\- Related resource.

\- Upload date.



Access to private files must be authorized by Laravel.



The storage implementation must be replaceable without changing business logic.



\## 10. Security Architecture



Security requirements:



\- Secure password hashing.

\- Server-side authorization.

\- Workspace-level data isolation.

\- Request validation.

\- Protection against unauthorized file access.

\- Secure invitation tokens.

\- Session security.

\- Protection against common web vulnerabilities.

\- Audit logging for important administrative actions.



Sensitive operations must be checked on the backend.



\## 11. Background Processing and Caching



The initial implementation should avoid unnecessary infrastructure.



Redis and background workers may be introduced when required for:

\- Email delivery.

\- Large file processing.

\- Heavy background tasks.

\- Caching.

\- Scheduled operations.



The initial MVP does not require Redis unless a specific implementation need is identified.



\## 12. Deployment Architecture



Planned production environment:



\- Ubuntu VPS located in Kazakhstan.

\- Laravel application.

\- React frontend assets.

\- PostgreSQL database.

\- S3-compatible file storage.

\- HTTPS.

\- Automated backups.



Development and production environments must use separate configuration and credentials.



Secrets must not be committed to Git.



\## 13. Testing Strategy



Testing should cover critical business workflows.



Priority areas:

\- Authentication.

\- Invitation validation.

\- Workspace isolation.

\- Authorization.

\- Course management.

\- Student enrollment.

\- Test evaluation.

\- Assignment submission.

\- Grading.

\- Private file access.



Backend tests should verify that users cannot access resources outside their permissions.



\## 14. Architecture Principles



\- Modular monolith.

\- Clear separation of responsibilities.

\- Workspace-based tenant isolation.

\- Server-side authorization.

\- Reusable frontend components.

\- Relational data integrity.

\- Replaceable file storage implementation.

\- Secure configuration management.

\- Automated testing of critical workflows.

\- Incremental development.



\## 15. Future Architecture Considerations



The architecture should allow future additions without requiring a complete rewrite:



\- Organizations with multiple teachers.

\- Additional workspace roles.

\- Online subscription payments.

\- Advanced analytics.

\- More assessment types.

\- Additional notification channels.

\- Background processing.

\- Increased storage capacity.



These features should be introduced when justified by actual product requirements.

