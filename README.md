# Ai Arena 🧠💬

> **Multi-Model AI Chat & Side-by-Side Comparison Platform** — Query **ChatGPT-4 Turbo, Gemini 2.5 Flash, and Llama 3.1 8B** simultaneously in a single unified interface.

> **Live App:** [https://aiarenas.app](https://aiarenas.app/)

![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?style=flat-square&logo=mongodb)
![Express](https://img.shields.io/badge/Express-Node.js-000000?style=flat-square&logo=express)
![React](https://img.shields.io/badge/React-TypeScript_Vite-61DAFB?style=flat-square&logo=react)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-GSAP-06B6D4?style=flat-square&logo=tailwindcss)

---

## Architecture

```mermaid
flowchart LR
    U[User Prompt] --> FE[React + TypeScript + GSAP UI]
    FE -->|JWT Auth & Chat Sync| API[Express REST API]
    API --> GPT[ChatGPT-4 Turbo]
    API --> GEM[Gemini 2.5 Flash]
    API --> LLA[Llama 3.1 8B]
    GPT & GEM & LLA -->|Parallel Responses| FE
    API <--> DB[(MongoDB)]
```

---

## ✨ Features

- **Parallel Multi-AI Arena** — Send one prompt and compare responses from OpenAI, Google Gemini, and Meta Llama side by side in real time.
- **Persistent Chat Sync** — Create, browse, and delete multi-model conversation threads backed by MongoDB.
- **Optimistic UI & Smooth Motion** — Built with GSAP animations, responsive desktop/mobile layouts, and instant feedback.
- **JWT Authentication** — Secure user registration, login, and protected chat history routes.

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React (Vite), TypeScript, Tailwind CSS, GSAP, Axios, React Router |
| **Backend** | Node.js, Express.js, MongoDB (Mongoose), JWT Authentication |

---

## 📂 Project Structure

```text
Ai_Arena/
├── Backend/
│   └── src/
│       ├── controllers/    # Auth & multi-model chat handlers
│       ├── db/             # MongoDB connection
│       ├── middlewares/    # JWT verification
│       ├── models/         # User & Chat schemas
│       ├── routes/         # /api/auth & /api/chat routes
│       └── utils/          # apiError, apiResponse, asyncHandler
└── Frontend/
    └── src/
        ├── components/     # GPT_Area, LLM_Generations, PromptPanel, SideBar
        ├── pages/          # HomePage, Chat, Login, Register
        └── UI/Components/  # Aurora, Dock, Particles, GooeyNav, etc.
```

---

## 🚀 Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/RAGHAV-0202/Ai_Arena.git
   cd Ai_Arena
   ```

2. **Backend Setup**
   ```bash
   cd Backend
   npm install
   npm run dev
   ```

3. **Frontend Setup**
   ```bash
   cd ../Frontend
   npm install
   npm run dev
   ```
