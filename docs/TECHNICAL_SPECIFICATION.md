\# Educational Platform — Technical Specification



\## 1. Purpose and Scope



The platform is a web-based Learning Management System (LMS).



Its purpose is to provide teachers and educational organizations with tools to create courses, manage students, deliver learning materials, assess student performance, and monitor learning progress.



The platform is not a course marketplace.



\### 1.1 MVP Scope



The MVP includes:



\- Public website.

\- Teacher workspaces.

\- Teacher invitation and registration.

\- Student registration and course enrollment.

\- Course and lesson management.

\- Learning materials.

\- Tests and assignments.

\- Submission review and grading.

\- Student progress tracking.

\- Basic analytics.

\- File storage.

\- Platform administration.



Advanced analytics, online subscription payments, organization-level management, and complex course customization are outside the initial MVP scope.



\## 2. User Roles



\### 2.1 Platform Administrator



The administrator manages the platform globally.



Permissions:



\- View and manage users.

\- Create and revoke teacher invitations.

\- Manage workspaces.

\- Verify teacher subscription payments.

\- Manage subscription plans and limits.

\- Manage additional services.

\- View platform activity and audit logs.

\- Handle support requests.



\### 2.2 Teacher



A teacher operates within an assigned workspace.



Permissions:



\- Manage workspace courses.

\- Create, edit, publish, archive, and delete courses.

\- Manage course modules and lessons.

\- Upload and organize learning materials.

\- Invite and manage students.

\- Create tests and assignments.

\- Review student submissions.

\- Assign grades and provide feedback.

\- View course analytics.

\- Manage workspace settings and storage.



\### 2.3 Student



A student can participate in multiple courses using one account.



Permissions:



\- Register an account.

\- Join courses using an invitation link or course code.

\- View enrolled courses.

\- Access available lessons and materials.

\- Complete tests.

\- Submit assignments.

\- Upload files when required.

\- View grades, feedback, and learning progress.



Students cannot access teacher workspaces or other students' private submissions.



\## 3. Authentication and Registration



\### 3.1 Teacher Registration



Teacher registration is invitation-only.



Process:



1\. A teacher requests access to the platform.

2\. The administrator verifies the subscription payment.

3\. The administrator issues an invitation by email.

4\. The teacher opens the invitation link.

5\. The system validates the invitation token and expiration.

6\. The teacher creates an account and password.

7\. The teacher receives access to the assigned workspace.



Requirements:



\- Invitations use unique, single-use tokens.

\- Invitations have an expiration date.

\- Administrators can revoke invitations.

\- Passwords must be securely hashed.

\- Password recovery must be available.



\### 3.2 Student Registration



Students can register independently.



A student joins a course through:



\- An invitation link.

\- A course access code.



The system must validate:



\- Course existence.

\- Course publication status.

\- Enrollment availability.

\- Invitation or access code validity.

\- Existing enrollment.



Repeated enrollment attempts must not create duplicate records.



Teachers can close enrollment, regenerate access codes, and remove students from courses.



\### 3.3 Authentication



The platform must support:



\- Login and logout.

\- Password hashing.

\- Password recovery.

\- Session management.

\- Access control based on user roles.

\- Server-side authorization.



\## 4. Workspace Management



A workspace is the main tenant context of the platform.



Each teacher initially receives an individual workspace.



The architecture must support future workspaces belonging to universities or organizations with multiple members.



Workspace data includes:



\- Courses.

\- Workspace memberships.

\- Course enrollments.

\- Learning materials.

\- Assignments and tests.

\- Student submissions and results.

\- Storage usage.

\- Subscription information.



All workspace-specific operations must verify the user's permissions on the server.



Users must never be able to access another workspace's private data by changing URL parameters or request identifiers.



\## 5. Public Website



The public website includes:



\- Home page.

\- Platform features.

\- Benefits.

\- Subscription plans.

\- Additional services.

\- Contacts.

\- Login and registration entry points.

\- Demo environment.



\### 5.1 Course Landing Pages



Each published course can have a public landing page.



The landing page may contain:



\- Course title.

\- Short and full description.

\- Cover image.

\- Category.

\- Language.

\- Target audience.

\- Teacher information.

\- Course program.

\- Main topic.

\- Enrollment conditions.



Course URLs follow the platform domain structure:



`platform.kz/courses/course-name`



The MVP uses one standard landing page template rather than a full visual page builder.



Course payment is not processed by the platform in the MVP.



\## 6. Teacher Dashboard



The teacher dashboard includes:



\- Overview and statistics.

\- My Courses.

\- Students.

\- Assignment Review.

\- Analytics.

\- File Storage.

\- Subscription.

\- Settings.



The dashboard must display relevant workspace information and provide navigation to the main management functions.



\## 7. Course Management



Teachers can:



\- Create courses.

\- Edit course details.

\- Preview courses.

\- Publish and unpublish courses.

\- Duplicate courses.

\- Archive courses.

\- Delete courses with confirmation.



Course information includes:



\- Title.

\- Short description.

\- Full description.

\- Cover image.

\- Category.

\- Language.

\- Target audience.

\- Teacher.

\- Publication status.

\- Enrollment settings.

\- Access code or invitation settings.



Course statuses:



\- Draft.

\- Published.

\- Archived.



Enrollment settings must support controlled access through invitations or a course code.



\## 8. Course Structure and Lesson Editor



The course structure follows this hierarchy:



Course → Modules → Lessons → Content Blocks



\### 8.1 Modules



Teachers can:



\- Create modules.

\- Edit module titles and descriptions.

\- Delete modules.

\- Reorder modules.

\- Preview module contents.



\### 8.2 Lessons



