# SignLingo AI — Real-Time Sign Language Learning & Assessment Platform

<p align="left">
  <img src="https://img.shields.io/badge/Python-0F172A?style=flat-square&logo=python&logoColor=3B82F6" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-0F172A?style=flat-square&logo=fastapi&logoColor=38BDF8" alt="FastAPI" />
  <img src="https://img.shields.io/badge/React.js-0F172A?style=flat-square&logo=react&logoColor=38BDF8" alt="React" />
  <img src="https://img.shields.io/badge/MySQL-0F172A?style=flat-square&logo=mysql&logoColor=3B82F6" alt="MySQL" />
  <img src="https://img.shields.io/badge/OpenCV_%2B_MediaPipe-0F172A?style=flat-square&logo=opencv&logoColor=8B5CF6" alt="OpenCV MediaPipe" />
  <img src="https://img.shields.io/badge/Docker_%2B_Nginx-0F172A?style=flat-square&logo=docker&logoColor=38BDF8" alt="Docker Nginx" />
  <img src="https://img.shields.io/badge/License-MIT-0F172A?style=flat-square&color=8B5CF6" alt="MIT License" />
</p>

An end-to-end American Sign Language (ASL) learning, real-time gesture evaluation, and objective assessment platform built during the **Infosys Springboard Virtual Internship 7.0 (Batch 1 — AI Track)**.

---

## Platform Preview

| Landing Page | Admin Control Center (38 ms P95 Telemetry) |
| :---: | :---: |
| ![Landing Page](./docs/signlingo_landing.png) | ![Admin Portal](./docs/signlingo_admin_portal.png) |

| Learner Dashboard | Accessibility & Assistive Trainer |
| :---: | :---: |
| ![Learner Dashboard](./docs/signlingo_learner_dashboard.png) | ![Accessibility Trainer](./docs/signlingo_accessibility_trainer.png) |

---

## System Architecture

    [ React.js + Tailwind CSS Frontend ]  ◄── Web Speech API Voice Coaching & Assistive UI
                    │
                    │ HTTPS / WebSockets (38 ms P95 Latency)
                    ▼
             [ Nginx Reverse Proxy ]
                    │
                    ▼
           [ FastAPI API Gateway ]  ──► JWT / OAuth2 RBAC (Learner, Instructor, Trainer, Admin)
              │               │
              ▼               ▼
     [ CV & ML Pipeline ]   [ Assessment & Analytics Engine ]
     - OpenCV + MediaPipe     - Stateful 26-letter ASL session tracker
       (3D Hands & Pose)      - 80%+ auto-advance evaluation loop
     - scikit-learn RF        - 5-factor Pandas/NumPy weighted scoring
       gesture classifier     - ReportLab PDF certs + CSV reports
                                          │
                                          ▼
                                   [ MySQL Database ]

---

## Key Engineering Highlights

- **Real-Time Computer Vision & Voice Coaching:** Extracts 3D hand and pose landmarks with OpenCV and MediaPipe (Hands & Pose), classifies gestures via a scikit-learn Random Forest classifier, and delivers live Web Speech API voice coaching.
- **Low-Latency Streaming & Multi-Role Auth:** FastAPI backend with MySQL and WebSocket streams achieving **38 ms P95 latency**, paired with JWT/OAuth2 role-based portals for Learners, Instructors, Accessibility Trainers, and Admins.
- **Objective Assessment Engine:** Stateful session tracking across a 26-letter ASL curriculum evaluating hand shape, motion trajectory, stability, and timing—auto-advancing learners at **80%+ gesture accuracy** with targeted feedback.
- **Weighted Analytics & Certification:** 5-factor Pandas/NumPy scoring model (**Gesture Accuracy 40%**, **Assessments 25%**, **Lesson Completion 15%**, **Practice Consistency 10%**, **Skill Improvement 10%**) issuing automated ReportLab PDF certificates and CSV progress reports.
- **Assistive Accessibility Controls:** High-contrast overlays, +30% dampened motion tolerance, 150% enlarged landmarks, and visual captions.
- **Containerized Deployment & Verification:** Multi-container setup using Docker, Docker Compose, and Nginx reverse proxy, verified across **15/15 end-to-end tests**.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend & API** | Python, FastAPI, WebSockets, JWT / OAuth2, MySQL |
| **Computer Vision & ML** | OpenCV, MediaPipe, scikit-learn, Pandas, NumPy |
| **Frontend** | React.js, Tailwind CSS, Web Speech API |
| **Infrastructure & Reporting** | Docker, Docker Compose, Nginx, ReportLab |

---

## Repository Structure

    Sign-Language-Learning-Assessment-Platform/
    ├── backend/            # FastAPI API gateway, auth, assessment engine & WebSockets
    ├── docs/               # Platform UI screenshots
    ├── frontend/           # React.js + Tailwind CSS web portals & assistive UI
    ├── ml/models/          # Trained gesture classification models
    ├── preprocessing/      # Landmark extraction & dataset preprocessing scripts
    ├── experiments/        # Model training & evaluation runs
    ├── scripts/            # Utility & setup scripts
    ├── Dockerfile          # Service container build definition
    ├── docker-compose.yml  # Multi-container orchestration
    └── nginx.conf          # Reverse proxy configuration

---

## Quick Start (Docker)

1. **Clone the repository:**
   `git clone https://github.com/UtkarshDeore7/Sign-Language-Learning-Assessment-Platform.git`
2. **Navigate into the project folder:**
   `cd Sign-Language-Learning-Assessment-Platform`
3. **Configure environment variables** *(MySQL & JWT settings as needed)*, then **build and start all services:**
   `docker compose up --build`

---

## License

Released under the [MIT License](./LICENSE).
