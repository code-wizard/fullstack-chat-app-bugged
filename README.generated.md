# Codebase Summary

**Fullstack_Chat_App** is a full-stack chat application built with Node.js (Express) for the backend and React (Vite + Tailwind) for the frontend. It enables real-time messaging between users, user authentication, profile management, and theme customization. The backend uses MongoDB for data storage and integrates with Cloudinary for media uploads, while the frontend provides a modern, responsive chat interface.

---

## Backend (Node.js/Express REST API) — Located in `backend/`

- **Entry Point:** `backend/src/index.js` — Main Express server setup and initialization.
- **Configuration:** Environment variables managed via `.env` (not tracked in git).
- **Database:** MongoDB connection logic in `backend/src/lib/db.js`.
- **Socket Integration:** Real-time messaging via Socket.io in `backend/src/lib/socket.js`.
- **Cloudinary Integration:** Media upload logic in `backend/src/lib/cloudinary.js`.

### Structure

- **controllers/** — Route handler logic:
  - `auth.controller.js`: User authentication (login, signup).
  - `message.controller.js`: Message creation, retrieval.
- **middleware/** — Express middleware:
  - `auth.middleware.js`: JWT authentication and user verification.
- **models/** — Mongoose schemas:
  - `user.model.js`: User data structure.
  - `message.model.js`: Message data structure.
- **routes/** — API route definitions:
  - `auth.route.js`: Auth endpoints.
  - `message.route.js`: Message endpoints.
- **lib/** — Utility modules:
  - `db.js`: MongoDB connection.
  - `cloudinary.js`: Cloudinary setup.
  - `socket.js`: Socket.io server logic.
  - `utils.js`: Helper functions.
- **seeds/** — Data seeding scripts:
  - `user.seed.js`: Seed initial users.

---

## Frontend (React SPA) — Located in `frontend/`

- **Entry Point:** `frontend/src/main.jsx` — React app bootstrap.
- **Root Component:** `frontend/src/App.jsx` — Main app layout and routing.
- **Styling:** Tailwind CSS configuration in `tailwind.config.js` and `postcss.config.js`.
- **API Integration:** Axios setup in `frontend/src/lib/axios.js`.

### Structure

- **components/** — Reusable UI components:
  - `AuthImagePattern.jsx`, `ChatContainer.jsx`, `ChatHeader.jsx`, `MessageInput.jsx`, `Navbar.jsx`, `NoChatSelected.jsx`, `Sidebar.jsx`
  - `skeletons/`: Loading skeletons for chat and sidebar.
- **constants/** — App-wide constants (`index.js`).
- **lib/** — Utility functions and Axios instance.
- **pages/** — Route-level components:
  - `HomePage.jsx`, `LoginPage.jsx`, `ProfilePage.jsx`, `SettingsPage.jsx`, `SignUpPage.jsx`
- **store/** — Zustand-based state management:
  - `useAuthStore.js`: Auth state.
  - `useChatStore.js`: Chat state.
  - `useThemeStore.js`: Theme state.

---

## Architecture Notes

- **Authentication:** JWT-based, handled in backend and persisted in frontend store.
- **Real-Time Messaging:** Socket.io for instant message delivery.
- **Media Uploads:** Cloudinary integration for user avatars and message attachments.
- **State Management:** Zustand for lightweight, scalable state handling.
- **Styling:** Tailwind CSS for rapid UI development.

---

## Local Setup Instructions

### Prerequisites

- **Node.js LTS (18.x or 20.x) and npm**
- **MongoDB** (local or Atlas)
- **Git**

> **Note:** Use Node.js 20.x for best compatibility. If you encounter OpenSSL issues, use the legacy provider flag as shown below.

### Manual Setup

#### Backend

```sh
cd backend
npm install
# Copy .env.example to .env and fill in your MongoDB/Cloudinary credentials
npm run seed # (optional) Seed initial users
npm start
```

#### Frontend

```sh
cd frontend
npm install
npm run dev
```

### Verification

- **Backend API:** http://localhost:5000/api/
- **Frontend:** http://localhost:5173

### Troubleshooting

- **OpenSSL errors:** Use `export NODE_OPTIONS=--openssl-legacy-provider` (macOS/Linux) or `set NODE_OPTIONS=--openssl-legacy-provider` (Windows).
- **MongoDB connection errors:** Check your `.env` for correct URI.
- **Cloudinary errors:** Ensure your Cloudinary credentials are set in `.env`.

---

**Note:** This app uses JWT for API security, Socket.io for real-time communication, and follows a RESTful architecture with a modern React frontend.

---
