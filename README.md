# 🏋️ AI Gym Trainer

An intelligent fitness platform that combines **Computer Vision**, **Artificial Intelligence**, and **Personalized Health Analytics** to help users improve their workouts. The application automatically monitors exercise posture, counts repetitions, evaluates exercise form, generates customized meal plans, and provides AI-powered fitness guidance through an interactive dashboard.

---

# ✨ Overview

AI Gym Trainer is designed to eliminate manual workout tracking by using real-time pose estimation and AI-driven coaching. Users receive instant feedback while exercising, personalized nutrition suggestions, detailed progress reports, and health recommendations from an integrated AI assistant.

The platform offers a modern dark-themed interface with responsive design for desktop and mobile devices.

---

# 🚀 Core Features

### 🏃 Smart Exercise Tracking
- Detects body posture using MediaPipe Pose.
- Counts squat repetitions automatically.
- Measures exercise depth and body alignment.
- Provides live form correction during workouts.
- Calculates exercise performance score.

### 🤖 AI Personal Trainer
- AI-powered fitness assistant using Google Gemini.
- Answers workout-related questions.
- Suggests exercise routines.
- Generates motivational tips.
- Provides personalized fitness recommendations.

### 🥗 Smart Nutrition Planner
- Creates customized meal plans.
- Calculates calorie requirements.
- Generates daily nutrition schedules.
- Provides grocery recommendations.
- Displays macro nutrient distribution.

### 📊 Health Analytics
- Weekly workout statistics.
- AI-generated progress summaries.
- Interactive activity charts.
- Performance trends.
- Personalized health insights.

### ❤️ Health Tools
- BMI Calculator.
- Health category classification.
- Daily habit tracking.
- Water intake monitoring.
- Sleep tracking.
- Workout consistency score.

### 👤 User Management
- Secure login system.
- User profile management.
- Workout history.
- Personal fitness records.
- Saved AI conversations.

---

# 🏗️ Application Architecture

```
                 Webcam
                    │
                    ▼
        MediaPipe Pose Detection
                    │
                    ▼
      Body Landmark Extraction
                    │
                    ▼
        Joint Angle Calculation
                    │
                    ▼
        AI Exercise Evaluation
          ├──────────────┐
          │              │
          ▼              ▼
    Rep Counter     Form Analysis
          │              │
          └──────┬───────┘
                 ▼
         Workout Information
                 │
                 ▼
          Gemini AI Services
     ├──────────────────────────┐
     │                          │
 Meal Planner            AI Chatbot
 Progress Analysis     Fitness Advice
 Motivation Quotes     Health Insights
                 │
                 ▼
         Interactive Dashboard
```

---

# 💻 Technology Stack

| Category | Technologies |
|----------|--------------|
| Frontend | React, Vite, Tailwind CSS |
| Backend | FastAPI, Python |
| Database | MySQL |
| AI Model | Google Gemini 2.5 Flash |
| Computer Vision | MediaPipe Pose |
| Charts | Recharts |
| Animation | Framer Motion |
| Styling | Glassmorphism UI |

---

# 🔄 Application Workflow

### Step 1
User signs into the application.

### Step 2
Dashboard displays health statistics, workout summaries, and AI-generated insights.

### Step 3
User starts the AI Trainer.

- Webcam starts automatically.
- Body landmarks are detected.
- Joint angles are calculated.
- Exercise repetitions are counted.
- Live posture feedback is shown.

### Step 4
Workout data is stored in MySQL.

### Step 5
User accesses the Diet Planner.

- Personal details are loaded.
- Gemini AI creates a customized meal plan.
- Nutrition values are displayed.

### Step 6
User interacts with the AI Chatbot for fitness guidance.

### Step 7
Habit Tracker records daily activities including:

- Water intake
- Sleep
- Steps
- Exercise completion
- Mood

### Step 8
Progress charts and AI summaries are generated automatically.

---

# 📂 Project Structure

```
AI-Gym-Trainer
│
├── frontend
│   ├── src
│   │   ├── components
│   │   ├── pages
│   │   ├── hooks
│   │   ├── services
│   │   ├── utils
│   │   ├── assets
│   │   └── styles
│   │
│   ├── public
│   ├── package.json
│   └── vite.config.js
│
├── backend
│   ├── database
│   ├── models
│   ├── routers
│   ├── services
│   ├── main.py
│   ├── requirements.txt
│   └── .env
│
├── assets
│   └── screenshots
│
└── README.md
```

---

# 🎯 Motivation

Many existing fitness applications require users to manually record workouts and estimate exercise quality themselves. This often results in incorrect posture, inaccurate progress tracking, and generic health advice.

AI Gym Trainer addresses these limitations by combining computer vision with artificial intelligence to create an intelligent fitness companion capable of observing, evaluating, guiding, and motivating users throughout their fitness journey.

---

# ⭐ Project Highlights

- AI-powered exercise monitoring
- Automatic repetition counting
- Real-time posture correction
- Personalized AI nutrition planning
- Intelligent chatbot assistance
- Interactive dashboard
- Responsive modern interface
- MySQL data persistence
- AI-generated workout summaries
- Browser-based pose detection

---

# 🔮 Future Improvements

- Support for multiple exercises
- Workout recording and replay
- Smart wearable integration
- JWT Authentication
- Cloud database synchronization
- Mobile application
- PDF fitness reports
- Achievement badges
- Social workout sharing
- Voice-guided AI coaching

---

# ⚙️ Installation Guide

## Requirements

- Python 3.10+
- Node.js 18+
- MySQL Server

---

## Backend

```bash
cd backend

pip install -r requirements.txt

uvicorn main:app --reload --port 8000
```

---

## Frontend

```bash
cd frontend

npm install

npm run dev
```

---

# 🔐 Environment Variables

Create a `.env` file inside the backend folder.

```env
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=your_username
MYSQL_PASSWORD=your_password
MYSQL_DB=ai_gym

GEMINI_API_KEY=your_api_key
```

---


```

---

# 👨‍💻 Development BY

Maddi Karthikeya 


# 📄 License

This project is developed for academic learning and educational demonstration purposes. It is intended for major project evaluation and research activities.
