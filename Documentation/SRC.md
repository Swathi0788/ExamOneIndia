# Software Requirements Specification (SRS)

## Project Title

ExamOne India – A Unified Platform for Government Exam Information Across Regions and Levels



## 1. Introduction

ExamOne India is a centralized web platform designed to help students and job seekers access comprehensive information about Central and State Government examinations through a single portal. The platform simplifies exam discovery, preparation, and career opportunities by integrating Artificial Intelligence for mock test generation and personalized job recommendations.

The project aims to eliminate the need for users to visit multiple government websites by providing exam notifications, eligibility details, syllabus-based mock tests, and AI-driven job recommendations based on user profiles and resumes.

## 2. Problem Statement

Government examination information in India is scattered across multiple official websites, making it difficult for students to stay updated with notifications, eligibility criteria, application deadlines, and syllabus details.

Students often spend significant time searching for relevant information and lack personalized preparation tools. Similarly, job seekers struggle to identify suitable government job opportunities based on their qualifications and location.

There is currently no single platform that combines government exam information, AI-powered preparation, and intelligent job recommendations in one place.

## 3. Objectives

The primary objectives of ExamOne India are:

- Provide a centralized platform for Central and State Government examinations.
- Display complete examination details in a structured format.
- Generate AI-powered mock tests from available syllabi.
- Analyze student performance after mock tests.
- Recommend government jobs based on resume analysis.
- Reduce the effort required to search for examination and job information.

## 4. Project Scope

The scope of ExamOne India includes providing a unified platform for accessing information related to Central and State Government examinations across India. The system will assist users throughout their preparation journey by offering AI-powered mock tests and personalized government job recommendations.

### In Scope

- User Registration and Login
- Central Government Exam Information
- State Government Exam Information
- Search and Filter Exams
- AI-Based Mock Test Generation
- Online Mock Test Evaluation
- Resume Upload and Analysis
- Personalized Government Job Recommendations
- Admin Panel for Managing Exams and Jobs

### Out of Scope

- Online examination application submission
- Government exam fee payment
- Official recruitment process management
- Third-party coaching services

## 5. User Roles

The system consists of the following users:

### Student

- Register and Login
- Browse Government Exams
- Search Exams
- Attempt AI Mock Tests
- View Performance Reports
- Upload Resume
- Receive Job Recommendations

### Administrator

- Manage Users
- Add/Edit/Delete Exam Information
- Manage Job Notifications
- Review AI Generated Questions
- View Reports and Analytics

## 6. Functional Requirements

### Authentication Module

- User Registration
- User Login
- Forgot Password
- Profile Management

### Examination Module

- View Central Government Exams
- View State Government Exams
- Search Exams
- Filter Exams
- View Eligibility Criteria
- View Important Dates
- View Official Application Links

### AI Mock Test Module

- Detect Available Syllabus
- Generate Questions using AI
- Conduct Online Mock Test
- Auto Evaluate Answers
- Display Score
- Display Performance Analysis

### Resume & Job Recommendation Module

- Upload Resume
- Analyze Skills and Qualifications
- Match User Profile with Government Jobs
- Display Match Percentage
- Recommend Suitable Jobs

### Admin Module

- Manage Exams
- Manage Job Notifications
- Manage Categories
- Manage States
- Manage Users
- Monitor AI Generated Content

## 7. Non-Functional Requirements

### Performance

- The system should respond within 2–3 seconds under normal usage.

### Scalability

- The application should support thousands of concurrent users.

### Security

- JWT-based Authentication
- Password Encryption
- Secure API Access

### Availability

- The system should be available 24×7 except during maintenance.

### Usability

- User-friendly and responsive interface.
- Mobile-friendly design.

### Maintainability

- Follow Clean Architecture.
- Proper documentation.
- Modular code structure.