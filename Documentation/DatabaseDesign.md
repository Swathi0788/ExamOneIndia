# Database Design

## Project Title

ExamOne India – A Unified Platform for Government Exam Information Across Regions and Levels

---

# 1. Database Overview

The ExamOne India database is designed to store examination information, user profiles, AI-generated mock tests, student performance, resumes, and personalized government job recommendations.

The database follows normalization principles to reduce redundancy and improve data consistency.

---

# 2. Business Entities

The major entities in the system are:

- User
- Role
- State
- Organization
- Exam Category
- Exam
- Syllabus
- Mock Test
- Question
- Answer Option
- Student Attempt
- Student Answer
- Resume
- Job
- Job Category
- Notification

### User

Stores student and administrator information.

Attributes

- UserId
- FirstName
- LastName
- Email
- PasswordHash
- PhoneNumber
- DateOfBirth
- StateId
- RoleId
- CreatedDate
- IsActive

### Role

Defines system roles.

Attributes

- RoleId
- RoleName

Example

- Student
- Administrator

### Organization

Stores organizations conducting government examinations.

Attributes

- OrganizationId
- OrganizationName
- Description
- OfficialWebsite

### Exam Category

Groups examinations.

Attributes

- CategoryId
- CategoryName

### Exam

Attributes

- ExamId
- OrganizationId
- CategoryId
- ExamName
- Qualification
- MinimumAge
- MaximumAge
- ApplicationStartDate
- ApplicationEndDate
- ExamDate
- OfficialNotificationUrl
- Description
- Status

# 3. Entity Relationships

Role (1)
    |
    |----< User (Many)

State (1)
    |
    |----< User (Many)

Organization (1)
    |
    |----< Exam (Many)

Exam Category (1)
    |
    |----< Exam (Many)

Exam (1)
    |
    |----< Mock Test (Many)

Mock Test (1)
    |
    |----< Question (Many)

Question (1)
    |
    |----< Answer Option (Many)

User (1)
    |
    |----< Student Attempt (Many)

Student Attempt (1)
    |
    |----< Student Answer (Many)

User (1)
    |
    |----< Resume (Many)

Resume (1)
    |
    |----< Job Recommendation (Many)

g