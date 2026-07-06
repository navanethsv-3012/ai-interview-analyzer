# 🎯 AI Interview Practice Analyzer

> An AI-powered system that records mock interviews, analyzes verbal & non-verbal communication, and provides actionable feedback to improve interview performance.

---

## 📌 Problem Statement

Develop an AI-powered interview practice analyzer that records a mock interview through webcam and microphone, analyzes verbal and non-verbal communication, and provides structured feedback to improve interview performance.

---

## ✅ Features

### Core Features (Must Have)
- 🎥 Video recording via webcam
- 🎙️ Audio recording via microphone
- 📝 Speech-to-text transcription (Whisper)
- 🔍 Filler word detection (uh, um, like, you know...)
- 👁️ Eye contact detection (MediaPipe)
- 💬 AI-generated feedback

### Advanced Features (Optional)
- 😊 Emotion detection
- 🧍 Posture analysis
- 🤖 AI-generated interview suggestions
- 📄 PDF report generation
- 📊 Interview score dashboard

---

## 🏗️ Architecture

```
User
 ↓
Webcam + Microphone (Browser)
 ↓
Recording Module (MediaRecorder API)
 ↓
┌─────────────────────────────────┐
│         FastAPI Backend          │
│                                 │
│  ┌────────────┐ ┌─────────────┐ │
│  │   Audio    │ │    Video    │ │
│  │  Analysis  │ │  Analysis   │ │
│  │ (Whisper)  │ │ (MediaPipe) │ │
│  └────────────┘ └─────────────┘ │
│           ↓           ↓         │
│        Feedback Engine           │
└─────────────────────────────────┘
 ↓
Report Dashboard (React)
```

---

## 🧰 Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React, MediaRecorder API, Axios |
| Backend | FastAPI, Python 3.12+ |
| Speech | Faster-Whisper |
| Vision | OpenCV, MediaPipe |
| Data | Pandas, NumPy |
| Report | ReportLab (PDF) |

---

## 📁 Project Structure

```
AI-Interview-Analyzer/
│
├── frontend/               # React app
│   └── src/
│       ├── components/     # Reusable UI components
│       ├── hooks/          # Custom React hooks
│       └── pages/          # Page-level components
│
├── backend/                # FastAPI server
│   ├── routers/            # API route handlers
│   ├── services/           # Business logic
│   └── utils/              # Helper functions
│
├── uploads/                # Uploaded interview recordings
├── reports/                # Generated PDF reports
├── models/                 # ML model weights
├── docs/                   # Documentation
└── README.md
```

---

## 📊 Success Metrics

| Metric | Description |
|--------|-------------|
| Eye Contact % | Percentage of time looking at camera |
| Filler Words | Count of uh/um/like/you know |
| Speaking Speed | Words per minute (WPM) |
| Total Pauses | Number and duration of pauses |
| Confidence Score | Composite voice + eye contact score |
| Overall Score | Weighted interview performance score |

---

## 🗓️ Weekly Roadmap

| Week | Focus |
|------|-------|
| Week 1 | Recording System (webcam + mic + upload) |
| Week 2 | Speech Analysis (Whisper + filler words + WPM) |
| Week 3 | Video Analysis (eye contact + posture) |
| Week 4 | Feedback Engine + Report Dashboard |

---

## 💬 Sample Interview Questions

1. Tell me about yourself.
2. Why should we hire you?
3. What are your strengths?
4. What are your weaknesses?
5. Describe a challenging project you worked on.

---

## 👥 Team Roles

| Member | Responsibility |
|--------|---------------|
| Member 1 | Frontend (React, Recording UI) |
| Member 2 | Backend (FastAPI, File Handling) |
| Member 3 | Computer Vision (MediaPipe, Eye Contact) |
| Member 4 | Speech Analysis (Whisper, Filler Words) |

---

## 🚀 Getting Started

```bash
# Clone the repo
git clone https://github.com/your-username/AI-Interview-Analyzer.git
cd AI-Interview-Analyzer

# Backend setup
cd backend
pip install -r requirements.txt
uvicorn main:app --reload

# Frontend setup
cd ../frontend
npm install
npm start
```

---

## 📜 License
MIT
