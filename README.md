# 🌟 Campus Recruitment Portal (Recruiter Service)

> **RecruiterService** — the recruiter module of the Campus Recruitment Portal (CareerStream), maintained as a standalone, deployed service.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Open%20Portal-22c55e?style=for-the-badge&logo=cloudflare&logoColor=white)](https://neerajsait.github.io/RecruiterService/)
[![Main Project](https://img.shields.io/badge/Main%20Repo-JFSDSDPProject-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/neerajsait/JFSDSDPProject)
[![Java CI with Maven](https://github.com/neerajsait/RecruiterService/actions/workflows/maven.yml/badge.svg)](https://github.com/neerajsait/RecruiterService/actions/workflows/maven.yml)

## 🚀 Live Deployment

The Recruiter Service is deployed on **Oracle Cloud Infrastructure (OCI)** and is accessible here:

🔗 **[Open the deployed Recruiter Portal](https://neerajsait.github.io/RecruiterService/)**

> The public URL is exposed through a Cloudflare Tunnel connected to the application running on Oracle Cloud. The free-tier instance may be slow on first load.

**Try it without signing up:** open the portal, go to Sign In, and click **Try Demo Recruiter**.

🎥 **Demo video:** [docs/CareerStream_Demo.mp4](docs/CareerStream_Demo.mp4)

---

## About

Backend for recruiters to manage job postings, view applications, schedule interviews, track tasks, and analyze recruitment data. It is the recruiter module of a campus placement management system, maintained and deployed as a standalone service.

**By the numbers:** 48 endpoints · 15 JUnit tests in CI · load-tested 200/200 requests (median 844 ms, p95 1.5 s, 4 Oct 2026) · deployed on Oracle Cloud with Docker.

---

## 🎓 Project History

This project began as an **academic team project**:

1. **Initial architecture:** the team built the Campus Recruitment Portal as three separate services, and this Recruiter Service was one of them.
2. **Consolidation:** consolidated the initial 3-service architecture into a modular monolith to optimize cloud hosting cost and deployment simplicity. That combined project lives in the main repository:
   🔗 **[JFSDSDPProject (main team repository)](https://github.com/neerajsait/JFSDSDPProject)**
3. **Standalone service (this repo):** after the team project, I took the Recruiter module and **updated it as an independent service**. I **containerized it with Docker** and **deployed it on a live Oracle Cloud Infrastructure (OCI) instance**.

### 🔀 How this repo differs from the main project

I maintain this repository on my own. Because of that, **this version may differ from the recruiter module in the main JFSDSDPProject repository, mainly in the UI**. The core recruiter functionality is the same, but the interface here has been updated separately for the deployed version.

---

## ✨ Features

- **Dashboard Overview** — live stats on open jobs, candidate applications, and interviews scheduled.
- **Dynamic Task Management** — recruiters can add personal recruitment tasks and mark them completed.
- **Job Posting Management** — post new openings, edit requirements, and manage maximum allowed applications.
- **Authentication & Security** — stateful HTTP sessions with custom interceptors, CSRF protection, and Content Security Policy (CSP) with dynamic nonces.
- **Secure Password Recovery** — "Forgot Password" system with 6-digit OTPs sent to the recruiter's email.
- **Automated Testing** — 15 JUnit 5 tests covering controllers, services, and email.
- **Application Monitoring** — Spring Boot Actuator health endpoint for deployment checks.
- **Continuous Integration (CI)** — GitHub Actions runs the Maven build and test suite on every push and pull request.
- **Containerized Deployment** — packaged with Docker and deployed on Oracle Cloud Infrastructure (OCI).

---

## 🏗️ Architecture

```
Browser (JSP pages)
    ↓ HTTPS (Cloudflare Tunnel)
Spring Boot 3.3.5 — controllers → services → repositories
    ↓
MySQL 8.0

Docker Compose on Oracle Cloud: app + MySQL + Cloudflare Tunnel
GitHub Actions CI: Maven build + 15 JUnit tests on every push
```

---

## 📸 Preview & Screenshots

### Main Page
![Main page](https://github.com/user-attachments/assets/08d35800-257e-4e52-8bbe-3947d9d9af59)

### Login Page
![Login page](https://github.com/user-attachments/assets/c342a4a0-c3ab-4841-90ea-816bee120d88)

### Dashboard & Home Page
![Dashboard and home page](https://github.com/user-attachments/assets/ed8ee36d-4e13-4d6a-a7b9-31a5b24dd143)

### Job Posting Page
![Job posting page](https://github.com/user-attachments/assets/1399481e-a4d2-4dad-bbff-ca08462e1d2e)

### New Job Posting Page
![New job posting page](https://github.com/user-attachments/assets/9f81ff9e-f2ed-4fbb-b07e-1ffb3e04e820)

### Profile Page
![Profile page](https://github.com/user-attachments/assets/ac032a80-a4af-46c5-a5ec-ab33bdf9b10f)

---

## 🧰 Tech Stack

- 🔧 **Languages**: Java 17, HTML, CSS, JavaScript
- 🌐 **Frontend**: JSP, custom CSS
- 🗄️ **Backend**: Spring Boot 3.3.5
- 🛢️ **Database**: MySQL 8.0
- 🔒 **Security**: Stateful HTTP sessions, custom session interceptors, anti-CSRF tokens, Content Security Policy (CSP) with dynamic nonces
- 🧪 **Testing & CI**: JUnit 5 (15 tests), GitHub Actions
- ☁️ **Deployment**: Docker, Oracle Cloud Infrastructure (OCI), Cloudflare Tunnel

---

## 🚀 Getting Started

### Prerequisites

- Java 17 (JDK)
- MySQL 8.0 running locally (for the manual run), or Docker (for the Compose run)

### Configuration

The app reads these environment variables:

| Variable | Purpose |
|---|---|
| `MYSQL_DATABASE` | Database name (default `jfsdsdpproject`) |
| `SPRING_DATASOURCE_USERNAME` | MySQL username |
| `SPRING_DATASOURCE_PASSWORD` | MySQL password |
| `SPRING_MAIL_USERNAME` | Gmail address for OTP emails |
| `SPRING_MAIL_PASSWORD` | Gmail App Password (not your main password) |

See `.env.example` for a template. Never commit a real `.env`.

### Run with Docker Compose (recommended)

```bash
git clone https://github.com/neerajsait/RecruiterService.git
cd RecruiterService
# create .env from .env.example and fill in your values
docker compose up -d --build
```

### Run manually

```bash
# 1. Clone the repository
git clone https://github.com/neerajsait/RecruiterService.git
cd RecruiterService

# 2. Create the database in MySQL
#    CREATE DATABASE jfsdsdpproject;

# 3. Set the environment variables listed above, then build and run
./mvnw clean install
./mvnw spring-boot:run
```

Once running, access the recruiter portal in your browser at `http://localhost:2007/recruiter/rlogin`.

### Run the tests

```bash
./mvnw test
```

---

## 📂 Structure

```
RecruiterService/
├── src/                    # Java source, JSP views, tests
├── docs/                   # Demo video and GitHub Pages landing page
├── .github/workflows/      # Java CI with Maven
├── Dockerfile
├── docker-compose.yml      # App + MySQL + Cloudflare Tunnel
├── .env.example            # Environment variable template
├── pom.xml                 # Maven build (Java 17, Spring Boot 3.3.5)
└── README.md
```

Deployment helper scripts (`start_and_notify.sh`, `watchdog.sh`) run on the Oracle Cloud instance: they start the Compose stack, watch for Cloudflare Tunnel URL changes, and email the new URL.

---

## 👨‍💻 Author

**Tiruveedhi Neeraj Venkata Sai**

- GitHub: [@neerajsait](https://github.com/neerajsait)
- LinkedIn: [neerajsait](https://www.linkedin.com/in/neerajsait/)
- Portfolio: [neerajsait.netlify.app](https://neerajsait.netlify.app/)
