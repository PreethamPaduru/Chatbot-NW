# EduReach College Platform

EduReach is a full-stack college information and admissions engagement app. Visitors can explore a college-style landing page, create an account, and—after signing in—ask an AI counselor questions grounded in a college knowledge base.

The project includes a React and TypeScript client, an Express and TypeScript API, JWT authentication, MongoDB persistence, and a retrieval-augmented generation (RAG) chat flow powered by Google Gemini and MongoDB Atlas Vector Search.

> **Project scope:** The AI chat is implemented. The counselor call popup is currently a UI placeholder; outbound voice calling and Vapi integration are not implemented.

## Features

- College landing page with course, mentor, campus life, event, and placement sections.
- Signup and login with bcrypt password hashing and JWT authentication.
- Authenticated chat interface with suggested questions.
- RAG knowledge ingestion: loads `server/knowledge-base/edureach-knowledge.txt`, splits it into chunks, creates Google embeddings, and stores them in MongoDB Atlas.
- Chat retrieval using Atlas Vector Search, followed by a Gemini response.
- Responsive client styling with Tailwind CSS.

## Technology

| Area | Stack |
| --- | --- |
| Client | React 19, TypeScript, Vite, Tailwind CSS 4, React Router, Axios |
| API | Node.js, Express 5, TypeScript |
| Database | MongoDB Atlas with Mongoose and LangChain Atlas Vector Search |
| AI | Google Gemini (`gemini-2.5-flash`) and `gemini-embedding-001` via LangChain |
| Authentication | bcryptjs and JSON Web Tokens |

## Requirements

- Node.js 24 or later (the server uses Node's direct TypeScript support)
- npm
- A MongoDB Atlas database
- A Google AI Studio API key

## Run locally

### 1. Configure the server

```bash
cd server
npm install
```

Create `server/.env` using the following values:

```dotenv
PORT=5000
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster-url>/<database>
JWT_SECRET=<long-random-secret>
JWT_EXPIRES_IN=7d
CLIENT_URL=http://localhost:5173
GOOGLE_API_KEY=<google-ai-studio-api-key>
```

`server/.env.example` is included as a template. Keep real credentials in `.env`; do not commit them.

Start the API:

```bash
npm run dev
```

The server listens at `http://localhost:5000`. On startup it connects to MongoDB and indexes the knowledge text if the `edureach_db.knowledge_docs` collection does not already contain embedded chunks.

### 2. Configure MongoDB Atlas Vector Search

Create a Vector Search index on the `edureach_db.knowledge_docs` collection named `edureach_vector_index`. Use `embedding` as the vector field and set `numDimensions` to the dimension of `gemini-embedding-001` embeddings (3072). A matching Atlas Vector Search index is required for chat retrieval; a normal MongoDB index is not sufficient.

### 3. Start the client

In a second terminal:

```bash
cd client
npm install
npm run dev
```

Open `http://localhost:5173`. The client currently calls the API at `http://localhost:5000/api` (configured in `client/src/services/api.ts`).

## API overview

| Method | Endpoint | Access | Purpose |
| --- | --- | --- | --- |
| `POST` | `/api/auth/register` | Public | Create an account |
| `POST` | `/api/auth/login` | Public | Authenticate and receive a JWT |
| `GET` | `/api/auth/me` | Bearer token | Return the signed-in user's profile |
| `POST` | `/api/chat/message` | Bearer token | Get an answer from the college knowledge base |

The chat request body is `{ "message": "What courses do you offer?" }`. Successful responses return the answer under `data.message`.

## Project structure

```text
edureach-platform/
├── client/
│   └── src/                 # React pages, components, auth context, and API services
└── server/
    ├── knowledge-base/      # Source text used for retrieval
    └── src/
        ├── config/          # MongoDB connection
        ├── controllers/     # Auth and chat request handlers
        ├── middleware/      # JWT authentication and error handling
        ├── models/          # Mongoose models
        ├── routes/          # API routes
        └── services/        # RAG ingestion and response generation
```

## Known limitations

- `CallPopup` displays a placeholder. No real-time voice or outbound call functionality is connected.
- The demo college content is static and should be replaced with verified institution information before presenting it as a real college service.
- The client API URL is currently hard-coded to localhost, so deployment requires configuring it for the hosted API.
