<p align="center">
  <img src="backend/src/main/resources/static/assets/samadhanpoint-logo.png" alt="SamadhanPoint Logo" width="200">
</p>

<h1 align="center">SamadhanPoint</h1>

<p align="center">
  <b>Turning Concerns into Solutions.</b><br>
  Smart AI-Assisted Civic Grievance Management System
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-21-orange">
  <img src="https://img.shields.io/badge/Spring%20Boot-3.5.5-brightgreen">
  <img src="https://img.shields.io/badge/Database-PostgreSQL-blue">
  <img src="https://img.shields.io/badge/Domain-Civic%20Technology-purple">
  <img src="https://img.shields.io/badge/Project-B.Sc.%20IT-informational">
</p>

---

## 1. About SamadhanPoint

SamadhanPoint is an AI-assisted civic grievance management platform designed to connect citizens with the appropriate government departments and help improve the process of reporting, managing, tracking, and resolving public complaints.

Citizens often face difficulties reporting civic issues such as damaged roads, water supply problems, garbage accumulation, drainage issues, and streetlight failures.

Traditional grievance management processes can involve manual complaint registration, delays in department assignment, limited tracking facilities, and communication gaps.

SamadhanPoint aims to address these challenges through a centralized digital platform that supports complaint registration, AI-assisted classification, department routing, location-based information, and SLA-based monitoring.

## 2. Problem Statement

Citizens face several challenges when reporting public and municipal problems:

- Lack of a centralized complaint registration platform.
- Difficulty identifying the correct department.
- Delays in complaint assignment and resolution.
- Limited transparency in complaint status.
- Lack of proper communication between citizens and departments.
- Difficulty monitoring unresolved complaints.
- Limited accountability in traditional grievance systems.

SamadhanPoint aims to provide a structured digital solution for these problems.

## 3. Project Objectives

The main objectives of SamadhanPoint are:

1. To provide citizens with an easy-to-use digital complaint registration platform.
2. To simplify the process of reporting civic problems.
3. To introduce AI-assisted complaint classification.
4. To improve complaint routing to the appropriate departments.
5. To support location-based complaint information.
6. To provide transparent complaint status tracking.
7. To implement priority-based complaint management.
8. To monitor complaint resolution through SLA rules.
9. To improve communication between citizens and departments.
10. To reduce manual complaint management efforts.
11. To improve departmental accountability.
12. To support efficient and data-driven civic administration.

## 4. Key Features

### 4.1 Citizen Complaint Registration

- Citizens can submit civic complaints.
- Complaint descriptions can be provided.
- Complaints can be categorized.
- Location information can be associated with complaints.

### 4.2 AI-Assisted Complaint Classification

- Analyses complaint descriptions.
- Assists in identifying complaint categories.
- Supports department identification.
- Helps determine complaint priority.
- Supports rule-based fallback when AI processing is unavailable.

### 4.3 Department Routing

- Supports department-wise complaint management.
- Helps route complaints to relevant departments.
- Reduces unnecessary manual classification.

### 4.4 GPS and Location Support

- Supports location-based complaint information.
- Helps identify the area associated with a complaint.
- Can assist in geographical analysis of civic issues.

### 4.5 SLA-Based Complaint Management

The platform includes priority-based SLA rules:

| Priority | SLA Duration |
|---|---|
| HIGH | 12 Hours |
| MEDIUM | 24 Hours |
| LOW | 72 Hours |

These rules help monitor complaint resolution deadlines.

### 4.6 Role-Based Access Control

The platform supports five user roles:

| Role | Responsibilities |
|---|---|
| CITIZEN | Register and track complaints |
| ADMIN | Manage the overall platform |
| DEPARTMENT_HEAD | Monitor department complaints |
| WORKER | Handle assigned complaints |
| AUDITOR | Review complaint records and accountability |

### 4.7 Dashboard and Monitoring

- Citizen complaint tracking.
- Administrative complaint management.
- Department-wise complaint monitoring.
- Complaint status management.
- Priority-based complaint monitoring.

### 4.8 Multilingual Support

The platform is designed to support communication in:

- English
- Hindi
- Marathi

## 5. Technology Stack

### Backend
- Java 21
- Spring Boot 3.5.5
- Spring Data JPA
- RESTful Web Services
- Maven

