<div align="center">

# 🎙️ AI-Powered Interview Assistant
### Multimodal Mock Interview Platform with Soft Skill Evaluation

*Built at **Coriolis Technologies** · May 21 – July 1, 2025*

[![Report](https://img.shields.io/badge/View%20Project%20Report-302b63?style=for-the-badge&logo=googledocs&logoColor=white)](https://mentoas.in/app/project_showcase/report-demo/0425b558-3494-4860-bef2-0d8ae7ffd5ac/)
[![PDF](https://img.shields.io/badge/Download%20PDF-302b63?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](https://github.com/lsrimathirumala/Multimodal-AI-Evaluation-Pipeline-Project-Report/blob/main/Multimodal_AI_Evaluation_Pipeline_Report.pdf)
[![Python](https://img.shields.io/badge/Python-302b63?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Streamlit](https://img.shields.io/badge/Streamlit-302b63?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io)

</div>

---

## 📌 Overview

A web-based platform that simulates technical interviews while evaluating both **technical proficiency and soft skills** through multimodal inputs — text and voice. The system integrates Whisper for speech-to-text transcription, GPT/Gemini-based LLMs for language understanding, and Hume AI for audio emotion detection, culminating in a comprehensive candidate evaluation dashboard.

My primary contribution was the **soft skill evaluation pipeline** — the backend module responsible for combining transcript-based linguistic analysis with audio-based emotion recognition to produce a composite soft skill profile. This was built as part of a team at Coriolis Technologies.

> *Mentors: Mr. Sudhir Kumar & Mr. Rohan Nandode, Coriolis Technologies*
> *Team: Sagar, Priyanka, Lasya, Lakshmi Tejaswini*

---

## 🎯 My Contribution — Soft Skill Evaluation Pipeline

The soft skill module is the core backend subsystem I built and owned. It processes both what a candidate says and how they say it through two parallel analysis streams:

```
                    ┌─────────────────────┐
                    │   Audio Response     │
                    │   (.wav recording)   │
                    └────────┬────────────┘
                             │
              ┌──────────────┴──────────────┐
              ▼                             ▼
   ┌──────────────────┐         ┌───────────────────────┐
   │  Whisper (ASR)   │         │      Hume AI           │
   │  Audio → Text    │         │  Audio → Emotion Tags  │
   │  Transcript      │         │  (calmness, enthusiasm │
   └────────┬─────────┘         │   hesitation, etc.)    │
            │                   └───────────┬───────────┘
            ▼                               ▼
   ┌──────────────────┐         ┌───────────────────────┐
   │  LLM Analysis    │         │   Emotion Scoring      │
   │  Clarity/Fluency │         │   Confidence scores    │
   │  Coherence/Tone  │         │   per emotion          │
   └────────┬─────────┘         └───────────┬───────────┘
            │                               │
            └──────────────┬────────────────┘
                           ▼
              ┌─────────────────────────┐
              │     main_runner.py      │
              │  Fusion & Aggregation   │
              │  Composite Soft Skill   │
              │       Profile           │
              └─────────────────────────┘
```

**Fallback mechanism:** If audio is unavailable or unusable, the pipeline gracefully degrades to transcript-only evaluation, ensuring consistent output regardless of input quality.

**Key modules I built:**
- `main_runner.py` — orchestrates the full soft skill pipeline
- `emotion_analysis.py` — Hume AI integration and emotion scoring
- `llm_skills.py` — LLM-based transcript soft skill extraction
- `audio_utils.py` — audio preprocessing and format normalisation

---

## 🏗️ Full System Architecture

```
┌─────────────────────────────────────────────────────────┐
│              Frontend — Streamlit                        │
│   Resume Upload · Question Display · Audio Recorder     │
│   Performance Dashboard · Visual Feedback Charts        │
└───────────────────────┬─────────────────────────────────┘
                        │
          ┌─────────────┴─────────────┐
          ▼                           ▼
┌──────────────────┐       ┌──────────────────────────────┐
│  LLM Engine      │       │   Evaluation Engine           │
│  OpenAI / Gemini │       │   Technical rubrics           │
│  Question gen    │       │   Follow-up generation        │
│  Transcript eval │       │   Coding assessment           │
└──────────────────┘       └──────────────────────────────┘
          │                           │
          └─────────────┬─────────────┘
                        ▼
┌─────────────────────────────────────────────────────────┐
│         Soft Skill Evaluation Pipeline (my work)        │
│   Whisper ASR · Hume AI · LLM Analysis · Fusion Layer   │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│              Feedback & Dashboard Module                 │
│    Bar charts · Doughnut charts · Skill summaries        │
│    Actionable improvement suggestions                    │
└─────────────────────────────────────────────────────────┘
```

---

## ⚙️ Tech Stack

**Frontend**
| Tool | Purpose |
|------|---------|
| Streamlit | UI framework |
| streamlit_ace | In-browser code editor |
| streamlit_audiorecorder | Audio capture |
| matplotlib | Performance charts |
| pydub | Audio preprocessing |

**Backend & AI**
| Tool | Purpose |
|------|---------|
| OpenAI Whisper / faster-whisper | Speech-to-text transcription |
| Hume AI | Audio emotion recognition |
| OpenAI GPT / Google Gemini | Question generation & transcript evaluation |
| pypdf | Resume parsing |
| python-docx | Report generation |
| numpy, pytest | Backend operations & testing |

---

## 🔍 Problem Statement

Most AI interview systems evaluate only *what* candidates say — ignoring *how* they say it. Behavioural signals like vocal tone, confidence, hesitation, and emotional control are critical in real hiring decisions but absent from automated tools.

The challenge: building a modular, multimodal system that could reliably extract and score these signals at scale, even when input quality varies across recordings.

---

## 📊 System Capabilities & Results

**Interview Simulation**
- Supports coding, theory, and aptitude question types
- Dynamic follow-up questions generated from candidate responses in real time
- Text and audio response modes supported

**Soft Skill Evaluation (my module)**
- Achieved **85% emotion-tagging accuracy** across 100+ interview recordings
- Emotions detected from audio: calmness, enthusiasm, frustration, hesitation, pride, certainty
- Soft skills extracted from transcripts: clarity, fluency, coherence, confidence, articulation
- Composite scoring fuses both streams into a single soft skill profile
- Fallback to transcript-only evaluation when audio is unavailable

**Non-Functional Targets**
- Response time: 1–2 seconds per user action
- Designed for 500+ concurrent sessions via stateless APIs
- WCAG 2.1 AA accessibility compliance
- 99.9% uptime target via cloud-based infrastructure

---

## 🔮 Future Enhancements

- Facial expression analysis via video input (webcam-based)
- Real-time soft skill evaluation during live interviews
- Optimised audio processing latency
- Skip logic and adjustable follow-up depth
- Expanded job role and skill set coverage

---

## 📄 Project Report

Full internship report covering problem framing, architecture, implementation details, evaluation methodology, and results with screenshots.

👉 **[View Online Report](https://mentoas.in/app/project_showcase/report-demo/0425b558-3494-4860-bef2-0d8ae7ffd5ac/)**
👉 **[Download PDF](https://github.com/lsrimathirumala/Multimodal-AI-Evaluation-Pipeline-Project-Report/blob/main/Multimodal_AI_Evaluation_Pipeline_Report.pdf)**

---

## 👩‍💻 Author

**Lakshmi Tejaswini Srimathirumala Pallerlamudi**
B.Tech Computer Science, GITAM University · CS Minor, IIT Guwahati

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/lakshmitejaswinis)
[![GitHub](https://img.shields.io/badge/GitHub-171515?style=flat-square&logo=github&logoColor=white)](https://github.com/lsrimathirumala)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:ltejaswinistp@gmail.com)

---

*This repository contains the project report and documentation for work completed during a summer internship at Coriolis Technologies (May–July 2025). Production source code is proprietary to Coriolis Technologies.*
