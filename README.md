# 💬 Chat App

A real-time chat application built with **Node.js, Express & Socket.io** on the backend and **React, Vite & Tailwind CSS** on the frontend. Features user authentication, one-to-one messaging, file/image uploads, and live message delivery.

![Frontend preview](https://img.shields.io/badge/Frontend-React%2019-blue?logo=react)
![Backend preview](https://img.shields.io/badge/Backend-Node.js%20%2B%20Express-green?logo=node.js)
![Database](https://img.shields.io/badge/Database-MongoDB-green?logo=mongodb)
![Real-time](https://img.shields.io/badge/Real--time-Socket.io-red?logo=socket.io)

## ✨ Features

- 🔐 **User authentication** — signup, login, JWT-based sessions (httpOnly cookies), password hashing with bcrypt
- 💬 **Real-time messaging** — instant message delivery via Socket.io
- 📁 **Media sharing** — image/file uploads powered by Cloudinary
- 👤 **User profiles** — view and update your profile
- 🎨 **Modern UI** — React 19 + Tailwind CSS 4 + daisyUI, responsive layout
- ⚡ **Fast dev experience** — Vite with HMR, Zustand state management, React Router
- 🏥 **Health check** — `/api/health` endpoint

## 🛠 Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React 19, Vite, Tailwind CSS 4, daisyUI |
| State | Zustand |
| Routing | React Router DOM 7 |
| HTTP client | Axios |
| Real-time client | Socket.io-client |
| Icons | Lucide React |
| Notifications | React Hot Toast |
| Backend | Node.js, Express 5, Socket.io 4 |
| Database | MongoDB (Mongoose) |
| Auth | JWT, bcryptjs, cookie-parser |
| File storage | Cloudinary |
| Linter | Oxlint |

## 📁 Project Structure

```
chat-app/
├── backend/                      # Node.js + Express API server
│   ├── package.json
│   └── src/
│       ├── index.js              # App entry point (port 10000)
│       ├── lib/
│       │   ├── db.js             # MongoDB connection
│       │   └── socket.js         # Socket.io server setup
│       ├── controllers/          # Route controllers (auth, messages)
│       ├── middleware/           # Auth middleware, etc.
│       ├── models/               # Mongoose models (User, Message)
│       ├── routes/               # /api/auth, /api/messages
│       └── seeds/                # Database seed scripts
└── frontend/                     # React + Vite client
    ├── package.json
    ├── index.html
    ├── vite.config.js
    ├── tailwind.config.js / postcss.config.js
    └── src/
        ├── main.jsx
        ├── App.jsx               # Routes & auth guard
        ├── index.css
        ├── components/           # Navbar, etc.
        ├── pages/                # Home, SignUp, Login, Profile
        ├── store/                # Zustand stores (useAuthStore)
        ├── lib/                  # API + socket client instances
        └── assets/
```

## 🚀 Getting Started

### Prerequisites

- Node.js (v18+)
- npm or yarn
- A MongoDB database (local or [MongoDB Atlas](https://www.mongodb.com/cloud/atlas))
- A [Cloudinary](https://cloudinary.com/) account (for image uploads)

### 1. Clone the repository

```bash
git clone https://github.com/anika107/chat-app.git
cd chat-app
```

### 2. Backend setup

```bash
cd backend
npm install
```

Create a `.env` file in `backend/` (copy from `.env.example` if provided):

```env
PORT=10000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
JWT_EXPIRE=7d
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
CLIENT_URL=http://localhost:5173
```

Run the backend:

```bash
# Development (with auto-reload)
npm run dev

# Production
npm start
```

The server runs on `http://localhost:10000` (or the `PORT` env var).

### 3. Frontend setup

```bash
cd frontend
npm install
```

Create a `.env` file in `frontend/`:

```env
VITE_API_URL=http://localhost:10000
```

Run the frontend:

```bash
npm run dev      # starts Vite dev server (usually http://localhost:5173)
npm run build    # production build
npm run preview  # preview production build
npm run lint     # run Oxlint
```

### 4. Open the app

Visit `http://localhost:5173` in your browser. Sign up or log in to start chatting.

## 📜 Available Scripts

**Backend (`/backend`)**

| Script | Description |
|--------|-------------|
| `npm run dev` | Start server with nodemon (auto-restart) |
| `npm start` | Start production server |

**Frontend (`/frontend`)**

| Script | Description |
|--------|-------------|
| `npm run dev` | Start Vite dev server |
| `npm run build` | Build for production |
| `npm run preview` | Preview production build locally |
| `npm run lint` | Run Oxlint |

## 🌍 Deployment

- **Frontend** is deployed on Vercel: https://chat-app-n6ux.vercel.app
- **Backend** can be deployed on Render, Railway, Fly.io, or any Node hosting platform. Make sure to:
  - Set all `.env` variables in your hosting dashboard
  - Update the CORS `origin` in `backend/src/index.js` to your frontend URL
  - Update `VITE_API_URL` to point to your deployed backend

## 🤝 Contributing

Contributions are welcome! Feel free to open issues or submit pull requests.

1. Fork the repo
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

## 🙋‍♀️ Author

**Anika Tahsin** — [anika107](https://github.com/anika107)

---

⭐ Star this repo if you find it useful!