### Frontend
- HTML5
- CSS3
- JavaScript

### Database
- PostgreSQL

### AI Integration
- Groq API integration
- AI-assisted complaint processing
- Rule-based fallback mechanisms

### Development and Deployment Tools
- Git
- GitHub
- Docker
- Render
- Postman
- IntelliJ IDEA / Visual Studio Code

## 6. System Architecture

```text
                 CITIZEN
                    |
                    v
            FRONTEND INTERFACE
              HTML / CSS / JS
                    |
                    v
               REST APIs
                    |
                    v
             SPRING BOOT
              BACKEND
                    |
          +---------+---------+
          |                   |
          v                   v
     AI PROCESSING       BUSINESS LOGIC
          |                   |
          +---------+---------+
                    |
                    v
               POSTGRESQL
                    |
                    v
          DEPARTMENT MANAGEMENT
                    |
          +---------+---------+
          |                   |
          v                   v
     DEPARTMENT HEAD       WORKER
```

## 7. User Roles and Responsibilities

### Citizen
- Register and access the platform.
- Submit civic complaints.
- Provide complaint details.
- Track complaint progress.

### Admin
- Manage platform activities.
- Monitor complaints.
- Manage departments and users.
- Maintain overall system administration.

### Department Head
- Monitor department-related complaints.
- Review assigned complaints.
- Coordinate complaint resolution.

### Worker
- View assigned complaints.
- Work on complaint resolution.
- Update complaint progress.

### Auditor
- Review complaint records.
- Monitor accountability.
- Support transparent grievance management.

## 8. Complaint Management Workflow

1. Citizen accesses the platform.
2. Citizen submits a civic complaint.
3. Complaint information is processed.
4. AI-assisted classification helps identify the complaint category.
5. The appropriate department is identified.
6. Complaint priority and SLA rules are applied.
7. Complaint is routed for departmental handling.
8. Department head reviews the complaint.
9. Worker handles the assigned complaint.
10. Complaint status is updated.
11. Citizen can track the complaint.
12. Complaint is marked resolved after completion.

## 9. Database Design

SamadhanPoint uses PostgreSQL as its relational database.

Important database entities include:

| Entity | Purpose |
|---|---|
| Users | Stores user information |
| Roles | Defines system user roles |
| Departments | Stores department information |
| Categories | Defines complaint categories |
| Wards | Stores geographical ward information |
| SLA Rules | Defines complaint priority deadlines |
| Complaints | Stores complaint records |
| Assignments | Supports complaint assignment |

The database supports role management, complaint classification, department routing, and complaint tracking.

## 10. AI Integration

AI-assisted processing is used to support intelligent complaint handling.

The AI integration aims to:

- Understand citizen complaint descriptions.
- Identify possible complaint categories.
- Assist in department identification.
- Support complaint priority classification.
- Reduce manual classification efforts.

A rule-based fallback mechanism is also used to support processing when AI services are unavailable.

**Note:** AI suggestions should be reviewed through the appropriate application workflow rather than treated as guaranteed decisions.

## 11. Installation and Local Setup

### Prerequisites

Install the following:

- Java JDK 21
- PostgreSQL
- Apache Maven
- Git

### Step 1: Clone Repository

```bash
git clone https://github.com/simran09-git/SamadhanPoint.git
cd SamadhanPoint
```

### Step 2: Create Database

Open PostgreSQL and execute:

```sql
CREATE DATABASE samadhanpoint;
```

### Step 3: Configure Environment Variables

Open PowerShell:

```powershell
$env:DB_URL="jdbc:postgresql://localhost:5432/samadhanpoint"
$env:DB_USER="postgres"
$env:DB_PASSWORD="YOUR_LOCAL_PASSWORD"
```

Replace `YOUR_LOCAL_PASSWORD` with your own PostgreSQL password.

Set any additional API credentials required by your application through environment variables. Never upload real passwords or API keys to GitHub.

### Step 4: Navigate to Backend

```bash
cd backend
```

### Step 5: Build Project

```bash
mvn clean package -DskipTests
```

### Step 6: Run Application

```bash
mvn spring-boot:run
```

### Step 7: Open Application

```text
http://localhost:8080
```

