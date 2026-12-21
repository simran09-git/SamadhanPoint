# 🏛️ SamadhanPoint
### Turning Concerns into Solutions.

<p align="center">
  <strong>AI-Assisted Multilingual Citizen Grievance Management System</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-21-orange?logo=openjdk" />
  <img src="https://img.shields.io/badge/Spring%20Boot-3.5-brightgreen?logo=springboot" />
  <img src="https://img.shields.io/badge/PostgreSQL-16%2B-blue?logo=postgresql" />
  <img src="https://img.shields.io/badge/Frontend-HTML%20%7C%20CSS%20%7C%20JS-orange" />
  <img src="https://img.shields.io/badge/Deployment-Render-purple" />
  <img src="https://img.shields.io/badge/Project-B.Sc.IT-success" />
</p>

---

## 📌 About the Project

**SamadhanPoint** is an AI-assisted citizen grievance management platform developed to improve the way public complaints are submitted, processed, assigned and resolved.

The platform connects citizens with the appropriate government departments through intelligent complaint classification, multilingual processing, automatic department routing and SLA monitoring.

It promotes transparency, accountability and efficient grievance resolution through role-based portals and human-assisted decision-making.

## ✨ Key Features

- 🤖 **AI-Assisted Complaint Triage** – Language detection, translation, category classification, priority identification and duplicate similarity detection.
- 🌐 **Multilingual Support** – English, Hindi and Marathi.
- 📍 **GPS-Based Location** – Location capture, reverse geocoding and Ward/Zone mapping.
- 🏢 **Smart Department Routing** – Automatic department identification and worker assignment.
- ⏱️ **SLA Monitoring** – Priority-based deadlines, countdown and breach detection.
- 👥 **Role-Based Access Control** – Dedicated portals for five user roles.
- 🔔 **Notification System** – Complaint updates and appeal notifications.
- ⚖️ **Complaint Appeals** – Human review and escalation workflow.
- 📊 **Analytics Dashboard** – Administrative monitoring and evaluation.
- 📄 **Report Generation** – PDF and CSV exports.
- 📎 **Evidence Upload** – Multiple image and PDF attachments.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Backend | Java 21, Spring Boot 3.5 |
| Frontend | HTML5, CSS3, JavaScript |
| Database | PostgreSQL 16+ / 18 |
| API | RESTful Web Services |
| AI Integration | OpenAI Responses API |
| AI Fallback | Java Rule-Based Engine |
| Location Services | Browser Geolocation API, OpenStreetMap |
| Build Tool | Apache Maven |
| Deployment | Render |
| Containerization | Docker, Docker Compose |
| Version Control | Git, GitHub |

## 👥 User Roles & Responsibilities

| User Role | Responsibilities |
|---|---|
| CITIZEN | Register, submit complaints, track status and raise appeals. |
| ADMIN | Manage users, monitor complaints, analytics and reports. |
| DEPARTMENT_HEAD | Review department complaints and assign workers. |
| WORKER | Handle assigned tasks and update resolution status. |
| AUDITOR | Access audit trails, evaluation metrics and reports. |

## 🏗️ System Architecture

SamadhanPoint follows a layered architecture connecting the frontend, backend, database and external services.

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
             ┌──────────┼──────────┐
             ▼          ▼          ▼
          AI TRIAGE   ROUTING      SLA
             |          |          |
             └──────────┼──────────┘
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
3. Language, category, priority and department are identified.
4. Complaint is routed according to department and ward.
5. Department Head reviews and assigns a worker.
6. Worker processes the complaint and updates its status.
7. Worker submits resolution evidence and notes.
8. Citizen verifies the resolution or raises an appeal.
9. Admin/Department Head reviews escalated complaints.

## 🤖 AI Integration

The AI layer uses the **OpenAI Responses API** when `OPENAI_API_KEY` is configured.

It assists with:

- Language detection and English translation.
- Complaint category classification.
- Priority identification.
- Duplicate complaint similarity.
- Human-review signals.

**Fallback Mechanism:** A deterministic Java rule-based engine keeps the application operational when the OpenAI API is unavailable.

AI remains assistive. Java backend rules control authoritative department routing, ward mapping, SLA, access control and complaint workflows.

## 🚀 Local Installation & Setup

### Prerequisites

- Java 21 or higher
- Apache Maven 3.9+
- PostgreSQL 16+ / 18
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/simran09-git/SamadhanPoint.git
cd SamadhanPoint
```

### 2. Create PostgreSQL Database

Using PowerShell:

```powershell
& "C:\Program Files\PostgreSQL\18\bin\psql.exe" -U postgres -h localhost -p 5432 -c "CREATE DATABASE samadhanpoint;"
```

Skip this step if the database already exists.

### 3. Configure Database Password

```powershell
$env:DB_PASSWORD="YOUR_POSTGRES_PASSWORD"
```

### 4. Build the Application

```powershell
cd backend
mvn clean package -DskipTests
```

### 5. Run the Application

```powershell
java -jar .\target\samadhanpoint.jar
```

### 6. Access the Application

Open your browser:

`http://localhost:8080`

## 🐳 Docker Setup

Docker and Docker Compose are supported.

From the repository's Docker Compose directory, execute:

```bash
docker compose up --build
```

Access the application at:

`http://localhost:8080`

## ☁️ Cloud Deployment

**Deployment Platform: Render**

SamadhanPoint is designed for cloud deployment using a single Spring Boot web service that serves both frontend and backend.

A managed PostgreSQL database is recommended for persistent hosting.

Configure the following environment variables:

| Variable | Purpose |
|---|---|
| DB_URL | PostgreSQL connection URL |
| DB_USER | Database username |
| DB_PASSWORD | Database password |
| PORT | Application port |
| OPENAI_API_KEY | Optional OpenAI API key |
| OPENAI_MODEL | Optional AI model configuration |

Never expose database credentials or API keys in source control.

## 🔐 Security & Responsible AI

- Role-based access control.
- Server-side complaint validation.
- SHA-256 password hashing.
- Session-based authentication.
- Server-authoritative department routing.
- Human review for uncertain or high duplicate-risk cases.
- Environment-based configuration for sensitive credentials.

**Production Considerations:** A real municipal deployment should additionally implement Spring Security, BCrypt/Argon2, persistent sessions or JWT, HTTPS, rate limiting and secure evidence storage.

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

## 🎓 Project Information

| Field | Details |
|---|---|
| Project Name | SamadhanPoint |
| Domain | Civic Technology / GovTech |
| Application | Web-Based Multilingual Grievance Management System |
| Backend | Java Spring Boot |
| Database | PostgreSQL |
| Deployment | Render |

## 👩‍💻 Developer

**Simran Gupta**

B.Sc. Information Technology

GitHub: [@simran09-git](https://github.com/simran09-git)

**Repository:** [SamadhanPoint](https://github.com/simran09-git/SamadhanPoint)

---

<p align="center">
  <strong>SamadhanPoint – Turning Concerns into Solutions.</strong>
  <br>
  Building a smarter, faster and more transparent grievance management experience.
</p>
