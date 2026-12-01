# AI Resume Analyzer & ATS Optimizer

[![React](https://img.shields.io/badge/React-19.2-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-v20-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-5.2-000000?logo=express&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Google Gemini](https://img.shields.io/badge/Google%20Gemini-3.1%20Flash%20Lite-8E75B2?logo=google&logoColor=white)](https://ai.google.dev/)
[![Puppeteer](https://img.shields.io/badge/Puppeteer-v25-40B5A4?logo=puppeteer&logoColor=white)](https://pptr.dev/)
[![License: ISC](https://img.shields.io/badge/License-ISC-blue.svg)](LICENSE)

A full-stack application that analyzes PDF resumes against job descriptions with Google Gemini and can generate a tailored PDF resume.

---

## Table of Contents

- [Overview](#overview)
- [System Architecture](#system-architecture)
- [Detailed Workflow](#detailed-workflow)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [Key Design Decisions](#key-design-decisions)
- [Project Directory Structure](#project-directory-structure)
- [Setup & Run Instructions](#setup--run-instructions)
  - [Prerequisites](#prerequisites)
  - [Environment Variables](#environment-variables)
  - [Local Development Setup](#local-development-setup)
  - [Docker Setup](#docker-setup)
- [API Reference](#api-reference)
- [Contributing & License](#contributing--license)

---

## Overview

The application has two steps:

1. **Resume analysis**: Compares extracted resume text and optional candidate notes with a job description. It returns a match score, skill gaps, and suggestions.
2. **Resume generation**: Uses the analysis to create an ATS-oriented HTML resume and renders it as an A4 PDF with headless Chromium.

---

## System Architecture

The diagram shows the main application components and data flow:

```mermaid
flowchart TB
    subgraph ClientLayer ["Client Layer (Frontend SPA)"]
        UI["React 19 SPA (Vite, Sass)"]
        Router["React Router DOM (v7)"]
        State["Context API & Axios Client"]
    end

    subgraph APILayer ["Application Layer (Express 5 REST API)"]
        AuthMiddleware["Auth & Blacklist Middleware"]
        UploadConfig["Multer In-Memory Storage"]
        PDFParser["PDF-Parse Engine"]
        ReportController["Resume Report Controller"]
        PDFController["Resume PDF Generation Controller"]
    end

    subgraph ServiceLayer ["Service & AI Inference Layer"]
        GeminiAnalysis["Gemini 3.1 Flash Lite (Structured Schema JSON)"]
        GeminiWriter["Gemini 3.1 Flash Lite (ATS HTML Synthesis)"]
        PuppeteerEngine["Puppeteer (Headless Chromium A4 PDF Engine)"]
    end

    subgraph DataLayer ["Persistence Layer (MongoDB)"]
        UserModel[("Users Collection")]
        TokenBlacklist[("Token Blacklist (TTL 3 Days)")]
        ResumeModel[("Resume Reports Collection")]
    end

    UI -->|HTTP / JSON / Cookies| AuthMiddleware
    UI -->|Multipart Form Upload| UploadConfig
    UploadConfig --> PDFParser
    PDFParser -->|Extracted Plaintext| ReportController
    ReportController -->|Prompt + JSON Schema| GeminiAnalysis
    GeminiAnalysis -->|Structured Report Data| ReportController
    ReportController -->|Store User & Report| ResumeModel

    UI -->|Request Optimized PDF| PDFController
    PDFController -->|Retrieve Saved Report| ResumeModel
    PDFController -->|Generate ATS HTML| GeminiWriter
    GeminiWriter -->|Standalone Semantic HTML| PuppeteerEngine
    PuppeteerEngine -->|Binary A4 PDF Stream| UI

    AuthMiddleware -->|Validate Sessions| UserModel
    AuthMiddleware -->|Check Revocation| TokenBlacklist
```

---

## Detailed Workflow

Analysis and PDF generation are separate requests:

```mermaid
sequenceDiagram
    autonumber
    actor User as Job Seeker
    participant Client as React SPA
    participant API as Express API
    participant DB as MongoDB Atlas
    participant AI as Google Gemini 3.1
    participant Chrome as Puppeteer / Chromium

    Note over User,Client: Phase 1: Resume Upload & Analysis
    User->>Client: Upload PDF Resume + Job Description
    Client->>API: POST /api/resume/upload (Multipart)
    API->>API: Parse PDF buffer into text (pdf-parse)
    API->>AI: generateContent(Prompt, ResponseSchema)
    AI-->>API: Validated JSON Report (Score, Gaps, Recommendations)
    API->>DB: Save Report linked to User ID
    DB-->>API: Saved Document
    API-->>Client: 200 OK (Report Details)
    Client-->>User: Display Interactive ATS Audit

    Note over User,Client: Phase 2: On-Demand ATS Resume Generation
    User->>Client: Click "Generate Optimized Resume"
    Client->>API: GET /api/resume/modified/:id
    API->>DB: Fetch original resume content & report
    DB-->>API: Resume & Report document
    API->>AI: Synthesize 1-page ATS HTML (No Placeholders)
    AI-->>API: Standalone HTML Resume
    API->>Chrome: Launch Headless Page & Render HTML
    Chrome-->>API: A4 PDF Buffer
    API-->>Client: Stream binary modified_resume.pdf
    Client-->>User: Trigger Browser Download
```

---

## Key Features

- **In-Memory Resume Parsing**: Extracts structured text directly from uploaded PDFs without persisting temporary files to disk.
- **Match score**: Returns a score from 0 to 100 based on the resume and job requirements.
- **Skill gap report**: Lists matched skills, missing skills, and missing credentials or certifications.
- **Project suggestions**: Suggests projects related to identified skill gaps.
- **PDF generation**: Generates a single-page A4 resume using headless Chromium.
- **JWT authentication with revocation**: Stores logged-out tokens in a MongoDB TTL blacklist.
- **Disconnect handling**: Checks for request disconnects during analysis and PDF generation.

---

## Technology Stack

| Category                 | Technology                                                                                                        | Version             | Purpose                                                   |
| :----------------------- | :---------------------------------------------------------------------------------------------------------------- | :------------------ | :-------------------------------------------------------- |
| **Frontend Framework**   | [React](https://react.dev/)                                                                                       | `^19.2.0`           | Component-based reactive UI rendering                     |
| **Frontend Tooling**     | [Vite](https://vite.dev/)                                                                                         | `^7.3.1`            | Development server and production bundling                |
| **Client Routing**       | [React Router DOM](https://reactrouter.com/)                                                                      | `^7.13.1`           | Client-side routing and route guarding                    |
| **Client Styling**       | [Sass (SCSS)](https://sass-lang.com/)                                                                             | `^1.97.3`           | Modular SCSS design system and responsive components      |
| **HTTP Client**          | [Axios](https://axios-http.com/)                                                                                  | `^1.14.0`           | Promise-based API requests with credentials support       |
| **Backend Runtime**      | [Node.js](https://nodejs.org/)                                                                                    | `>=20.x`            | JavaScript runtime                                        |
| **Web Framework**        | [Express](https://expressjs.com/)                                                                                 | `^5.2.1`            | REST API routing, middleware, and request dispatching     |
| **Database**             | [MongoDB](https://www.mongodb.com/) / [Mongoose](https://mongoosejs.com/)                                         | `^9.2.3`            | Document-oriented persistence with schema validation      |
| **AI SDK**               | [@google/genai](https://www.npmjs.com/package/@google/genai)                                                      | `^1.44.0`           | Official Google GenAI SDK for Gemini 3.1 Flash Lite       |
| **PDF Extraction**       | [pdf-parse](https://www.npmjs.com/package/pdf-parse)                                                              | `^2.4.5`            | In-memory text extraction from raw PDF buffers            |
| **File Upload Handling** | [Multer](https://www.npmjs.com/package/multer)                                                                    | `^2.1.1`            | Multipart/form-data handler with 3MB memory limits        |
| **PDF Generation**       | [Puppeteer](https://pptr.dev/)                                                                                    | `^25.1.0`           | Headless Chromium rendering for A4 PDFs                   |
| **Authentication**       | [jsonwebtoken](https://github.com/auth0/node-jsonwebtoken) & [bcrypt](https://github.com/kelektiv/node.bcrypt.js) | `^9.0.3` / `^6.0.0` | Salted password hashing and signed JWT authentication     |
| **Containerization**     | [Docker](https://www.docker.com/)                                                                                 | `20-slim`           | Portable, containerized runtime including system Chromium |

---

## Key Design Decisions

### 1. Structured responses from Gemini

The application uses `@google/genai` response schemas to request structured analysis data from `gemini-3.1-flash-lite`, rather than parsing a free-form response with regular expressions.

### 2. Server-side PDF rendering

Puppeteer renders the generated HTML in headless Chromium using print styles and A4 dimensions. This keeps PDF generation on the server and uses Chromium's HTML and CSS rendering.

### 3. In-Memory Buffer Processing vs Disk Storage

Uploaded files are held in memory using `multer.memoryStorage()` with a 3 MB limit and passed to `pdf-parse`. The application does not write the uploaded PDF to disk during parsing.

### 4. Socket Disconnection Awareness (`req.on('close')`)

Analysis and PDF generation check for request disconnections and can stop work when the client has disconnected.

### 5. Stateless JWT with Database-Backed Revocation via MongoDB TTL

JWTs are validated cryptographically. On logout, the token is added to the `tokenBlacklist` collection, where a MongoDB TTL index removes it after 3 days (`expireAfterSeconds: 259200`).

### 6. Decoupled Analysis and PDF Generation

Analyzing a resume and synthesizing a modified resume are maintained as separate endpoints (`POST /upload` and `GET /modified/:id`). This allows users to inspect their scores and gaps immediately, without waiting for the secondary HTML-to-PDF compilation step until they explicitly request an optimized export.

---

## Project Directory Structure

```text
Resume Analyzer/
├── .agents/
│   └── rules/
│       └── readme-guidelines.md       # Repository guidelines for documentation
├── Backend/
│   ├── src/
│   │   ├── config/
│   │   │   ├── mongoose-connection.js # MongoDB connection setup
│   │   │   └── multer-config.js       # In-memory file upload configuration
│   │   ├── controllers/
│   │   │   ├── auth controllers      # login, register, logout, getMe
│   │   │   └── resumeReportController # PDF parse and AI analysis controller
│   │   ├── middlewares/
│   │   │   └── isLoggedIn.js          # JWT & token blacklist verification
│   │   ├── models/
│   │   │   ├── user-model.js          # User schema
│   │   │   ├── token-blacklist-model  # Blacklisted tokens with TTL index
│   │   │   └── resume-model.js        # Detailed analysis & gap reports
│   │   ├── routes/
│   │   │   ├── authRoutes.js          # /api/auth routes
│   │   │   └── resumeRoutes.js        # /api/resume routes
│   │   ├── services/
│   │   │   └── ai.js                  # Gemini GenAI & Puppeteer PDF services
│   │   └── app.js                     # Express app setup & CORS config
│   ├── Dockerfile                     # Multi-stage production container
│   ├── package.json                   # Backend dependencies and scripts
│   └── server.js                      # Application entrypoint
├── Frontend/
│   ├── src/
│   │   ├── features/
│   │   │   ├── auth/                  # Authentication pages and protected routes
│   │   │   └── resumeAnalyse/         # Upload, Analysis, Preview, & Reports
│   │   ├── routes.jsx                 # Client router configuration
│   │   ├── style.scss                 # Global styling rules
│   │   ├── main.jsx                   # React DOM entrypoint
│   │   └── App.jsx                    # Root application component
│   ├── .env.development               # Local development environment vars
│   ├── .env.production                # Production API endpoint configuration
│   ├── package.json                   # Frontend dependencies and scripts
│   └── vite.config.js                 # Vite bundler configuration
└── README.md                          # Master documentation
```

---

## Setup & Run Instructions

### Prerequisites

Ensure you have the following installed on your machine:

- **Node.js**: `v20.x` or higher recommended (minimum `v18.x`)
- **npm**: `v9.x` or higher
- **MongoDB**: A running MongoDB instance (local or [MongoDB Atlas](https://www.mongodb.com/atlas))
- **Google Gemini API Key**: Obtain a key from [Google AI Studio](https://aistudio.google.com/)

---

### Environment Variables

#### Backend (`Backend/.env`)

Create a `.env` file inside the `Backend/` directory:

| Variable         | Description                                               | Example / Default                           |
| :--------------- | :-------------------------------------------------------- | :------------------------------------------ |
| `PORT`           | Port number the Express API server listens on             | `3000` or `5000`                            |
| `MONGODB_URI`    | MongoDB connection string URI                             | `mongodb://localhost:27017/resume-analyzer` |
| `GEMINI_API_KEY` | Google Gemini API Key                                     | `AIzaSy...`                                 |
| `JWT_SECRET`     | Secret key used for signing and verifying JSON Web Tokens | `your_secure_jwt_secret_key`                |

#### Frontend (`Frontend/.env.development` & `Frontend/.env.production`)

Create or review environment files inside the `Frontend/` directory:

| File               | Variable       | Value                                     |
| :----------------- | :------------- | :---------------------------------------- |
| `.env.development` | `VITE_API_URL` | `http://localhost:3000/api`               |
| `.env.production`  | `VITE_API_URL` | `https://your-production-backend.com/api` |

---

### Local Development Setup

#### 1. Clone the Repository

```bash
git clone https://github.com/aasif-10/Resume-Analyzer.git
cd "Resume-Analyzer"
```

#### 2. Configure and Run Backend

```bash
cd Backend

# Install dependencies
npm install

# Create .env file with your credentials
# (Refer to Backend Environment Variables table above)

# Start backend in development mode (with nodemon)
npm run dev

# Or start in standard production mode:
# npm start
```

_The backend API will be available at `http://localhost:3000`._

#### 3. Configure and Run Frontend

In a separate terminal:

```bash
cd Frontend

# Install dependencies
npm install

# Start Vite development server
npm run dev
```

_The frontend application will be available at `http://localhost:5173`._

---

### Docker Setup

The project includes a production-ready `Dockerfile` in the `Backend` directory that preconfigures Chromium and all necessary Linux dependencies for headless PDF generation without missing library errors:

```bash
cd Backend

# Build Docker image
docker build -t resume-analyzer-backend .

# Run Docker container
docker run -p 3000:3000 \
  -e PORT=3000 \
  -e MONGODB_URI="your_mongodb_connection_string" \
  -e GEMINI_API_KEY="your_gemini_api_key" \
  -e JWT_SECRET="your_jwt_secret" \
  resume-analyzer-backend
```

---

## API Reference

### Authentication Endpoints (`/api/auth`)

| Method | Endpoint             | Access  | Description                                                   |
| :----- | :------------------- | :------ | :------------------------------------------------------------ |
| `POST` | `/api/auth/register` | Public  | Register a new user (`email`, `password`, `name`)             |
| `POST` | `/api/auth/login`    | Public  | Authenticate user credentials and return HTTP-only JWT cookie |
| `GET`  | `/api/auth/logout`   | Public  | Invalidate current JWT and add token to blacklist collection  |
| `GET`  | `/api/auth/get-me`   | Private | Retrieve profile information for the authenticated user       |

### Resume Operations Endpoints (`/api/resume`)

| Method | Endpoint                   | Access  | Content-Type          | Description                                                                                   |
| :----- | :------------------------- | :------ | :-------------------- | :-------------------------------------------------------------------------------------------- |
| `POST` | `/api/resume/upload`       | Private | `multipart/form-data` | Upload PDF resume, job description, and optional self-description to generate analysis report |
| `GET`  | `/api/resume/all`          | Private | `application/json`    | Fetch all historical resume analysis reports for the authenticated user                       |
| `GET`  | `/api/resume/:id`          | Private | `application/json`    | Fetch a single detailed resume report by its MongoDB ID                                       |
| `GET`  | `/api/resume/modified/:id` | Private | `application/pdf`     | Generate and download an ATS-optimized, 1-page PDF resume                                     |

---

## Contributing & License

For bug reports or feature requests, open an issue on the [issues page](https://github.com/aasif-10/Resume-Analyzer/issues).

Distributed under the **ISC License**. See [LICENSE](LICENSE) for more information.