The application should be accessible locally if database connectivity and configuration are correct.

## 12. Deployment

The project has been configured for cloud deployment using Render.

Deployment components:

- GitHub for source code management.
- Render for application hosting.
- PostgreSQL for database management.
- Environment variables for application configuration.

**Deployment status:** Cloud deployment is currently under troubleshooting. Local setup is available as an alternative.

## 13. Security and Privacy

Important security considerations include:

- Role-based access control.
- Secure database connectivity.
- Environment-based configuration.
- Protection of API credentials.
- Input validation.
- Controlled access to complaint information.
- Responsible use of AI-assisted classification.

## 14. Testing and Evaluation

The application can be evaluated through:

- User registration and login testing.
- Complaint registration testing.
- Complaint classification testing.
- Department routing testing.
- Database connectivity testing.
- Role-based access testing.
- Complaint status update testing.
- SLA rule verification.
- API testing using Postman.
- Integration testing between backend and database.

## 15. Current Project Scope

The current project focuses on:

- Digital civic complaint registration.
- Role-based user management.
- Department and category management.
- AI-assisted complaint processing.
- Complaint priority and SLA rules.
- Complaint tracking and management.
- Location-related complaint information.

The exact availability of each feature depends on the current implementation and configuration.

## 16. Future Objectives and Enhancements

The following improvements are planned for future development.

### 16.1 Advanced AI Assistant
Develop a conversational AI assistant to guide citizens through complaint registration and provide helpful information.

### 16.2 Voice-Based Complaint Registration
Allow citizens to register complaints using voice input, making the platform more accessible.

### 16.3 WhatsApp Integration
Enable citizens to register complaints and receive updates through WhatsApp.

### 16.4 Mobile Application
Develop dedicated Android and iOS applications for easier access.

### 16.5 Real-Time Notifications
Provide instant notifications about complaint registration, assignment, progress, and resolution.

### 16.6 Predictive Analytics
Analyse historical complaint data to identify frequently reported issues and possible problem areas.

### 16.7 Advanced Location Intelligence
Use geographical information to identify complaint hotspots and improve civic planning.

### 16.8 Image-Based Complaint Verification
Allow citizens to submit photographs of civic problems and explore AI-assisted image analysis.

### 16.9 Emergency Complaint Management
Introduce an improved mechanism for identifying and prioritizing urgent public safety complaints.

### 16.10 Government System Integration
Explore integration with municipal and government grievance management systems.

### 16.11 Advanced Reporting and Analytics
Generate detailed reports about complaint volume, resolution time, department performance, and pending complaints.

### 16.12 Improved Identity Verification
Introduce additional verification mechanisms to improve account authenticity and platform security.

### 16.13 Automated Escalation
Explore automatic escalation of unresolved complaints when their SLA deadlines are exceeded.

### 16.14 Public Transparency Dashboard
Provide aggregated complaint statistics to help citizens understand civic service performance.

### 16.15 Accessibility Improvements
Improve accessibility through multilingual interfaces, voice assistance, and user-friendly navigation.

### 16.16 Cloud Scalability
Improve system scalability, reliability, monitoring, and deployment infrastructure.

## 17. Expected Impact

SamadhanPoint aims to create positive improvements in civic grievance management:

- Better citizen participation.
- Faster complaint processing.
- Improved transparency.
- Better departmental coordination.
- Reduced manual workload.
- Improved complaint accountability.
- More accessible public grievance services.
- Data-driven civic administration.

## 18. Project Information

| Detail | Information |
|---|---|
| Project Name | SamadhanPoint |
| Project Domain | Civic Technology |
| Project Type | B.Sc. IT Capstone Project |
| Backend | Java Spring Boot |
| Frontend | HTML, CSS, JavaScript |
| Database | PostgreSQL |
| AI Integration | AI-Assisted Processing |
| Developer | Simran Gupta |

## 19. Developer

**Simran Gupta**  
B.Sc. Information Technology

GitHub:  
https://github.com/simran09-git

Project Repository:  
https://github.com/simran09-git/SamadhanPoint

---

<p align="center">
  <b>SamadhanPoint</b><br>
  Turning Concerns into Solutions.
  <br><br>
  Building smarter and more transparent civic services.
</p>
