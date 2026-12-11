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

## System Architecture

```text
[ React.js + Tailwind CSS Frontend ]  <── Web Speech API Voice Coaching & Assistive UI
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
 • OpenCV + MediaPipe     • Stateful 26-letter ASL session tracker
   (3D Hands & Pose)      • 80%+ auto-advance evaluation loop
 • scikit-learn RF        • 5-factor Pandas/NumPy weighted scoring
   gesture classifier     • ReportLab PDF certs + CSV reports
                                      │
                                      ▼
                               [ MySQL Database ]
