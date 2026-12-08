# DzidzaAI

DzidzaAI is an AI-powered learning platform that brings tutoring, study materials, practice, planning, and progress tracking into one workspace. Learners can ask questions, study their own documents, generate practice resources, prepare for exams, and build consistent study habits. The platform is designed around each learner's subjects, goals, and activity rather than a one-size-fits-all study routine.

## What the platform does

### Learn with an AI tutor

- Ask questions in a conversational tutor and get explanations tailored to a topic or learning goal.
- Upload study documents and ask questions about their contents.
- Use voice-based tutoring for spoken study interactions.
- Ask for concept explanations, topic notes, practice problems, and insights into knowledge gaps.

### Practice and check understanding

- Generate quizzes for a subject, choose a difficulty, answer questions, and review results.
- Create flashcards, review cards that are due, and track review activity.
- Work through exam-style practice and past-paper study flows.
- Submit essays for AI-assisted grading and feedback.
- Explore coding practice and a digital whiteboard as additional learning tools.

### Plan and stay focused

- Build a learning path around a subject and mark milestones as they are completed.
- Organize study time in a timetable, with AI-assisted schedule optimization.
- Run focused study sessions with Pomodoro intervals and breaks, and keep a record of focus sessions.

### See progress and study with others

- View study activity and performance through personal and subject-level analytics.
- Review knowledge-gap insights and AI-generated coaching messages to help choose what to study next.
- Connect with study partners, discover or create study groups, and manage partner requests.
- Receive notifications and track profile, academic subjects, and learning goals.

## How a learner uses DzidzaAI

1. Complete onboarding to set up a study profile and learning goals.
2. Choose a subject and start with the AI tutor, a document, or a generated learning path.
3. Reinforce learning with quizzes, flashcards, practice problems, exam preparation, or essay feedback.
4. Schedule study sessions, use focus mode, and review progress to decide what to work on next.
5. Study alongside peers through partner and group features.

## Platform components

- **Web app:** React, TypeScript, and Vite single-page application.
- **API:** Node.js and Express service with authenticated APIs for learning, content, and user activity.
- **Background processing:** Redis and BullMQ worker for document-processing jobs.
- **Data and search:** MongoDB for application data and Qdrant for document-vector search.
- **AI integrations:** OpenAI and Google Gemini integrations; configure provider credentials in the environment.
- **Deployment:** Docker Compose definitions for the app, API, worker, and supporting services.

## Run locally

### Requirements

- Node.js 18 or newer and npm
- MongoDB, Redis, and Qdrant
- An API key for at least one configured AI provider to use AI-powered features

Start the required services using Docker Compose from the repository root:

```bash
docker compose up -d mongo redis qdrant
```

Install dependencies and configure the backend environment:

```bash
npm install
npm run install:all
cp .env.example backend/.env
```

Edit `backend/.env` for local development. In particular, use host-accessible service URLs and a development frontend URL:

```dotenv
NODE_ENV=development
CLIENT_URL=http://localhost:5173
MONGODB_URI=mongodb://localhost:27017/dzidzaai
REDIS_URL=redis://localhost:6379
QDRANT_URL=http://localhost:6333
```

Set secure local token secrets and add an AI provider key. Then run the frontend and API together from the repository root:

```bash
npm run dev
```

Open the Vite URL printed in the terminal (typically `http://localhost:5173`). The frontend's development proxy forwards `/api` requests to the backend.

To run services individually, use `npm run dev:backend` and `npm run dev:frontend` from the repository root. Start the document worker separately with `npm run worker` from `backend/` when testing background document processing.

## Production deployment

1. Copy `.env.example` to `.env` and set production URLs, secure token secrets, AI provider credentials, and any email or object-storage settings you plan to use.
2. Build and start the Compose deployment:

```bash
docker compose -f docker-compose.prod.yml up --build -d
```

The production Compose file starts MongoDB, Redis, Qdrant, the API, the background worker, and the web frontend. Review the Compose and environment configuration and adapt domains, storage, and operational settings before exposing a deployment publicly. Never commit real credentials or `.env` files.

## Repository layout

```text
backend/       Express API, services, data models, and document worker
frontend/      React + TypeScript web application
.env.example  Example configuration for local and Compose deployments
docker-compose.yml       Local multi-service setup
docker-compose.prod.yml  Production-oriented Compose setup
```

## Development scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Run backend and frontend together |
| `npm run dev:backend` | Run the backend in watch mode |
| `npm run dev:frontend` | Run the Vite development server |
| `npm run build:frontend` | Type-check and build the frontend |
| `npm run start:backend` | Start the backend |
| `npm run worker` (from `backend/`) | Start the document-processing worker |

DzidzaAI is under active development. Feature availability can depend on valid service configuration and third-party AI credentials.