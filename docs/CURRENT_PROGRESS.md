\# Educational Platform — Current Progress



\## 1. Project Status



Project stage: Initial setup and documentation.



Development environment: Configured.



GitHub repository: Created and connected.



Repository URL: https://github.com/Ai-sara/EducationalPlatform



Default branch: main



\## 2. Technology Stack



\- PHP 8.4.28

\- Laravel Installer 5.33.0

\- Composer 2.8.12

\- Node.js 24.14.1

\- npm 11.12.1

\- PostgreSQL 17.12

\- React + TypeScript

\- Inertia.js

\- Tailwind CSS

\- shadcn/ui

\- Git



Architecture: Modular monolith.



\## 3. Local Development Environment



Operating system: Windows 11 Pro, 64-bit.



Project directory:



`C:\\Projects\\EducationalPlatform`



Documentation directory:



`C:\\Projects\\EducationalPlatform\\docs`



PHP directory:



`C:\\php84`



PostgreSQL and pgAdmin are installed. PostgreSQL server is running.



Docker and WSL are not installed. The initial development environment uses native Windows tools.



\## 4. Completed Documentation



\- README.md

\- PROJECT\_BRIEF.md

\- TECHNICAL\_SPECIFICATION.md

\- ARCHITECTURE.md

\- DATABASE.md

\- DECISIONS.md

\- ROADMAP.md

\- CHANGELOG.md

\- CURRENT\_PROGRESS.md



All initial project documentation has been created.



\## 5. Confirmed Product Decisions



\- The platform is an LMS, not a course marketplace.

\- Teachers pay for annual workspace subscriptions.

\- Students do not pay the platform.

\- Teacher registration is invitation-only.

\- Student registration is open.

\- One student account can participate in multiple courses.

\- Each teacher initially receives an individual workspace.

\- The architecture must support future organizations with multiple workspace members.

\- Workspace data must be isolated.

\- The application uses Laravel, React, TypeScript, Inertia.js, and PostgreSQL.

\- The application follows a modular monolith architecture.

\- Online subscription payments are not required for the MVP.

\- Subscription pricing is not finalized.



\## 6. Agreed Role Model



A user account is independent of the user's role in a particular context.



\- Platform administrator permissions are stored at platform level.

\- Teacher and organization permissions are managed through workspace\_members.

\- Student participation is managed through course\_enrollments.



A person can be a workspace owner in one workspace and a student in courses belonging to other workspaces.



The role model is documented in DECISIONS.md and DATABASE.md.



\## 7. Documentation Status



All initial project documentation has been created locally.



The README, roadmap, changelog, and other project documents are ready for the next GitHub update.



\## 8. Current Development Stage



Project documentation: Completed.



Local development environment: Configured and verified.



GitHub repository: Created and connected.



No Laravel application has been created yet.



No database migrations have been created yet.



No production server has been configured.



\## 9. Next Steps



1\. Review the complete documentation for consistency.

2\. Commit and push the latest documentation to GitHub.

3\. Create the Laravel application with the React + TypeScript starter kit and Inertia.js.

4\. Connect the application to PostgreSQL.

5\. Verify the application locally.

6\. Begin implementation incrementally.



\## 10. Instructions for Continuing in a New Chat



Before making changes, read the project documentation in the GitHub repository.



Treat the documentation and recorded decisions as the source of truth.



Do not silently change the agreed technology stack or product requirements.



Do not assume unresolved product decisions have already been made.



Continue from the current progress and work step by step, explaining commands and technical concepts.

