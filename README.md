```markdown
# <p align="center">
  <img src="backend/src/main/resources/static/assets/samadhanpoint-logo.png"
       alt="SamadhanPoint Logo"
       width="200">
</p>

<h1 align="center">SamadhanPoint 2.0</h1>

<p align="center">
  <b>Turning Concerns into Solutions.</b><br>
  A Smart AI-Assisted Civic Grievance Management System
</p> SamadhanPoint
### Turning Concerns into Solutions.
**AI-Assisted Multilingual Citizen Grievance Management System**

![Java](https://img.shields.io/badge/Java-21-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5-green)
![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-blue)
![Frontend](https://img.shields.io/badge/Frontend-HTML%20%7C%20CSS%20%7C%20JavaScript-yellow)
![Deployment](https://img.shields.io/badge/Deployment-Render-purple)
![Status](https://img.shields.io/badge/Project-Active%20Development-brightgreen)

---

## 📌 About the Project

SamadhanPoint is an AI-assisted citizen grievance management platform designed to improve the way public complaints are submitted, processed, assigned and resolved.

The platform connects citizens with appropriate government departments through intelligent complaint classification, multilingual processing, automatic department routing and SLA monitoring.

It promotes transparency, accountability and efficient grievance resolution through role-based portals and human-assisted decision-making.

## 🎯 Project Objectives

- Simplify public complaint registration.
- Provide multilingual accessibility to citizens.
- Automate complaint classification and prioritization.
- Route complaints to appropriate government departments.
- Improve transparency through complaint tracking.
- Monitor resolution deadlines using SLA management.
- Improve accountability through role-based access.
- Support data-driven administrative decisions.

## ✨ Key Features

### 🤖 AI-Assisted Complaint Triage
- Language detection and translation.
- Complaint category classification.
- Priority identification.
- Duplicate complaint similarity detection.
- Human-review signals.

### 🌐 Multilingual Support
- English
- Hindi
- Marathi

### 📍 GPS-Based Location
- Browser-based location capture.
- Reverse geocoding.
- Ward and zone mapping.

### 🏢 Smart Department Routing
- Automatic department identification.
- Worker assignment.
- Department-wise complaint management.

### ⏱️ SLA Monitoring
- Priority-based deadlines.
- Resolution countdown.
- SLA breach detection.

### 👥 Role-Based Access Control

| User Role | Responsibilities |
|---|---|
| CITIZEN | Register, submit complaints, track status and raise appeals. |
| ADMIN | Manage users, monitor complaints, analytics and reports. |
| DEPARTMENT_HEAD | Review complaints and assign workers. |
| WORKER | Handle assigned complaints and update resolution status. |
| AUDITOR | Access audit trails, evaluation metrics and reports. |

### Additional Features
- Notification system.
- Complaint appeals.
- Analytics dashboard.
- PDF and CSV report generation.
- Evidence upload.
- Complaint resolution workflow.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Backend | Java 21, Spring Boot 3.5 |
| Frontend | HTML5, CSS3, JavaScript |
| Database | PostgreSQL |
| API | RESTful Web Services |
| AI Integration | OpenAI Responses API |
| AI Fallback | Java Rule-Based Engine |
| Location Services | Browser Geolocation API, OpenStreetMap |
| Build Tool | Apache Maven |
| Deployment | Render |
| Containerization | Docker, Docker Compose |
| Version Control | Git, GitHub |

## 🏗️ System Architecture

```text
          CITIZEN / ADMIN / WORKER
                    |
                    ▼
              WEB INTERFACE
             HTML / CSS / JS
                    |
                    ▼
           SPRING BOOT BACKEND
                 REST APIs
                    |
          ┌─────────┼─────────┐
          ▼         ▼         ▼
       AI TRIAGE  ROUTING     SLA
          |         |         |
          └─────────┼─────────┘
                    |
                    ▼
                POSTGRESQL
                    |
                    ▼
            REPORTS & ANALYTICS
