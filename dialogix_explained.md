# 🚀 Dialogix — Project Breakdown

## App Preview

````carousel
![Login Page — Sci-fi dark theme with starfield, DIALOGIX branding, email/password form, and CONNECT button](C:/Users/Bhagya/.gemini/antigravity-ide/brain/b181d345-7318-4d18-9c99-1774d20aa253/dialogix_login_maximized_1792646541083.png)
<!-- slide -->
![Signup Page — "First contact" header, username/email/password fields, INITIALIZE button](C:/Users/Bhagya/.gemini/antigravity-ide/brain/b181d345-7318-4d18-9c99-1774d20aa253/dialogix_signup_1792646560111.png)
````

## What Is Dialogix?

**Dialogix** is a full-stack AI chat platform — think ChatGPT-style interface — with a stunning sci-fi/space theme. Users sign up, create chat sessions, and have conversations powered by **Groq's LLaMA 3.3 70B** AI model.

---

## 🏗️ Architecture Overview

```mermaid
graph TB
    subgraph Frontend["Frontend (React + Vite)"]
        UI["React 19 UI"]
        Router["React Router"]
        Auth["AuthContext (JWT)"]
        Axios["Axios HTTP Client"]
        Socket["Socket.io Client"]
        Three["Three.js / R3F"]
        Particles["TSParticles"]
    end

    subgraph Backend["Backend (Node.js + Express)"]
        API["Express REST API"]
        JWT["JWT Auth Middleware"]
        Controllers["Controllers (Auth + Chat)"]
        SocketIO["Socket.io Server"]
    end

    subgraph External["External Services"]
        MongoDB["MongoDB Atlas"]
        Groq["Groq AI API (LLaMA 3.3 70B)"]
    end

    UI --> Router
    UI --> Auth
    UI --> Axios
    UI --> Socket
    UI --> Three
    UI --> Particles
    Axios -->|HTTP + JWT| API
    Socket -->|WebSocket| SocketIO
    API --> JWT
    JWT --> Controllers
    Controllers -->|Mongoose| MongoDB
    Controllers -->|groq-sdk| Groq
```

---

## 📦 Tech Stack Breakdown

### Backend (`server/`)

| Technology | Purpose |
|---|---|
| **Express.js v5** | REST API server and routing |
| **MongoDB + Mongoose v9** | NoSQL database for users & chats |
| **Socket.io v4** | Real-time typing indicators via WebSocket |
| **Groq SDK** | Calls LLaMA 3.3 70B for AI responses |
| **JWT (jsonwebtoken)** | Stateless token authentication |
| **bcryptjs** | Password hashing |
| **dotenv** | Environment variable management |

### Frontend (`client/`)

| Technology | Purpose |
|---|---|
| **React 19** | UI framework with hooks |
| **Vite 7** | Dev server and build tool |
| **React Router v7** | Client-side routing (Login/Signup/Chat) |
| **Tailwind CSS v4** | Utility-first styling |
| **Axios** | HTTP client with JWT interceptors |
| **Socket.io Client** | Real-time typing events |
| **Three.js + React Three Fiber** | 3D robot head animation |
| **Framer Motion** | Smooth UI animations |
| **TSParticles** | Starfield background effect |
| **React Markdown** | Formatted bot message rendering |

---

## 🔄 How It Works (Flow)

### 1. Authentication Flow
```
User → Signup/Login Form → POST /api/auth/signup or /login
→ Server hashes password (bcrypt) → Stores in MongoDB
→ Returns JWT token → Saved in localStorage
→ All subsequent API calls include: Authorization: Bearer <token>
```

### 2. Chat Flow
```
User types message → POST /api/chat/sessions/:id/message
→ JWT middleware verifies token
→ chatController sends message history to Groq AI
→ Groq returns AI response (LLaMA 3.3 70B)
→ Both messages saved to MongoDB
→ Response returned to frontend → Rendered with Markdown
```

### 3. Real-time Typing Indicator
```
User starts typing → Socket.io emits "typing" event
→ Server broadcasts "bot_typing" to chat room
→ Other clients show typing indicator animation
```

---

