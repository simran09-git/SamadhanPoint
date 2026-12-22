<p align="center">
  <img src="backend/src/main/resources/static/assets/samadhanpoint-logo.png"
       alt="SamadhanPoint Logo"
       width="200">
</p>

<h1 align="center">SamadhanPoint 2.0</h1>

<p align="center">
  <b>Turning Concerns into Solutions.</b><br>
  A Smart AI-Assisted Civic Grievance Management System
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-21-orange">
  <img src="https://img.shields.io/badge/Spring%20Boot-3.5.5-brightgreen">
  <img src="https://img.shields.io/badge/Database-PostgreSQL-blue">
  <img src="https://img.shields.io/badge/Status-Development-yellow">
  <img src="https://img.shields.io/badge/Project-B.Sc.%20IT-purple">
</p>

---

## About the Project

**SamadhanPoint 2.0** is an AI-assisted civic grievance management platform designed to make the process of reporting, tracking, and resolving public complaints easier, faster, and more transparent.

Citizens can submit complaints related to public issues, while administrators and government departments can manage, assign, monitor, and resolve those complaints through a centralized platform.

The system aims to reduce communication gaps between citizens and government departments through intelligent complaint classification, department routing, location-based information, and SLA-based tracking.

## Problem Statement

In many communities, citizens face difficulties when reporting civic problems such as:

- Poor road conditions and potholes.
- Water supply and drainage problems.
- Garbage collection and sanitation issues.
- Streetlight failures.
- Public infrastructure damage.
- Other municipal service-related problems.

Traditional complaint systems may involve manual processes, delayed responses, and a lack of transparency.

SamadhanPoint provides a centralized digital solution to address these challenges.

## Objectives

1. Provide citizens with a simple platform to register civic complaints.
2. Improve complaint classification and department assignment.
3. Reduce manual work through AI-assisted processing.
4. Provide transparent complaint tracking.
5. Monitor complaint resolution using SLA deadlines.
6. Improve communication between citizens and departments.
7. Support accountability through role-based access.
8. Make civic grievance management more efficient.

## Key Features

### 1. Citizen Complaint Registration
- Register civic complaints through an online platform.
- Submit complaint descriptions and relevant information.
- Select complaint categories.
- Provide location information.

### 2. AI-Assisted Complaint Classification
- Analyse complaint descriptions.
- Assist in identifying complaint categories.
- Suggest appropriate departments.
- Support priority identification.

### 3. Department Routing
- Route complaints to relevant departments.
- Support department-wise complaint management.
- Reduce manual complaint assignment.

### 4. GPS and Location Support
- Support location-based complaint information.
- Help identify the geographical area of reported issues.
- Improve location-based complaint handling.

### 5. SLA-Based Complaint Tracking
- Maintain complaint resolution deadlines.
- Support HIGH, MEDIUM, and LOW priority levels.
- Monitor pending and overdue complaints.

### 6. Role-Based Access Control

The platform supports five user roles:

| Role | Responsibility |
|---|---|
| CITIZEN | Register and track complaints |
| ADMIN | Manage the overall platform |
| DEPARTMENT_HEAD | Monitor department complaints |
| WORKER | Handle assigned complaints |
| AUDITOR | Review complaint records and accountability |

### 7. Dashboard
- Citizen dashboard.
- Admin dashboard.
- Department management.
- Complaint status monitoring.
- Complaint tracking.

### 8. Multilingual Support
The platform is designed to support communication in:

- English
- Hindi
- Marathi

## Technology Stack

### Backend
- Java 21
- Spring Boot 3.5.5
- Spring Data JPA
- RESTful Web Services
- Maven

### Database
- PostgreSQL

### Frontend
- HTML5
- CSS3
- JavaScript

### AI Integration
- AI-assisted complaint processing
- Groq API integration
- Rule-based fallback mechanisms

### Deployment and Tools
- Git
- GitHub
- Docker
- Render
- Postman
- IntelliJ IDEA / VS Code

## System Architecture

```text
             CITIZEN
                |
                v
        FRONTEND INTERFACE
          HTML / CSS / JS
                |
                v
          REST API LAYER
           SPRING BOOT
                |
       +--------+--------+
       |                 |
       v                 v
  AI PROCESSING     BUSINESS LOGIC
       |                 |
       +--------+--------+
                |
                v
          POSTGRESQL
                |
                v
       ADMIN / DEPARTMENT
         MANAGEMENT
