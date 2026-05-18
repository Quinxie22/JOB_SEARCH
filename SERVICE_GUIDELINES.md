# 🚀 Beginner's Guide: Microservices Implementation

This document provides a detailed, step-by-step guide for Reine and Sylvano to build the 4-service Job Platform. It is designed for beginners.

## 📌 Phase 1: Initial Setup

### 1. Clone the Repository
First, get the code onto your local machine. Open your terminal or command prompt and run:
```bash
git clone <your-repo-url>
cd Job_Platform_Microservices
```

### 2. Set Up a Virtual Environment
Since this is a Python project, you must create a virtual environment to keep your project's dependencies isolated from your computer's global Python installation.
```bash
# On Windows
python -m venv venv
venv\Scripts\activate

# On Mac/Linux
python3 -m venv venv
source venv/bin/activate
```
*Note: You will know it worked if you see `(venv)` at the beginning of your terminal prompt.*

### 3. Install Backend Dependencies
With your virtual environment active, install the packages required for FastAPI, PostgreSQL, Redis, and WebSockets.
```bash
pip install -r requirements.txt
```

---

## 📁 Phase 2: Project File Structure

A clean folder structure is critical for microservices. We recommend a "monorepo" approach where all services live in one repository. Here is exactly how your project should look:

### The Complete Structure
```text
Job_Platform_Microservices/
│
├── backend/
│   ├── requirements.txt          # Python dependencies
│   ├── docker-compose.yml        # To run Postgres, Redis, Meilisearch
│   ├── .env                      # Environment variables (DO NOT COMMIT)
│   │
│   ├── shared/                   # Shared utilities for all services
│   │   ├── __init__.py
│   │   ├── auth.py               # JWT validation code
│   │   ├── database.py           # DB connection setup
│   │   └── events.py             # Redis publish/subscribe functions
│   │
│   ├── identity_service/         # 👩‍💻 Reine's Service
│   │   ├── __init__.py
│   │   ├── main.py               # FastAPI entry point (Port 8001)
│   │   ├── models.py             # Database tables (Users, Profiles)
│   │   ├── schemas.py            # Pydantic models (Input validation)
│   │   └── routes/               # API Endpoints
│   │       ├── auth.py
│   │       └── profile.py
│   │
│   ├── jobs_service/             # 👩‍💻 Reine's Service
│   │   ├── __init__.py
│   │   ├── main.py               # FastAPI entry point (Port 8002)
│   │   ├── models.py             # Database tables (Jobs, Applications)
│   │   └── routes/
│   │
│   ├── search_service/           # 👨‍💻 Sylvano's Service
│   │   ├── __init__.py
│   │   ├── main.py               # FastAPI entry point (Port 8003)
│   │   └── event_consumer.py     # Background task listening to Redis
│   │
│   └── chat_service/             # 👨‍💻 Sylvano's Service
│       ├── __init__.py
│       ├── main.py               # FastAPI & Socket.io (Port 8004)
│       ├── models.py             # Chat history tables
│       └── sockets.py            # WebSocket event handlers
│
└── frontend/                     # 🖥️ Next.js or React UI
    ├── package.json              # Node dependencies
    ├── .env.local                # Frontend env variables
    ├── public/
    └── src/
        ├── components/           # Reusable UI components (Buttons, Navbars)
        ├── pages/                # Next.js pages (or React Router routes)
        ├── hooks/                # Custom React hooks (e.g., useAuth)
        └── services/             # API connection files
            ├── identityApi.js    # Calls Port 8001
            ├── jobsApi.js        # Calls Port 8002
            ├── searchApi.js      # Calls Port 8003
            └── chatApi.js        # Calls Port 8004
```

---

## 👥 Phase 3: Team Responsibilities & Workflow

### 👩‍💻 Mbiangoupii Ngoba Reine
**Assigned Services:** `identity_service` (Port 8001) & `jobs_service` (Port 8002)

**Step-by-step workflow:**
1. **Database Setup**: Start by writing the SQLAlchemy models in `models.py` for Users, Profiles, and Jobs. Create the tables in the database.
2. **Schemas**: Write Pydantic schemas in `schemas.py` to define exactly what data your endpoints expect from the frontend.
3. **Endpoints**: Build the FastAPI routes. Test them using FastAPI's built-in Swagger UI at `http://localhost:8001/docs`.
4. **Events**: When you create a job in `jobs_service`, use the shared `events.py` file to send a `job.created` message to Redis so Sylvano's search engine knows about it.

### 👨‍💻 Sylvano
**Assigned Services:** `search_service` (Port 8003) & `chat_service` (Port 8004)

**Step-by-step workflow:**
1. **Redis Listener**: Start by writing scripts (`event_consumer.py`) that connect to Redis and listen for the events Reine is publishing.
2. **Search Indexing**: When you receive a `job.created` event, format that data and push it into Meilisearch.
3. **WebSockets**: Set up `python-socketio` in the `chat_service`. Write simple HTML/JS frontend scripts to test if you can send and receive messages in real-time.
4. **Inter-service API Calls**: If you need user details for the chat, use `httpx` to make a GET request to Reine's `identity_service` to fetch the user's name and avatar.

---

## 🏃 Phase 4: How to Run the Project Locally

To test this microservices project, you must run the databases and **all** individual services at the same time.

### 1. Start the Databases
Open a terminal, navigate to the backend, and start Postgres, Redis, and Meilisearch using Docker:
```bash
cd backend
docker-compose up -d
```

### 2. Start the Backend Services
Because these are microservices, you need a separate terminal window for EACH service. Make sure your virtual environment is activated in every terminal!

**Terminal 1 (Identity - Reine):**
```bash
cd backend/identity_service
uvicorn main:app --port 8001 --reload
```

**Terminal 2 (Jobs - Reine):**
```bash
cd backend/jobs_service
uvicorn main:app --port 8002 --reload
```

**Terminal 3 (Search - Sylvano):**
```bash
cd backend/search_service
uvicorn main:app --port 8003 --reload
```

**Terminal 4 (Chat - Sylvano):**
```bash
cd backend/chat_service
uvicorn main:app --port 8004 --reload
```

### 3. Start the Frontend
Open a 5th terminal for the React/Next.js frontend.
```bash
cd frontend
npm install
npm run dev
```

---

## 💡 Beginner Tips for Success

1. **Test Incrementally**: Don't write 500 lines of code at once. Write one endpoint (like Login), start the server, and test it in Swagger UI immediately.
2. **Git Workflow**: 
   - Reine should work on a branch named `feature/reine-backend`.
   - Sylvano should work on `feature/sylvano-backend`.
   - Never push directly to `main`.
3. **Environment Variables**: Never hardcode database passwords in your `.py` files. Always use `os.getenv("DATABASE_URL")` reading from the `.env` file.
