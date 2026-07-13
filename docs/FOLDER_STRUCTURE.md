# Project Folder Structure Overview

This document describes the structure of **Quill.Ai v2**, illustrating the clean separation of concerns between the mobile client and the secure backend services.

---

## 1. Directory Tree Representation

```text
Quill.Ai v2/
├── docs/                                # Project documentation
│   ├── API_ENDPOINTS.md                 # API endpoints detail
│   ├── DATABASE.md                      # PostgreSQL schema & security policies
│   ├── FOLDER_STRUCTURE.md              # Current file
│   ├── IMPLEMENTATION_PLAN.md           # Planification of the 30-day MVP
│   ├── UI_LAYOUTS.md                    # Screen layouts design and visual tokens
│   └── Rapport_PFE_Quill_Ai.md          # Official Graduation Thesis Report
├── quill-ai-backend/                    # Node.js + Express + TypeScript Backend
│   ├── src/                             # Source code
│   │   ├── config/                      # Supabase, DB, and AI client initializations
│   │   ├── controllers/                 # Express controllers handling HTTP requests
│   │   ├── middlewares/                 # Auth verification & error handling
│   │   ├── routes/                      # API routing (auth, tasks, mystro, pomodoro)
│   │   ├── services/                    # Business logic (Mystro Prompt & LLM queries)
│   │   ├── types/                       # TypeScript models & declarations
│   │   └── app.ts                       # Server entrypoint
│   ├── tests/                           # Unit and integration tests (Vitest)
│   │   ├── auth.test.ts
│   │   ├── tasks.test.ts
│   │   └── security_rls.test.ts
│   ├── Dockerfile                       # Multi-stage production container definition
│   ├── package.json                     # NodeJS dependencies & scripts
│   ├── tsconfig.json                    # TypeScript compiler parameters
│   └── vitest.config.ts                 # Testing environment configuration
├── assets/                              # UI mockups, diagrams, and media resources
├── docker-compose.yml                   # Local orchestrator for DB & backend containers
├── docker-compose.prod.yml              # Production Docker compose orchestration
├── ecosystem.config.cjs                 # PM2 cluster configuration
├── render.yaml                          # Cloud infrastructure blueprint (Render)
└── README.md                            # High-level overview of Quill.AI
```

---

## 2. Key Component Architectural Split

### 2.1. Client-Side (Heyan Mohamed Rida - Frontend Lead)
* **Technology**: React Native, Expo, TypeScript, React Navigation.
* **Responsibilities**: 
  * Capturing notes, audio input, and task details.
  * Local state management and synchronization with backend via REST.
  * Real-time conversational interface with **Mystro AI**.
  * UI rendering adhering to "Calm Technology" guidelines (minimalist visuals, muted colors, absence of pushy gamification).

### 2.2. Server-Side & DB (Sarhiri Mohamed Amjad - Backend Lead)
* **Technology**: Supabase (PostgreSQL), Node.js, Express, TypeScript, Vitest.
* **Responsibilities**:
  * Implementing the relational schema and indexing keys.
  * Securing database objects at the row level (RLS Policies).
  * Storage Bucket isolation rules.
  * Implementing the Prompt Engineering layer to steer Mystro AI responses.
  * Deploying the application inside Docker containers orchestrated on Render/Cloud.
