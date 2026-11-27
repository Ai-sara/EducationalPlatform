\# Educational Platform — Database Design



\## 1. Database Overview



Primary database: PostgreSQL.



The database uses a relational data model.



The design must support:

\- Multiple independent workspaces.

\- Users with different roles.

\- Courses and structured educational content.

\- Student enrollments.

\- Tests and assignments.

\- Submissions and grades.

\- Subscriptions and storage limits.

\- Notifications and audit records.



Workspace data must be isolated.



\## 2. Main Entities



\### 2.1 Users and Workspaces



\#### users



Stores user accounts.



Main fields:

\- id

\- name

\- email

\- password

\- platform\_role (nullable; platform\_admin only)

\- email\_verified\_at

\- created\_at

\- updated\_at



The platform\_role field is nullable for ordinary users. Its only permitted non-null value is platform\_admin, which grants access to platform-level administration.



Teacher and organization roles are managed through workspace\_members. Student participation is managed through course\_enrollments. The users table does not store global teacher or student roles.



\#### workspaces



Stores independent workspaces.



Main fields:

\- id

\- name

\- slug

\- owner\_id

\- status

\- created\_at

\- updated\_at



Each workspace has an owner and can contain multiple members.



\#### workspace\_members



Connects users to workspaces.



Main fields:

\- id

\- workspace\_id

\- user\_id

\- role

\- status

\- joined\_at

\- created\_at

\- updated\_at



Initial workspace roles:



\- owner — owns and manages the workspace.

\- teacher — manages courses and students within the workspace.



Additional organization-level roles may be introduced in the future.



A user's workspace permissions are determined by the role stored in this table, not by a global role in the users table.



A workspace can have multiple members.



Unique constraint:

\- workspace\_id + user\_id



\#### invitations



Stores invitations for teacher and workspace access.



Main fields:

\- id

\- workspace\_id

\- email

\- token\_hash

\- invited\_by

\- expires\_at

\- accepted\_at

\- revoked\_at

\- created\_at



Invitation tokens must be unique, single-use, and securely stored as hashes.



\## 3. Subscriptions and Plans



\#### plans



Stores subscription plans.



Main fields:

\- id

\- name

\- description

\- price

\- billing\_period

\- limits

\- features

\- is\_active

\- created\_at

\- updated\_at



Limits and features may be stored as structured JSON where appropriate.



\#### subscriptions



Stores workspace subscriptions.



Main fields:

\- id

\- workspace\_id

\- plan\_id

\- status

\- starts\_at

\- expires\_at

\- payment\_status

\- verified\_by

\- verified\_at

\- created\_at

\- updated\_at



Subscription data belongs to a workspace.



Student course enrollment must remain separate from teacher subscription status.



Manual payment verification is supported in the MVP.



\## 4. Courses and Educational Content



\#### courses



Stores courses.



Main fields:

\- id

\- workspace\_id

\- title

\- slug

\- short\_description

\- description

\- cover\_file\_id

\- category

\- language

\- target\_audience

\- status

\- enrollment\_type

\- enrollment\_code\_hash

\- published\_at

\- created\_at

\- updated\_at



Each course belongs to one workspace.



A workspace can have multiple courses.



Course statuses:

\- draft

\- published

\- archived



Enrollment settings must support controlled access.



\#### course\_modules



Stores course modules.



Main fields:

\- id

\- course\_id

\- title

\- description

\- position

\- created\_at

\- updated\_at



A course contains multiple modules.



The position field defines module ordering.



\#### lessons



Stores lessons.



Main fields:

\- id

\- module\_id

\- title

\- description

\- position

\- status

\- created\_at

\- updated\_at



A module contains multiple lessons.



The position field defines lesson ordering.



\#### lesson\_blocks



Stores ordered lesson content blocks.



Main fields:

\- id

\- lesson\_id

\- type

\- content

\- position

\- created\_at

\- updated\_at



The content field stores block-specific structured data, using JSONB where appropriate.



Supported block types may include:

\- heading

\- text

\- list

\- quote

\- image

\- video

\- audio

\- document

\- link

\- test

\- assignment



The block structure should be extensible.



\## 5. Files



\#### files



Stores metadata for uploaded files.



Main fields:

\- id

\- workspace\_id

\- uploaded\_by

\- original\_name

\- storage\_disk

\- storage\_path

\- mime\_type

\- size

\- visibility

\- created\_at

\- updated\_at



File contents are stored outside PostgreSQL.



The database stores metadata and storage references.



Private file access must be authorized by the backend.



Files may be associated with course content, course images, or student submissions.



\## 6. Student Enrollment



\#### course\_enrollments



Represents a user's enrollment and student participation in a specific course. A user becomes a student in the context of a course through this record. Student status is not stored as a global role in the users table.



Main fields:

\- id

\- course\_id

\- student\_id

\- status

\- enrolled\_at

\- completed\_at

\- created\_at

\- updated\_at



A student can enroll in multiple courses.



A course can have multiple students.



Unique constraint:

\- course\_id + student\_id



Enrollment statuses may include:

\- active

\- completed

\- suspended

\- removed



Student accounts are independent of individual courses.



\#### course\_invitations



Stores course-specific invitation links or codes.



Main fields:

\- id

\- course\_id

\- token\_hash

\- created\_by

\- expires\_at

\- max\_uses

\- uses\_count

\- revoked\_at

\- created\_at



The system must validate invitations before enrollment.



