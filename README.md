# CareerLens – AI-Powered Career Guidance Platform

CareerLens is an AI-powered career guidance platform designed to help users understand their skills, analyze their career readiness, and plan their learning journey.

It combines AI-powered insights, personalized roadmaps, and progress tracking in one platform.

## 🚀 Live Demo

https://career-lens-five-sepia.vercel.app

## ✨ Key Features

- **Resume Analysis:** Analyze resume content and receive career-related insights.
- **AI Career Roadmaps:** Generate personalized learning roadmaps based on career goals.
- **Skill Tracking:** Track saved skills and learning progress.
- **User Accounts:** Individual accounts with separately stored user data.
- **Progress System:** XP, ranks, and notifications to encourage consistent learning.
- **CareerLens Plus Demo:** Explore additional features through a free demo subscription.
- **Feedback System:** Submit feedback and report problems.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React, Vite, JavaScript |
| Styling | CSS |
| Authentication | Firebase Authentication |
| Database | Cloud Firestore |
| AI Integration | Google Gemini API |
| Backend | Node.js, Express.js |
| Deployment | Vercel |

## 🏗️ Architecture

CareerLens uses a React-based frontend connected to Firebase for authentication and user-specific data storage.

An Express.js backend handles AI-related API requests and communicates with external AI services.

The resume-analysis feature currently uses Ollama running locally alongside the backend. Cloud hosting for this dependency is still being evaluated.

The frontend is deployed on Vercel. The Express backend is currently run locally during testing, and independent cloud hosting is still pending.

## 🔐 Security and Privacy

- Firebase Authentication manages user sign-in.
- Firestore security rules enforce user-specific access to profile and analysis documents.
- Backend API credentials are configured through environment variables.
- Each user's application data is stored separately.

## 📸 Screenshots

Screenshots of the application will be added here.

## 👩‍💻 Developer

Designed and developed by **Shweta Shinde**.

This project demonstrates practical experience with frontend development, backend APIs, database integration, authentication, and AI-powered application features.

---

**CareerLens — Turn your career goals into a learning journey.**