```

## 🔄 Application Workflow

1. Citizen registers and submits a complaint.
2. System analyzes the complaint using AI-assisted triage.
3. Language, category and priority are identified.
4. Complaint is routed to the appropriate department.
5. Department Head reviews and assigns a worker.
6. Worker processes the complaint and updates its status.
7. Resolution evidence and notes are submitted.
8. Citizen verifies the resolution or raises an appeal.
9. Admin or Department Head reviews escalated complaints.

## 🤖 AI Integration

The AI layer uses the OpenAI Responses API when `OPENAI_API_KEY` is configured.

It assists with:

- Language detection and English translation.
- Complaint category classification.
- Priority identification.
- Duplicate complaint similarity.
- Human-review signals.

**Fallback Mechanism:** A deterministic Java rule-based engine helps the application operate when the OpenAI API is unavailable.

AI remains assistive. Java backend rules control authoritative department routing, ward mapping, SLA, access control and complaint workflows.

## 🚀 Local Installation & Setup

SamadhanPoint can be run locally without depending on cloud hosting.

### Prerequisites

Install the following:

- Java 21 or higher
- Apache Maven 3.9+
- PostgreSQL 16+ or 18
- Git
- Visual Studio Code or another Java IDE

### 1. Clone the Repository

```bash
git clone https://github.com/simran09-git/SamadhanPoint.git
cd SamadhanPoint
```

### 2. Create PostgreSQL Database

Using PostgreSQL:

```sql
CREATE DATABASE samadhanpoint;
```

Skip this step if the database already exists.

### 3. Configure Environment Variables

Open PowerShell in the project directory.

```powershell
$env:DB_URL="jdbc:postgresql://localhost:5432/samadhanpoint"
$env:DB_USER="postgres"
$env:DB_PASSWORD="YOUR_POSTGRES_PASSWORD"
```

Replace `YOUR_POSTGRES_PASSWORD` with your actual PostgreSQL password.

Optional AI configuration:

```powershell
$env:OPENAI_API_KEY="YOUR_API_KEY"
```

Never upload actual database passwords or API keys to GitHub.

### 4. Navigate to Backend

```bash
cd backend
```

### 5. Build the Application

```bash
mvn clean package -DskipTests
```

### 6. Run the Application

```bash
mvn spring-boot:run
```

Alternatively, run the generated JAR:

```bash
java -jar .\target\samadhanpoint.jar
```

### 7. Access the Application

Open your browser:

**http://localhost:8080**

Your application should now be accessible locally.

## 🐳 Docker Setup

Docker and Docker Compose are supported.

From the project root directory:

```bash
docker compose up --build
```

Access the application:

```text
http://localhost:8080
```

Ensure the required database configuration is available to Docker.

## ☁️ Cloud Deployment

**Deployment Platform:** Render

SamadhanPoint is designed for cloud deployment using a Spring Boot web service and a managed PostgreSQL database.

Configure the following environment variables:

| Variable | Purpose |
|---|---|
| DB_URL | PostgreSQL connection URL |
| DB_USER | Database username |
| DB_PASSWORD | Database password |
| PORT | Application port |
| OPENAI_API_KEY | Optional AI integration key |
| OPENAI_MODEL | Optional AI model configuration |

Deployment availability depends on hosting infrastructure and database connectivity.

Local execution is supported independently of cloud hosting.

## 🔐 Security & Responsible AI

- Role-based access control.
- Server-side complaint validation.
- SHA-256 password hashing.
- Session-based authentication.
- Server-authoritative department routing.
- Human review for uncertain or high duplicate-risk cases.
- Environment-based configuration for sensitive credentials.

**Production Improvement Considerations:**

- Spring Security.
- BCrypt or Argon2 password hashing.
- HTTPS.
- Rate limiting.
- Secure evidence storage.
- Stronger session management.

## 🧪 Testing & Evaluation

The repository includes an academic evaluation and engineering evidence package.

| Resource | Description |
|---|---|
| `evaluation/ground_truth.csv` | De-identified multilingual ground truth |
| `evaluation/evaluate.py` | Classification accuracy and macro F1 evaluation |
| `evaluation/BASELINE_COMPARISON.md` | Manual baseline comparison |
| `evaluation/SECURITY_ROBUSTNESS_TESTS.md` | Security and workflow experiments |
| `docs/MODEL_SYSTEM_CARD.md` | AI architecture and safeguards |
| `docs/API_CONTRACTS.md` | REST API contracts |

GitHub Actions CI workflow supports Maven verification and Docker build checks.

## 🔮 Future Scope & Objectives

SamadhanPoint can be extended with advanced technologies to improve citizen engagement, accessibility, security and administrative efficiency.

### 1. Advanced AI Assistant
Improve complaint understanding through advanced AI models and contextual analysis.

### 2. Voice-Based Complaint Registration
Allow citizens to submit complaints using voice input and speech-to-text technology.

### 3. WhatsApp Integration
Provide complaint registration assistance and status notifications through WhatsApp.

### 4. Mobile Application
Develop Android and iOS applications for easier access to grievance services.

### 5. Real-Time Notifications
Introduce instant notifications through email, SMS and mobile push notifications.

### 6. Predictive Analytics
Analyze historical complaint data to identify recurring public issues and predict complaint trends.

### 7. Advanced Location Intelligence
Introduce interactive maps, geographic complaint visualization and hotspot identification.

### 8. Digital Identity Verification
Improve user verification and reduce fraudulent complaint submissions.

### 9. Advanced Security
Implement stronger authentication, encryption, audit monitoring and enhanced access control.

### 10. Cloud Scalability
Improve infrastructure scalability to support more citizens, departments and complaint records.

### 11. Smart Emergency Management
Introduce an emergency complaint prioritization mechanism for urgent public safety issues.

### 12. Government Integration
Explore integration with existing municipal and government grievance management platforms.

*These features represent planned enhancements and are not claimed as currently implemented.*

## 🎓 Project Information

| Field | Details |
|---|---|
| Project Name | SamadhanPoint |
| Domain | Civic Technology / GovTech |
| Application | Web-Based Multilingual Grievance Management System |
| Backend | Java Spring Boot |
| Database | PostgreSQL |
| Deployment Platform | Render |
| Project Type | Academic / B.Sc. IT Capstone Project |

## 👩‍💻 Developer

**Simran Gupta**

B.Sc. Information Technology

GitHub: [@simran09-git](https://github.com/simran09-git)

Repository: [SamadhanPoint](https://github.com/simran09-git/SamadhanPoint)

---

### SamadhanPoint – Turning Concerns into Solutions.

*Building a smarter, faster and more transparent grievance management experience.*
```

### Ab kya karna hai?

1. VS Code mein root folder ka `README.md` open karo.
2. Purana content replace karo.
3. Upar diya complete Markdown paste karo.
4. `Ctrl + S` press karo.

Uske baad hum sirf README ko GitHub par push karenge.