Teachers can:



\- Create lessons.

\- Edit lesson details.

\- Delete lessons.

\- Reorder lessons.

\- Move lessons between modules.

\- Preview lessons as a student.



\### 8.3 Content Blocks



A lesson consists of ordered content blocks.



Supported block types:



\- Heading.

\- Text.

\- Lists.

\- Quote.

\- Image.

\- Video.

\- Audio.

\- Document.

\- External link.

\- Test.

\- Assignment.

\- Text response.

\- File submission.

\- Feedback or additional instructions.



Teachers can create, edit, delete, and reorder blocks.



The editor must support saving changes and previewing the lesson.



Autosave and recovery of unsaved work are required.



\## 9. Tests and Assessments



The platform supports tests with automatic evaluation.



Question types in the MVP:



\- Single correct answer.

\- Multiple correct answers.



Test settings include:



\- Number of attempts.

\- Maximum score.

\- Points per question.

\- Correct answer configuration.



The system records test attempts and results.



Students can view their results according to the teacher's settings.



\## 10. Assignments



Teachers can create assignments with:



\- Title.

\- Instructions.

\- Deadline.

\- Submission requirements.

\- Text response option.

\- File upload option.

\- Maximum score.



Students can submit text and files.



Submission statuses:



\- Submitted.

\- Under review.

\- Needs revision.

\- Accepted.



Teachers can:



\- View submissions.

\- Assign grades.

\- Add comments.

\- Return work for revision.

\- Accept completed work.



The platform must preserve submission and review history.



\## 11. Student Learning Interface



The student interface includes:



\- My Courses.

\- Course enrollment.

\- Continue Learning.

\- Learning activity.

\- Notifications.



Inside a course, students can view:



\- Course information.

\- Modules and lessons.

\- Available materials.

\- Tests.

\- Assignments.

\- Progress.

\- Grades and feedback.



The system must save learning progress.



Rules for lesson availability and access expiration require a separate product decision before implementation.



\## 12. Student Management



Teachers can view a list of enrolled students.



Student information may include:



\- Name.

\- Email.

\- Enrollment date.

\- Course progress.

\- Test results.

\- Assignment submissions.

\- Grades.



Teachers can remove students from their courses.



Student accounts remain independent of individual courses and can be enrolled in multiple courses.



\## 13. Submission Review



The review interface includes:



\- Submissions awaiting review.

\- Reviewed submissions.

\- Submissions requiring revision.



Teachers can:



\- Open a submission.

\- View submitted text and files.

\- Assign a grade.

\- Add feedback.

\- Return the submission for revision.

\- Confirm completion.



The system must store submission status changes, grades, comments, and review history.



Students must receive notifications about relevant review outcomes.



\## 14. Analytics



Basic teacher analytics include:



\- Total enrolled students.

\- Active students.

\- Students who completed a course.

\- Average learning progress.

\- Average test results.

\- Assignments awaiting review.



Advanced analytics, including difficult lessons and student drop-off analysis, may be added in later releases.



\## 15. File Storage



The platform must provide file storage for:



\- Teacher course materials.

\- Course images.

\- Student assignment submissions.

\- Other permitted educational files.



Requirements:



\- Workspace-based storage quotas.

\- File size limits.

\- File type validation.

\- Access permissions.

\- Separation of teacher materials and student submissions.

\- Private file access where required.

\- Storage usage tracking.

\- Backup strategy.



Local file storage may be used during development through a storage abstraction. Production storage is planned to use S3-compatible object storage.



\## 16. Platform Administration



The administration panel includes:



\- Users.

\- Workspaces.

\- Teachers.

\- Students.

\- Invitations.

\- Subscription plans.

\- Payments.

\- Storage limits.

\- Additional services.

\- Course preparation orders.

\- Support requests.

\- System settings.

\- Audit logs.



The administrator can manage platform-level limits and access.



\## 17. Demo Environment



The platform should provide a demo experience.



Planned elements:



\- Interactive teacher workspace with sample data.

\- Demo course.

\- Student-side course preview.

\- Short introductory video.



The demo must not expose real user or workspace data.



\## 18. Notifications



The platform must notify users about relevant events.



Examples:



\- Course invitation.

\- Successful course enrollment.

\- New assignment.

\- Submission received.

\- Assignment reviewed.

\- Work returned for revision.

\- Grade or feedback available.



Notification channels and delivery rules will be specified separately.



\## 19. Non-Functional Requirements



\### Security



\- Secure authentication.

\- Password hashing.

\- Server-side authorization.

\- Workspace data isolation.

\- Input validation.

\- Private file access.

\- Protection against common web vulnerabilities.



\### Performance and Reliability



\- Responsive interface.

\- Efficient database queries.

\- Reliable saving of user changes.

\- Backup and recovery procedures.

\- Error logging.



\### Maintainability



\- Modular application structure.

\- Consistent coding standards.

\- Documented architectural decisions.

\- Automated tests for critical workflows.



\### Compatibility



The platform must support modern desktop and mobile browsers.



\## 20. Decisions Requiring Further Specification



The following details are not finalized and must be resolved before implementing the related functionality:



\- Subscription pricing and plan limits.

\- Grace period after teacher subscription expiration.

\- Student access rules after course or subscription expiration.

\- Lesson unlocking rules.

\- Notification channels and delivery preferences.

\- Exact file size and storage quotas.

\- Supported file formats.

\- Advanced test question types.

\- Detailed analytics requirements.

\- Organization and multi-teacher workspace permissions.

\- Online payment integration.



\## 21. Development Status



This document describes the planned product scope.



Detailed architecture, database schema, and implementation decisions are documented separately.

