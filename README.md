# PMS (Pharmacy Management System)

This repository contains a simple Pharmacy Management System (PMS) with a Node/Express backend and a React (Vite) frontend. The backend exposes REST APIs for medicines and suppliers and serves the frontend in production.

**Tech Stack**
- **Backend**: Node.js, Express, Mongoose (MongoDB)
- **Frontend**: React + Vite
- **Dev tools**: Nodemon, cross-env

**Prerequisites**
- Node.js (v16+ recommended) and npm
- A running MongoDB instance (local or cloud) and a connection URI

**Project Structure**
- `backend/` : Express server, routes, controllers, DB config
- `frontend/` : React app (Vite)
- `models/`, `routes/`, `controllers/` : backend MVC pieces
- `package.json` (root) : scripts to run backend and build frontend

**Environment Variables**
Create a `.env` file in `backend/` (or at project root if you prefer) with at least:

```powershell
MONGO_URI="your_mongo_connection_string"
PORT=5000
NODE_ENV=development
```

Replace `your_mongo_connection_string` with your MongoDB connection string.

**Setup**
From the project root, install root + backend dev dependencies and install frontend dependencies:

```powershell
npm install
npm install --prefix frontend
```

**Run — Development**
- Start the backend in development (uses `nodemon`):

```powershell
npm run dev
```

- Start the frontend dev server (in a separate terminal):

```powershell
npm run dev --prefix frontend
# or
cd frontend; npm run dev
```

By default the backend listens on the `PORT` from `.env` (fallback 5000). The frontend Vite dev server runs on its own port (usually 5173).

**Run — Production (build + serve)**
The root `build` script installs frontend deps and builds the frontend:

```powershell
npm run build
```

Then start the production server which will serve the built frontend from `frontend/dist`:

```powershell
npm start
```

**API Endpoints (overview)**
- `POST /api/login` — simple credentials check (hardcoded users)
- `GET/POST/PUT/DELETE /api/medicines` — medicines CRUD (see `routes/medicineRoutes.js`)
- `GET/POST/PUT/DELETE /api/suppliers` — suppliers CRUD (see `routes/supplierRoutes.js`)

Open the backend routes files for exact request/response shapes and required fields.

**Database**
- The backend connects to MongoDB using `MONGO_URI` (see `backend/config/db.js`).
- Ensure your MongoDB user/DB allow connections from your host or use a cloud MongoDB (Atlas) URI.

**Troubleshooting**
- If the backend fails to connect: verify `MONGO_URI`, network access, and that MongoDB is running.
- If frontend cannot reach backend in development, ensure CORS and that you are calling the correct backend port.

**Contributions & Contact**
- This project is scaffolded for learning and small deployments. If you'd like changes or help, open an issue or contact the author.

---

File added: `README.md` — contains setup, run, and API notes.
