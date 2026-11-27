\# Educational Platform — Project Brief



\## 1. Project Overview



Educational Platform is a web-based Learning Management System (LMS) designed for teachers, educational projects, training providers, and organizations.



The platform allows teachers to create and publish courses, organize educational materials, manage students, assign tasks, conduct tests, evaluate submissions, and monitor learning progress.



The platform is not a course marketplace. Teachers manage their own educational content and students.



\## 2. Target Users



\### Teachers

\- Create and manage courses.

\- Organize modules, lessons, and learning materials.

\- Enroll and manage students.

\- Create assignments and tests.

\- Review submissions and provide feedback.

\- Track student progress and course analytics.



\### Students

\- Register and join courses.

\- Access lessons and educational materials.

\- Complete tests and assignments.

\- Submit text answers and files.

\- Track their learning progress.

\- View grades and teacher feedback.



\### Platform Administrators

\- Manage users and workspaces.

\- Manage teacher invitations and subscriptions.

\- Review payments manually.

\- Manage plans, limits, and additional services.

\- Monitor platform activity and support requests.



\## 3. Business Model



\### Teacher Subscription

Teachers pay an annual subscription for access to their workspace.



Initial target price: 100,000 KZT per year. This price is preliminary and subject to validation.



\### Additional Services

The platform team can prepare and populate courses based on materials and requirements provided by teachers.



\### Student Access

Students do not pay the platform. Course access is managed by the teacher.



\### Initial Payment Process

Teacher subscriptions are handled manually during the MVP stage:

1\. Teacher submits a subscription request.

2\. Teacher transfers the payment.

3\. Platform administrator verifies the payment.

4\. Administrator sends an invitation to register.



Online payment integration may be added later.



\## 4. Workspace Model



Each teacher initially receives a separate workspace.



A workspace contains:

\- Courses

\- Students and course enrollments

\- Educational materials

\- Assignments and tests

\- Learning results

\- Storage and subscription information



The architecture should support future organizations and universities with multiple teachers and administrators in one workspace.



\## 5. Main Product Areas



\- Public website and course landing pages

\- Teacher dashboard

\- Course and lesson editor

\- Student learning interface

\- Student management

\- Assignment and test management

\- Submission review and grading

\- Learning analytics

\- File storage

\- Platform administration

\- Interactive demo environment



\## 6. Technology Stack



\- Backend: Laravel (PHP)

\- Frontend: React + TypeScript

\- Application architecture: Inertia.js

\- Database: PostgreSQL

\- UI: Tailwind CSS + shadcn/ui

\- Version control: Git

\- Repository: GitHub Private

\- Production hosting: Ubuntu VPS located in Kazakhstan

\- File storage: S3-compatible object storage



Architecture style: modular monolith.



\## 7. MVP Goals



The first release should allow a teacher to:

\- Register through an invitation.

\- Access a personal workspace.

\- Create and publish a course.

\- Add modules, lessons, and learning materials.

\- Invite students.

\- Create tests and assignments.

\- Review student submissions.

\- Evaluate student performance.



Students should be able to:

\- Register and join a course.

\- Study lessons.

\- Complete tests and assignments.

\- Submit work.

\- View progress and feedback.



Platform administrators should be able to:

\- Manage teacher invitations.

\- Verify subscription payments.

\- Manage users and workspaces.



\## 8. Development Principles



\- Secure workspace data isolation.

\- Server-side authorization and validation.

\- Modular and maintainable code.

\- Responsive interface.

\- Reliable data storage and backups.

\- Automated tests for critical functionality.

\- Documentation of important architectural decisions.



\## 9. Project Status



Development environment setup completed.



Project documentation and architecture definition are in progress.



No production deployment or public launch yet.

