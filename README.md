# AI Debate Partner

AI Debate Partner is an AI-powered educational web application designed to help students improve their **critical thinking, argumentation, communication, and persuasive skills** through interactive debates.

Users can choose a debate topic or enter their own, select a position, and debate against an AI opponent. The AI presents counterarguments, asks challenging questions, and adapts to the user's responses throughout the debate.

After the debate, the AI evaluates the user's performance based on **logic, evidence, communication, clarity, and persuasiveness**, then provides personalized feedback highlighting strengths, weaknesses, and areas for improvement.

### Core Idea

**Choose a topic → Pick a side → Debate with AI → Get evaluated → Improve**

### Target Users

* Students
* Law students
* CSS and competitive exam candidates
* IELTS candidates
* Debate clubs
* Public speaking learners
* Anyone interested in improving critical thinking and communication skills

---

## Architecture

The application will follow a **MERN-based client-server architecture** with an external AI service.

```text
                    AI DEBATE PARTNER
                           │
             ┌─────────────┴─────────────┐
             │                           │
        React Frontend              Node.js Backend
             │                           │
             │                      Express.js
             │                           │
             │              ┌────────────┴────────────┐
             │              │                         │
             │          MongoDB                    AI API
             │              │                         │
             │          User Data                  LLM
             │          Debates                     │
             │          Messages                     │
             │          Scores                       │
             │                                    │
             └────────── REST API ─────────────────┘
```

### Main Flow

```text
User
 ↓
React Frontend
 ↓
Express Backend
 ↓
AI Service
 ↓
AI Opponent
 ↓
Debate Conversation
 ↓
AI Judge & Coach
 ↓
Scores + Feedback
 ↓
MongoDB
 ↓
Progress Dashboard
```

### Main Components

**Frontend**

* React.js
* Vite
* Tailwind CSS

**Backend**

* Node.js
* Express.js
* REST API

**Database**

* MongoDB

**AI**

* External LLM API for:

  * Debate opponent
  * Debate evaluation
  * Personalized coaching

**Authentication**

* JWT-based authentication

---

## Project Goal

The goal is to transform traditional learning from a passive experience into an interactive one where students can **think, argue, receive feedback, and continuously improve**.

> **Think. Argue. Improve.**
