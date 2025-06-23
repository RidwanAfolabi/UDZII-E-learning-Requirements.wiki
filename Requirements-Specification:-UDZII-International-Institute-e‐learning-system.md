# I. Functional Requirements

## 1. User Registration & Login:
* FR-UM-001: The system shall allow new users to register.
* FR-UM-002: The system shall require email verification during registration.
* FR-UM-003: The system shall support user login via email.
* FR-UM-004: The system should support direct login with Google account via email.
* FR-UM-006: The system shall support password reset functionality.
* FR-UM-007: The system shall support three distinct user types: Admin, Instructor, and Student.
* FR-UM-008: The system shall implement role-based access control.
* FR-UM-009: Admins shall have full control over all system functionalities, including user management, course management, content publishing, and report generation.
* FR-UM-010: Instructors shall be able to create, edit, and manage their own courses.
* FR-UM-011: Instructors shall be able to manage student progress within their own courses.
* FR-UM-012: Students shall be able to browse and enroll in courses.

## 2. Course & Content Management
* FR-CM-001: The system shall allow Instructors to upload and organize all sorts of course contents (e.g., Videos, PDFs/Docs, Quizzes, Assignments, Interactive content, code snippets, external links) for various audiences, including topics like Public Speaking, English Language Courses, and Graphic Designing.
* FR-CM-002: The system shall support a "draft" state for courses created by instructors.
* FR-CM-003: The system shall allow Admins to review the contents from the system and publish courses created by instructors.
* FR-CM-004: The system shall allow Admins to create and manage courses directly.
* FR-CM-005: The system shall support the display of course previews/demos.
* FR-CM-006: The system shall allow students to access course content (videos, PDFs/Docs, quizzes, assignments).
* FR-CM-007: The system shall enable students to download course materials based on a feature setting that determines if specific content is downloadable or not.
* FR-CM-008: The system shall stream video content.
* FR-CM-009: The system should prevent unauthorized downloading of video content.

## 3. Assessments & Certification
* FR-AC-001: The system shall support various assessment types, including Multiple Choice Questions (MCQs), Assignments, and Projects, with the type of assessment depending on the type of course.
* FR-AC-002: The system shall support assignments where students submit files.
* FR-AC-003: The system shall auto-grade MCQs.
* FR-AC-004: The system shall allow Instructors to manually grade assignments.
* FR-AC-005: The system shall allow Instructors to provide feedback (text/file) on graded assignments.
* FR-AC-006: The system could support project-based assessments.
* FR-AC-007: The system shall generate certificates upon course completion.

## 4. Communication & Engagement
* FR-CE-001: The system shall provide a discussion forum per course.
* FR-CE-002: The system shall support direct messaging between students and instructors.
* FR-CE-003: Admins shall have access to and be able to moderate all discussion forums and messages.
* FR-CE-004: Instructors shall be able to moderate their own course discussions.
* FR-CE-005: The system should provide the ability to link to external live class tools (e.g., Zoom, Google Meet).

## 5. Payments
* FR-PAY-001: The system shall support payment for designated paid courses.
* FR-PAY-002: The system shall support Credit/Debit Card payments.
* FR-PAY-003: The system should support PayPal payments.
* FR-PAY-004: The system should support online banking (FPX) payments for Malaysia.
* FR-PAY-005: The system shall allow Admins (Treasurer) to manage financial accounts and reconcile payments.

# II. Non-Functional Requirements
## 1. Performance
* NFR-PER-001: Response Time: The system shall provide quick response times (e.g., page loads within 2-3 seconds, video streaming without significant buffering).
* NFR-PER-002: Concurrent Users: The system shall support at least 500 concurrent active users at launch, with scalability to 1000+ users within 3 years.

## 2. Usability
* NFR-US-001: Ease of Use: The system shall be intuitive and easy for all user types (Students, Instructors, Admins) to navigate and operate.
* NFR-US-002: Clear Interface: The user interface shall be clear, consistent, and visually appealing.

## 3. Reliability
* NFR-REL-001: Availability: The system shall be available 99% of the time, excluding scheduled maintenance.
* NFR-REL-002: Data Backup & Recovery: The system shall have robust data backup and recovery mechanisms.

## 4. Maintainability & Extensibility
* NFR-MNT-001: Maintainable Codebase: The system shall be built with a maintainable and well-documented codebase.
* NFR-MNT-002: Integrability: The system shall be designed to allow for future integration with third-party tools.
* NFR-MNT-003: Mobile Migration Capability: The system shall be designed for easy migration to mobile apps (Android and iOS) later, following a browser-based first approach.