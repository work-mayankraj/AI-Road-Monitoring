# RoadGuard AI
### Intelligent Road Monitoring & Civic Infrastructure Management

**Building safer roads through intelligent monitoring, geospatial visualization, and digital civic reporting.**

RoadGuard AI is a web-based road monitoring and civic complaint management platform designed to simplify pothole reporting, visualize road infrastructure issues, and streamline complaint resolution.

The platform provides a citizen-facing interface for reporting road issues and an administrative interface for managing and tracking complaints. Its architecture is designed to support future integration of computer vision technologies for automated pothole detection.

---

## 1. Project Overview

Road infrastructure deterioration, particularly potholes, presents significant challenges for road safety, transportation efficiency, and urban maintenance.

Traditional reporting processes can be fragmented and lack centralized visibility.

RoadGuard AI addresses these challenges through a unified digital platform that connects citizens, road-condition reporting, geospatial visualization, and administrative complaint management.

### Project Objectives

- Simplify road damage reporting for citizens.
- Centralize road issue and complaint information.
- Enable location-based visualization of reported issues.
- Improve transparency in complaint tracking.
- Establish an extensible architecture for AI-powered road analysis.

## 2. Key Features

| Module | Capabilities |
|---|---|
| User Management | Registration, login, JWT authentication |
| Road Uploads | Image uploads and video preview frame processing |
| Detection Management | Detection records, confidence values and verification |
| Geospatial Visualization | Interactive map-based issue visualization |
| Complaint Management | Complaint creation, tracking and status updates |
| Administration | User, upload, detection and complaint oversight |
| Access Control | Role-based authorization for users and administrators |

## 3. System Architecture

RoadGuard AI follows a layered architecture that separates the presentation layer, application services, persistence layer, and planned machine learning integration.

```text
                 CLIENT LAYER
          ┌──────────────────────┐
          │   Citizen Portal     │
          │   Admin Dashboard    │
          └──────────┬───────────┘
                     │
                HTTP / JWT
                     │
                     ▼
             APPLICATION LAYER
          ┌──────────────────────┐
          │   Spring Boot API    │
          │                      │
          │ Authentication       │
          │ Upload Management    │
          │ Detection Services   │
          │ Complaint Services   │
          └──────────┬───────────┘
                     │
                     ▼
             PERSISTENCE LAYER
          ┌──────────────────────┐
          │     PostgreSQL       │
          │                      │
          │ Users                │
          │ Uploads               │
          │ Detections            │
          │ Complaints            │
          └──────────────────────┘

          FUTURE ML INTEGRATION
          ┌──────────────────────┐
          │ Python / YOLO        │
          │ OpenCV               │
          │ Automated Detection │
          └──────────────────────┘
```

## 4. Technology Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, Tailwind CSS, JavaScript |
| Mapping | Leaflet.js, OpenStreetMap |
| Backend | Java 17, Spring Boot 3.3.5 |
| Security | Spring Security, JWT |
| ORM | Spring Data JPA, Hibernate |
| Database | PostgreSQL |
| Build Tool | Maven |
| Containerization | Docker Compose |
| Planned AI/ML | Python, YOLO, OpenCV |

## 5. Backend Design

The backend provides RESTful APIs for application functionality and data management.

### Core Domain Entities

| Entity | Responsibility |
|---|---|
| User | User identity, authentication and roles |
| Upload | Uploaded media and associated frames |
| Detection | Individual pothole detection records |
| Complaint | Citizen complaints and resolution status |

### Authentication and Authorization

The application implements:

- JWT-based authentication.
- BCrypt password hashing.
- Role-based access control.
- Protected administrative endpoints.
- User-specific resource authorization.
- Backend-enforced permission checks.

## 6. API Reference

All API responses use JSON unless otherwise specified.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Authenticate user |
| GET | `/api/auth/me` | Retrieve current user |
| POST | `/api/uploads` | Create a media upload |
| GET | `/api/uploads` | Retrieve user uploads |
| GET | `/api/uploads/{id}` | Retrieve upload details |
| GET | `/api/detections` | Retrieve detections |
| GET | `/api/detections/{id}` | Retrieve detection details |
| PATCH | `/api/detections/{id}/status` | Update detection status |
| POST | `/api/complaints` | Submit a complaint |
| GET | `/api/complaints` | Retrieve complaints |
| PATCH | `/api/complaints/{id}` | Edit pending complaint |
| GET | `/api/admin/complaints` | Retrieve all complaints |
| PATCH | `/api/admin/complaints/{id}/status` | Update complaint status |

