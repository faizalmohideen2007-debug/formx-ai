# FormX AI - Full Stack AI Platform

**FormX AI** is a premium, futuristic full-stack generative AI workspace client. The codebase is fully structured with Node/Express (TypeScript) on the backend, React (Vite, TypeScript, Tailwind CSS) on the frontend, and PostgreSQL for database persistence.

---

## Folder Structure

```
formx-ai/
├── database/
│   └── schema.sql              # PostgreSQL database schema definitions
├── backend/
│   ├── src/
│   │   ├── controllers/        # Express handlers (auth, chat, vision, admin, billing)
│   │   ├── db/                 # Database pooling client & zero-config JSON fallback mode
│   │   ├── middleware/         # JWT verification & admin guard checkpoints
│   │   ├── routes/             # REST API endpoint routes mapping
│   │   └── server.ts           # Server entry point with Websockets connections
│   ├── package.json
│   ├── tsconfig.json
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── components/         # Common UI containers (Navbar, Sidebar)
│   │   ├── context/            # Global contexts (Auth, Theme)
│   │   ├── pages/              # Client panels (Landing, Dashboard, Chat, Image, Video, Voice, Admin)
│   │   ├── App.tsx             # Protected routes configuration and layouts mapping
│   │   ├── index.css           # Tailwind custom core styles and glassmorphism styling
│   │   └── main.tsx            # React bootstrap script
│   ├── package.json
│   ├── tailwind.config.js
│   ├── vite.config.ts
│   └── .env.example
└── README.md                   # Setup manual and telemetry maps
```

---

## Installation & Setup Guide

### 1. Database Setup
FormX AI supports two database options out of the box:
- **PostgreSQL (Production)**: Create a database instance and execute the schema located in [schema.sql](file:///c:/Users/ELCOT/.gemini/farmers-ai/database/schema.sql).
- **JSON File Fallback (Development)**: If `DATABASE_URL` is omitted, the backend will automatically instantiate and read/write mock records inside `db_fallback.json` in the root. This requires zero setup!

### 2. Environment Variables Setup
Initialize configurations inside backend and frontend directories using templates:
- Copy [backend/.env.example](file:///c:/Users/ELCOT/.gemini/farmers-ai/backend/.env.example) to `backend/.env` and update credentials.
- Copy [frontend/.env.example](file:///c:/Users/ELCOT/.gemini/farmers-ai/frontend/.env.example) to `frontend/.env` and specify API URLs.

### 3. Backend Service
1. Navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Boot the local development server:
   ```bash
   npm run dev
   ```
   *The Express backend server will listen on port `5000` with WebSocket connections on path `/voice-chat` and `/video-chat`.*

### 4. Frontend Client
1. Navigate to the frontend directory:
   ```bash
   cd ../frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Run the client development server:
   ```bash
   npm run dev
   ```
   *The Vite application will compile and launch local preview panels on `http://localhost:5173`.*

---

## Features & Quota Tiers

### 1. Free Mode (All Rounder)
- **AI Text Assistant**: Chat responses with low-latency query token streaming.
- **Quota**: Capped at 20 chat requests daily. Auto-resets at midnight.
- **Display**: "Free Plan"

### 2. Ultra Plan
- **AI Image Creator**: Style cards preview, resolution selections, upscale/download actions.
- **Image Upload Analysis**: Computer vision telemetry extracts bounding tags and descriptors.
- **Upgrade Cost**: $29/month (Unlocks 500 Credits).

### 3. Super Computer Mode
- **AI Video Generator**: Synthesizes MP4 clips up to 20 seconds with loading meters.
- **Live Voice Chat**: WebSocket microphone voice captures and Speech Synthesis playback.
- **Live Video Chat**: Captures camera streams and paints object bounding overlays on canvas frames.
- **Upgrade Cost**: $99/month (Unlocks 1000 Credits).

---

## User Authentication & Admin Controls

- **Automatic Admin Elevation**: The first user to register an account in the database is automatically granted the `admin` role.
- **Google OAuth Simulation**: The Login/Register pages support simulated Google credentials validation, which automatically seeds account records.
- **Settings Registry**: Admins can use the Admin Panel to toggle global settings such as `maintenance_mode`, update `app_version`, and modify user quota credits.

---

## Production Configuration

To deploy the full-stack system in a production container, you can use the following multi-stage **Dockerfile** template at the root directory:

```dockerfile
# Stage 1: Build the React client
FROM node:20-alpine AS client-builder
WORKDIR /app/frontend
COPY frontend/package*.json ./
RUN npm install
COPY frontend/ ./
RUN npm run build

# Stage 2: Build the Node Express backend
FROM node:20-alpine
WORKDIR /app
COPY backend/package*.json ./backend/
RUN cd backend && npm install
COPY backend/ ./backend/
RUN cd backend && npm run build

# Move built client files to backend public assets if serving from Express
COPY --from=client-builder /app/frontend/dist /app/backend/public

# Run setup
EXPOSE 5000
ENV NODE_ENV=production
WORKDIR /app/backend
CMD ["npm", "start"]
```
