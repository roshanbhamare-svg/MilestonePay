# MilestonePay

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Node.js](https://img.shields.io/badge/Node.js-%3E%3D20.0-green.svg)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-19.0-61DAFB.svg)](https://react.dev/)
[![Express](https://img.shields.io/badge/Express-5.3-black.svg)](https://expressjs.com/)
[![PayPal SDK](https://img.shields.io/badge/PayPal%20SDK-v2.5.0-003087.svg)](https://developer.paypal.com/)
[![LangGraph.js](https://img.shields.io/badge/AI-LangGraph.js%20%2B%20Groq-orange.svg)](https://langchain-ai.github.io/langgraphjs/)
[![MongoDB](https://img.shields.io/badge/Database-MongoDB%20Atlas-47A248.svg)](https://www.mongodb.com/atlas)

> **AI-Powered Milestone Escrow & Payment Platform**  
> Resolving the trust gap between freelancers and clients through automated milestone breakdown, PayPal fund authorization, and multi-modal AI deliverable evaluation.

---

## Table of Contents

- [Overview](#overview)
- [How It Works](#how-it-works)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [Repository Structure](#repository-structure)
- [Quickstart & Local Setup](#quickstart--local-setup)
  - [Prerequisites](#prerequisites)
  - [Backend Setup](#1-backend-setup)
  - [Database Seeding](#2-database-seeding-optional-but-recommended)
  - [Frontend Setup](#3-frontend-setup)
- [Environment Configuration & Security](#environment-configuration--security)
- [Demo Test Accounts](#demo-test-accounts)
- [Testing & Postman Guide](#testing--postman-guide)
- [Documentation Index](#documentation-index)
- [Team & Roles](#team--roles)
- [License](#license)

---

## Overview

MilestonePay solves the traditional freelance payment dilemma:
- **Clients** hesitate to prepay full budgets upfront for unverified work.
- **Freelancers** fear doing weeks of work without guaranteed escrowed funds.

**MilestonePay bridges this trust gap:**
1. **Upfront Authorization Escrow**: The client authorizes the full project budget upfront via PayPal. Funds are held—not immediately captured.
2. **AI-Assisted Milestone Generation**: LangGraph.js breaks project briefs into realistic, sequential milestones with strict acceptance criteria and cent-exact budget allocations.
3. **Multi-Modal AI Deliverable Evaluation**: Freelancers submit deliverables (GitHub repository commits, documents, and screenshots). An AI evaluator audits the work against acceptance criteria and produces an objective compliance score before client review.
4. **Conditional Milestone Capture**: Once a milestone is accepted, the backend captures that specific milestone's exact amount from the PayPal authorization.

---

## How It Works

```
 ┌────────────────┐          ┌──────────────────────┐          ┌────────────────┐
 │     CLIENT     │          │    LANGGRAPH.JS AI   │          │   FREELANCER   │
 └───────┬────────┘          └──────────┬───────────┘          └───────┬────────┘
         │                                  │                                  │
         │ 1. Create Project                │                                  │
         │─────────────────────────────────>│                                  │
         │                                  │ 2. Propose Milestones & Budgets  │
         │<─────────────────────────────────│                                  │
         │                                                                     │
         │ 3. Authorize Escrow via PayPal                                      │
         │ (Total Budget Held in Sandbox)                                      │
         │                                                                     │
         │                                  4. Work on Milestone               │
         │                                  │<─────────────────────────────────│
         │                                  │                                  │
         │                                  │ 5. Submit GitHub Repo/Screenshots│
         │                                  │<─────────────────────────────────│
         │                                  │                                  │
         │                                  │ 6. Automated Code & Doc Audit    │
         │ 7. Review AI Evaluation Report   │                                  │
         │<─────────────────────────────────│                                  │
         │                                                                     │
         │ 8. Approve Milestone                                                │
         │────────────────────────────────────────────────────────────────────>│
         │                                                                     │
         │ 9. PayPal Captures Funds for Approved Milestone                     │
         │════════════════════════════════════════════════════════════════════>│
```

---

## Technology Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 19, Vite 8, React Router v7, Lucide Icons |
| **Styling** | Custom responsive UI styling & components |
| **HTTP Client** | Axios (configured with automated JWT Bearer interceptor) |
| **Backend** | Node.js (ESM), Express 5.3 |
| **Database** | MongoDB Atlas, Mongoose ODM |
| **Payment Gateway** | PayPal Server SDK v2.5.0 (`@paypal/paypal-server-sdk`), React PayPal JS v10 |
| **AI Agents** | LangGraph.js (`@langchain/langgraph`), Groq LLM (`@langchain/groq`), Zod v4 |
| **Security** | Helmet HTTP headers, CORS origin protection, JWT authentication, Express Rate Limit |
| **Testing** | Node test runner (`node --test`), Assert |

---

## Repository Structure

```
MilestonePay/
├── backend/
│   ├── src/
│   │   ├── ai/
│   │   │   ├── graphs/                 # LangGraph workflows (generator, evaluator, assistant)
│   │   │   ├── tools/                  # GitHub API inspector, SSRF guard & vision inspector
│   │   │   ├── utils/                  # Deterministic cent-exact budget & deadline scheduling
│   │   │   ├── llmClient.js            # Groq ChatGroq & structured output helper
│   │   │   └── schemas.js              # Zod structured validation schemas
│   │   ├── config/
│   │   │   ├── db.js                   # MongoDB connection client
│   │   │   └── paypalClient.js         # PayPal SDK client
│   │   ├── controllers/                # Auth, AI, Project, Milestone, Payment controllers
│   │   ├── middleware/                 # JWT verification & role authorization
│   │   ├── models/                     # Mongoose models (User, Project, Milestone, Payment, AIEvaluation)
│   │   ├── routes/                     # Express API routers
│   │   ├── scripts/                    # Database seeder (seed.js)
│   │   ├── services/                   # PayPal business logic & webhook verification
│   │   └── server.js                   # Application entry point
│   ├── tests/                          # Backend unit & LangGraph test suites
│   ├── .env.example                    # Template environment file
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── api/                        # Axios REST API modules
│   │   ├── components/                 # UI components (dashboards, modals, AI panels, payments)
│   │   ├── context/                    # Auth and Toast notification contexts
│   │   ├── hooks/                      # Custom hooks (useAuth, useToast)
│   │   ├── pages/                      # Client and Freelancer dashboards, project pages, auth
│   │   ├── services/                   # Frontend AI client
│   │   ├── App.jsx                     # Route definitions
│   │   └── main.jsx                    # Vite React entry point
│   ├── tests/                          # Frontend utility tests
│   ├── .env.example                    # Template environment file
│   └── package.json
│
├── docs/                               # Detailed technical documentation
│   ├── postman/                        # Postman API test collection
│   ├── PAYPAL_SETUP.md                 # Complete PayPal sandbox setup guide
│   ├── PAYPAL_API.md                   # PayPal REST endpoints reference
│   ├── PAYPAL_FLOW.md                  # Authorize & capture lifecycle guide
│   ├── BACKEND_API.md                  # Comprehensive backend API documentation
│   ├── FRONTEND_API.md                 # Frontend architecture & integration guide
│   └── AI_ARCHITECTURE.md              # LangGraph multi-agent specifications
│
├── render.yaml                         # Render deployment blueprint
├── LICENSE                             # MIT License
└── README.md
```

---

## Quickstart & Local Setup

### Prerequisites

- **Node.js** >= 20.0.0
- **MongoDB** (Local instance or MongoDB Atlas URI)
- **PayPal Developer Account** ([developer.paypal.com](https://developer.paypal.com))
- **Groq API Key** ([console.groq.com](https://console.groq.com))

---

### 1. Backend Setup

```bash
cd backend

# Install dependencies
npm install

# Create your local environment file
cp .env.example .env

# Open .env and add your MongoDB, PayPal Sandbox, and Groq credentials
# (See Environment Configuration section below)
```

### 2. Database Seeding (Recommended)

Populate your database with sample client and freelancer accounts, test projects, and milestones:

```bash
npm run seed
```

### 3. Start Backend Server

```bash
npm run dev
# Backend runs at http://localhost:5001
```

---

### 4. Frontend Setup

In a new terminal window:

```bash
cd frontend

# Install dependencies
npm install

# Create your local environment file
cp .env.example .env

# Set your PayPal Sandbox Client ID in frontend/.env

# Start development server
npm run dev
# Frontend runs at http://localhost:5173
```

---

## Environment Configuration & Security

> [!IMPORTANT]
> **Security Notice**: Never commit `.env` files to version control. Both `backend/.env` and `frontend/.env` are ignored by Git. The values below are **placeholders**—replace them with your private sandbox credentials.

### Backend (`backend/.env`)

```env
PORT=5001
CLIENT_URL=http://localhost:5173
CORS_ORIGINS=

# Database & Authentication
MONGODB_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/milestonepay?retryWrites=true&w=majority
JWT_SECRET=your_super_secret_jwt_key_here

# PayPal Sandbox (developer.paypal.com -> Dashboard -> Apps & Credentials)
PAYPAL_CLIENT_ID=your_paypal_sandbox_client_id
PAYPAL_CLIENT_SECRET=your_paypal_sandbox_client_secret
PAYPAL_ENV=sandbox
PAYPAL_WEBHOOK_ID=your_paypal_webhook_id

# LangGraph AI / Groq (console.groq.com)
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=openai/gpt-oss-120b
GROQ_VISION_MODEL=qwen/qwen3.8-27b

# Optional GitHub Token for inspecting private freelancer repositories
GITHUB_TOKEN=
```

### Frontend (`frontend/.env`)

```env
VITE_API_URL=http://localhost:5001
VITE_PAYPAL_CLIENT_ID=your_paypal_sandbox_client_id
VITE_USE_MOCK_AI=false
```

---

## Demo Test Accounts

When you run `npm run seed`, the database is preloaded with these test accounts:

| Role | Email | Password | Preloaded Data |
|---|---|---|---|
| **Client** | `client@milestonepay.com` | `password123` | 1 active project with $300 escrow budget |
| **Freelancer** | `freelancer@milestonepay.com` | `password123` | Assigned to active project with 3 milestones |

---

## Testing & Postman Guide

### Automated Test Suites

```bash
# Backend unit & AI workflow tests
cd backend && npm test

# Frontend utility & API client tests
cd frontend && npm test
```

### Postman API Collections

Pre-configured Postman collections are included in [`docs/postman/`](./docs/postman/):

1. **Complete Application APIs**: [`docs/postman/MilestonePay_MemberB_API.postman_collection.json`](./docs/postman/MilestonePay_MemberB_API.postman_collection.json) (Auth, Projects, Milestones, Submissions, AI endpoints).
2. **PayPal Sandbox APIs**: [`docs/postman/MilestonePay_PayPal.postman_collection.json`](./docs/postman/MilestonePay_PayPal.postman_collection.json) (Order creation, authorization, milestone capture, voiding).

**How to use:**
1. Open **Postman** and click **Import**.
2. Select either JSON file from `docs/postman/`.
3. Set your collection variables (`baseUrl`: `http://localhost:5001`, `clientToken`: JWT token from login).

---

## Documentation Index

Detailed documentation for every sub-system is available in the [`docs/`](./docs/) directory:

- [**PayPal Sandbox Setup Guide**](./docs/PAYPAL_SETUP.md) — Step-by-step account configuration and webhook registration.
- [**PayPal API Reference**](./docs/PAYPAL_API.md) — Endpoint specifications for orders, authorizations, and captures.
- [**PayPal Flow & Lifecycle**](./docs/PAYPAL_FLOW.md) — Visual breakdown of authorization holds and milestone releases.
- [**Backend API Documentation**](./docs/BACKEND_API.md) — Full endpoint reference for Auth, Projects, Milestones, and Submissions.
- [**Frontend Architecture Guide**](./docs/FRONTEND_API.md) — Component structure, state handling, and UI workflows.
- [**AI Architecture & LangGraph**](./docs/AI_ARCHITECTURE.md) — Deep dive into the 3 multi-agent LangGraph.js graphs.

---

## Team & Roles

| Member | Primary Responsibilities |
|---|---|
| **Member A** | Project scaffolding, PayPal SDK integration, webhook verification, escrow logic |
| **Member B** | MongoDB schemas, JWT authentication, core business REST APIs, test suites |
| **Member C** | Responsive React frontend, role dashboards, PayPal checkout integration, UI polish |
| **Member D** | LangGraph.js multi-agent workflows, Groq LLM integration, vision inspector, AI prompt engineering |

---

## License

This project is licensed under the [MIT License](./LICENSE).