## 📁 Key Files Explained

### Backend

| File | What It Does |
|---|---|
| [`server/index.js`](file:///e:/dialogix/server/index.js) | Express app + MongoDB connection + Socket.io setup |
| [`server/controllers/authController.js`](file:///e:/dialogix/server/controllers/authController.js) | Signup (hash + store) and Login (verify + issue JWT) |
| [`server/controllers/chatController.js`](file:///e:/dialogix/server/controllers/chatController.js) | CRUD for sessions + sends messages to Groq AI |
| [`server/models/User.js`](file:///e:/dialogix/server/models/User.js) | Mongoose schema: username, email, hashed password |
| [`server/models/Chat.js`](file:///e:/dialogix/server/models/Chat.js) | Mongoose schema: userId, title, messages array |
| [`server/middleware/auth.js`](file:///e:/dialogix/server/middleware) | JWT verification middleware |

### Frontend

| File | What It Does |
|---|---|
| [`client/src/App.jsx`](file:///e:/dialogix/client/src/App.jsx) | React Router setup (routes to Login, Signup, Chat) |
| [`client/src/pages/Login.jsx`](file:///e:/dialogix/client/src/pages/Login.jsx) | Sci-fi themed login form |
| [`client/src/pages/Signup.jsx`](file:///e:/dialogix/client/src/pages/Signup.jsx) | Registration form with confirm password |
| [`client/src/pages/Chat.jsx`](file:///e:/dialogix/client/src/pages/Chat.jsx) | Main chat page (sidebar + chat window) |
| [`client/src/components/ChatWindow.jsx`](file:///e:/dialogix/client/src/components/ChatWindow.jsx) | Message display, input box, send logic |
| [`client/src/components/Sidebar.jsx`](file:///e:/dialogix/client/src/components/Sidebar.jsx) | Chat session list with create/delete/rename |
| [`client/src/components/MessageBubble.jsx`](file:///e:/dialogix/client/src/components/MessageBubble.jsx) | Individual message with markdown rendering |
| [`client/src/components/RobotHead.jsx`](file:///e:/dialogix/client/src/components/RobotHead.jsx) | 3D animated robot head (Three.js) |
| [`client/src/components/Starfield.jsx`](file:///e:/dialogix/client/src/components/Starfield.jsx) | Animated starfield background |
| [`client/src/components/BootSequence.jsx`](file:///e:/dialogix/client/src/components/BootSequence.jsx) | Terminal-style boot animation |
| [`client/src/components/CommandPalette.jsx`](file:///e:/dialogix/client/src/components/CommandPalette.jsx) | Command palette UI for power users |

---

## 🌐 API Endpoints

| Method | Endpoint | Auth? | Description |
|---|---|---|---|
| `POST` | `/api/auth/signup` | ❌ | Register new user |
| `POST` | `/api/auth/login` | ❌ | Login, get JWT |
| `GET` | `/api/chat/sessions` | ✅ | List user's sessions |
| `POST` | `/api/chat/sessions` | ✅ | Create new session |
| `GET` | `/api/chat/sessions/:id` | ✅ | Get session + messages |
| `POST` | `/api/chat/sessions/:id/message` | ✅ | Send message, get AI reply |
| `PATCH` | `/api/chat/sessions/:id/rename` | ✅ | Rename session |
| `DELETE` | `/api/chat/sessions/:id` | ✅ | Delete session |

---

## ⚠️ Current Status

> [!WARNING]
> **Backend couldn't start** — The MongoDB Atlas cluster DNS (`cluster0.kzbfshy.mongodb.net`) is not resolving. This could mean:
> - The MongoDB Atlas cluster is paused/deleted (free tier clusters pause after 60 days of inactivity)
> - Network/firewall is blocking the connection
>
> **Frontend is running** at `http://localhost:5173` and showing the Login page, but login/signup won't work without the backend.

### To fix:
1. Go to [MongoDB Atlas](https://cloud.mongodb.com) → Resume or recreate the cluster
2. Update the `MONGO_URI` in [`server/.env`](file:///e:/dialogix/server/.env) if needed
3. Run `node index.js` from the `server/` directory