Course access codes and invitation tokens must not be stored as plain secrets.



\## 7. Assignments and Submissions



\#### assignments



Stores assignment definitions.



Main fields:

\- id

\- course\_id

\- lesson\_id

\- title

\- instructions

\- deadline

\- max\_score

\- allow\_text\_submission

\- allow\_file\_submission

\- created\_at

\- updated\_at



An assignment belongs to a course and may optionally be associated with a lesson.



\#### submissions



Stores student assignment submissions.



Main fields:

\- id

\- assignment\_id

\- student\_id

\- status

\- text\_response

\- submitted\_at

\- created\_at

\- updated\_at



A student can submit work for an assignment.



The design must preserve submission history and support resubmission.



\#### submission\_files



Connects uploaded files to submissions.



Main fields:

\- id

\- submission\_id

\- file\_id

\- created\_at



\#### submission\_reviews



Stores teacher review history.



Main fields:

\- id

\- submission\_id

\- reviewed\_by

\- score

\- feedback

\- status

\- created\_at



Review history must be preserved rather than overwritten.



\## 8. Tests and Test Attempts



\#### tests



Stores test definitions.



Main fields:

\- id

\- course\_id

\- lesson\_id

\- title

\- description

\- max\_score

\- attempts\_limit

\- created\_at

\- updated\_at



A test belongs to a course and may optionally be associated with a lesson.



\#### test\_questions



Stores test questions.



Main fields:

\- id

\- test\_id

\- type

\- question

\- options

\- correct\_answers

\- points

\- position

\- created\_at

\- updated\_at



Initial question types:

\- single\_choice

\- multiple\_choice



Question options and answer configuration may use JSONB.



Correct answers must never be exposed to students before the appropriate evaluation stage.



\#### test\_attempts



Stores student test attempts.



Main fields:

\- id

\- test\_id

\- student\_id

\- attempt\_number

\- answers

\- score

\- status

\- started\_at

\- submitted\_at

\- created\_at

\- updated\_at



Each attempt belongs to one student and one test.



The system must enforce the configured attempt limit.



Attempt answers and results must be preserved.



\## 9. Notifications



\#### notifications



Stores user notifications.



Main fields:

\- id

\- user\_id

\- type

\- data

\- read\_at

\- created\_at



Notifications may relate to:

\- Course invitations.

\- Enrollment.

\- New assignments.

\- Submission reviews.

\- Grades.

\- Feedback.



Notification data may use JSONB.



\## 10. Audit Logs



\#### audit\_logs



Stores important administrative and security-related events.



Main fields:

\- id

\- actor\_id

\- workspace\_id

\- action

\- subject\_type

\- subject\_id

\- metadata

\- created\_at



Examples:

\- Invitation created.

\- Subscription verified.

\- Workspace membership changed.

\- Course published.

\- Student removed.

\- Administrative action performed.



Audit records should not be casually editable by ordinary users.



\## 11. Main Relationships



\- users 1:N workspace\_members

\- workspaces 1:N workspace\_members

\- users 1:N invitations

\- workspaces 1:N invitations

\- workspaces 1:N courses

\- workspaces 1:N subscriptions

\- plans 1:N subscriptions

\- courses 1:N course\_modules

\- course\_modules 1:N lessons

\- lessons 1:N lesson\_blocks

\- workspaces 1:N files

\- courses 1:N course\_enrollments

\- users 1:N course\_enrollments

\- courses 1:N course\_invitations

\- courses 1:N assignments

\- assignments 1:N submissions

\- submissions 1:N submission\_files

\- submissions 1:N submission\_reviews

\- courses 1:N tests

\- tests 1:N test\_questions

\- tests 1:N test\_attempts

\- users 1:N notifications



\## 12. Database Integrity and Security



The implementation must include:



\- Primary keys for all main entities.

\- Foreign keys for relationships.

\- Appropriate unique constraints.

\- Indexes for frequently queried fields.

\- Required field validation.

\- Referential integrity.

\- Transactions for multi-step operations.

\- Workspace authorization at the application layer.



Important uniqueness constraints include:

\- users.email

\- workspace\_members.workspace\_id + user\_id

\- course\_enrollments.course\_id + student\_id



Workspace ownership and access must be checked by Laravel.



Database constraints complement application authorization; they do not replace it.



\## 13. Data Types and Design Guidelines



Recommended PostgreSQL types:



\- BIGINT or UUID for identifiers, with one consistent strategy.

\- VARCHAR for short text.

\- TEXT for long descriptions.

\- BOOLEAN for flags.

\- TIMESTAMPTZ for timestamps.

\- JSONB for flexible structured content.

\- NUMERIC for monetary values and scores where appropriate.



Use explicit foreign keys and indexes.



Avoid storing relational data as JSON when it needs to be queried, filtered, or constrained independently.



\## 14. Open Database Decisions



The following details require further design before migrations are created:



\- BIGINT or UUID primary keys.

\- Exact field lengths and nullability.

\- Soft deletion requirements.

\- Whether courses need multiple teachers.

\- Exact submission resubmission model.

\- Whether assignment grades need a separate grades table.

\- Detailed test answer structure.

\- Subscription payment history and transaction records.

\- Student access expiration rules.

\- Storage quota tracking.

\- Audit log retention.

\- Exact deletion and archival policies.



\## 15. Design Status



This document defines the initial conceptual database model.



It is not yet a final migration specification.



The schema must be reviewed and refined before implementation.

