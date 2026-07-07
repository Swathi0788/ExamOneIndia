# System Architecture

## Project Title

ExamOne India – A Unified Platform for Government Exam Information Across Regions and Levels

---

# 1. Architecture Overview

ExamOne India follows a layered architecture based on Clean Architecture principles. The application is divided into independent layers to ensure maintainability, scalability, testability, and separation of concerns.

The system consists of the following major components:

- Angular Web Application (Frontend)
- ASP.NET Core Web API (Backend)
- PostgreSQL Database
- AI Service
- External Government Exam Sources (Future)
- Resume Parser

# 2. Technology Stack

| Layer | Technology |
|---------|------------|
| Frontend | Angular |
| Backend | ASP.NET Core Web API |
| Database | PostgreSQL |
| ORM | Entity Framework Core |
| Authentication | JWT |
| AI | Ollama / OpenAI |
| File Storage | Local / Azure Blob Storage (Future) |
| Version Control | Git + GitHub |

                        +----------------------+
                        |      Angular UI      |
                        +----------+-----------+
                                   |
                            HTTPS / REST API
                                   |
                                   ▼
                     +----------------------------+
                     | ASP.NET Core Web API       |
                     +-------------+--------------+
                                   |
               +-------------------+-------------------+
               |                                       |
               ▼                                       ▼
       PostgreSQL Database                     AI Service
                                                   |
                                                   ▼
                           Mock Test Generation
                           Resume Analysis
                           Job Recommendation
## Why Clean Architecture?


# 4. Backend Architecture

The backend follows Clean Architecture to separate business logic from infrastructure.

Projects:

- ExamOne.API
- ExamOne.Application
- ExamOne.Domain
- ExamOne.Infrastructure
- ExamOne.Tests

# 5. Frontend Architecture

The frontend will be developed using Angular.

Modules include:

- Authentication
- Dashboard
- Exam Management
- Mock Tests
- Job Recommendations
- User Profile
- Admin Panel

Angular communicates only with the ASP.NET Core Web API using REST APIs.

# 6. AI Architecture

The AI module is responsible for:

- Syllabus Analysis
- Mock Test Generation
- Resume Parsing
- Skill Extraction
- Job Matching
- Performance Analysis

The AI service is independent from the backend so that it can scale separately.

# 7. Future Enhancements

Future improvements include:

- Redis Caching
- Docker
- Kubernetes
- Azure Deployment
- CI/CD Pipeline
- Notification Service
- Mobile Application
- Elasticsearch