Authenticated endpoints require:

`Authorization: Bearer <token>`

## 7. Database

PostgreSQL is used as the primary relational database.

The application manages the following principal data relationships:

- Users and their uploaded media.
- Uploads and their associated frames.
- Frames and their detection records.
- Complaints and associated confirmed detections.

Database tables are managed through the application's JPA configuration. A reference SQL schema is also provided.

## 8. Installation and Configuration

### Prerequisites

- Java Development Kit 17 or later
- Maven
- PostgreSQL 14 or later
- Docker and Docker Compose (optional)
- Node.js (for frontend development server)
- Git

### Step 1 — Clone the Repository

```bash
git clone https://github.com/work-mayankraj/AI-Road-Monitoring.git

cd AI-Road-Monitoring
```

### Step 2 — Start PostgreSQL

```bash
docker compose up -d
```

Default local development configuration:

| Parameter | Value |
|---|---|
| Database | `roadguard` |
| Username | `postgres` |
| Password | `postgres` |
| Port | `5432` |

### Step 3 — Configure Environment

Configure the database and security environment variables before running the backend.

```bash
export DB_URL="jdbc:postgresql://localhost:5432/roadguard"
export DB_USERNAME="postgres"
export DB_PASSWORD="your_password"

export JWT_SECRET="your_base64_encoded_secret"
```

Generate a suitable JWT secret using:

```bash
openssl rand -base64 32
```

### Step 4 — Start Backend

```bash
cd backend
mvn spring-boot:run
```

Backend:

`http://localhost:8080`

### Step 5 — Start Frontend

Open a separate terminal:

```bash
cd frontend
npx serve .
```

Frontend:

`http://localhost:3000`

Refer to the environment configuration section in the backend README or application configuration for additional settings.

## 9. Current Implementation Status

| Component | Status |
|---|---|
| Web frontend | Implemented |
| Spring Boot REST APIs | Implemented in code |
| JWT authentication | Implemented in code |
| Role-based authorization | Implemented in code |
| PostgreSQL configuration | Implemented in code |
| Upload and complaint workflows | Implemented in code |
| Mock detection engine | Implemented |
| YOLO-based detection | Planned |
| Original video processing | Planned |
| Production deployment | Pending |

**Implementation note:** The current `MockDetectionEngine` generates sample detection records. Real computer vision-based pothole detection has not yet been integrated. The frontend currently extracts up to six preview frames from videos; the original video is not uploaded. The backend also requires compilation and validation against a running PostgreSQL database.

## 10. Future Development

The following enhancements are planned:

1. **AI-Based Detection:** Integrate YOLO and OpenCV for automated pothole detection.
2. **Video Processing:** Develop a dedicated machine learning service for processing original video files.
3. **Geospatial Intelligence:** Improve location-based road issue analysis.
4. **AI-Assisted Reporting:** Explore automated complaint classification and summarization.
5. **Analytics Dashboard:** Introduce road-condition statistics and reporting.
6. **Cloud Deployment:** Deploy the frontend, backend, and database using a production-ready infrastructure.

## 11. Repository Structure

```text
AI-Road-Monitoring/
│
├── frontend/
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   ├── dashboard.html
│   ├── upload.html
│   ├── processing.html
│   ├── map.html
│   ├── complaint.html
│   ├── admin.html
│   └── app.js
│
├── backend/
│   └── src/
│
├── database/
│   └── schema.sql
│
├── docker-compose.yml
└── README.md
```

## 12. Contributing

Contributions and technical suggestions are welcome.

1. Fork the repository.
2. Create a dedicated feature branch.
3. Implement and test your changes.
4. Submit a pull request with a clear description.

## 13. License

Refer to the repository for applicable licensing information.

---

## Project Information

**Project:** RoadGuard AI  
**Repository:** [AI-Road-Monitoring](https://github.com/work-mayankraj/AI-Road-Monitoring)  
**Domain:** Intelligent Transportation Systems · Computer Vision · Civic Technology

*Engineering technology for safer roads and more responsive infrastructure management.*