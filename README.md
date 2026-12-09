# SignLingo AI — Real-Time Sign Language Learning & Assessment Platform

An end-to-end American Sign Language (ASL) learning, real-time gesture recognition, and objective assessment platform built during **Infosys Springboard Virtual Internship 7.0 (Batch 1 — AI Track)**.

## Key Capabilities
- **Real-Time Computer Vision & Voice Coaching:** Extracts 3D hand and pose landmarks with OpenCV and MediaPipe (Hands & Pose), classifies gestures via a scikit-learn Random Forest model, and delivers live Web Speech API voice coaching.
- **Objective Assessment Engine:** Stateful session tracking across a 26-letter ASL curriculum evaluating hand shape, motion trajectory, stability, and timing—auto-advancing learners at 80%+ accuracy with targeted feedback.
- **Weighted Analytics & Certification:** 5-factor Pandas/NumPy scoring model (Gesture Accuracy 40%, Assessments 25%, Lesson Completion 15%, Practice Consistency 10%, Skill Improvement 10%) generating ReportLab PDF certificates and CSV progress reports.
- **Multi-Role Architecture & Accessibility:** React.js + Tailwind CSS frontend backed by a FastAPI gateway, MySQL, WebSocket streams (38 ms P95 latency), JWT/OAuth2 role-based portals (Learners, Instructors, Accessibility Trainers, Admins), and assistive controls (high-contrast overlays, +30% dampened motion tolerance, 150% enlarged landmarks, visual captions).
- **Containerized Deployment & Testing:** Containerized with Docker, Docker Compose, and Nginx reverse proxy, verified with a 15/15 end-to-end test suite.

## Tech Stack
- **Backend & API:** Python, FastAPI, WebSockets, JWT / OAuth2, MySQL
- **Computer Vision & ML:** OpenCV, MediaPipe, scikit-learn, Pandas, NumPy
- **Frontend:** React.js, Tailwind CSS, Web Speech API
- **Infrastructure & Reports:** Docker, Docker Compose, Nginx, ReportLab

## Repository Structure
```text
Sign-Language-Learning-Assessment-Platform/
├── backend/            # FastAPI API gateway, auth, assessment engine & WebSockets
├── frontend/           # React.js + Tailwind CSS web portals & assistive UI
├── ml/models/          # Trained gesture classification models
├── preprocessing/      # Landmark extraction & dataset preprocessing scripts
├── experiments/        # Model training & evaluation runs
├── scripts/            # Utility & setup scripts
├── Dockerfile          # Service container build definition
├── docker-compose.yml  # Multi-container orchestration
└── nginx.conf          # Reverse proxy configuration
