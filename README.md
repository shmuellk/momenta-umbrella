# 🌟 MOMENTA – Full-Stack Social Networking Platform

> **End-to-end social networking app** showcasing scalable backend architecture and polished mobile UX.  
> Built with ❤️ using **React Native**, **Node.js**, **MongoDB**, and **Socket.io**.

---

## 📂 Repositories (Submodules)

- **📱 Client (React Native):** [`/client`](./client)  
  🔗 Source: [https://github.com/shmuellk/Momenta](https://github.com/shmuellk/Momenta)  
  ✨ Features:

  - Secure authentication & user profiles
  - Media-rich posts (images, videos, voice messages)
  - Likes, comments, and **real-time chat** (private/group/anonymous with reveal)
  - Notifications, search, and pagination
  - Modern, responsive UI

- **🖥 Server (Node.js + Express + MongoDB):** [`/server`](./server)  
  🔗 Source: [https://github.com/shmuellk/momenta_server](https://github.com/shmuellk/momenta_server)  
  ✨ Features:
  - REST API (JWT)
  - Real-time messaging with **Socket.io**
  - Secure file handling (Multer)
  - Presence tracking & message history
  - Production-grade error handling

---

## 🛠 Tech Highlights

- **Mobile:** React Native, Redux Toolkit, Socket.io-client
- **Backend:** Node.js, Express, MongoDB, Socket.io, Multer, JWT
- **Ops:** Linux, Nginx, PM2

---

## 🚀 Quick Start

> **Clone with submodules:**

```bash
git clone --recursive https://github.com/shmuellk/momenta-umbrella.git
# or, if already cloned without --recursive:
git submodule update --init --recursive
```

📱 Client Setup
cd client
npm i

# Android:

npm run android # or: npx react-native run-android

# iOS (on macOS):

npm run ios # or: npx react-native run-ios

🖥 Server Setup
cd ../server
npm i
cp .env.example .env # set DB connection, JWT secret, etc.
npm run dev # or: npm start

## 📸 Screenshots

### 📰 Home Feed

![Intro](assets/home-feed.jpg)

### 💬 Chat Screen

![Chat Screen](assets/chat-screen.jpg)

### ✏️ Post Composer

![Post Composer](assets/post-composer.jpg)

### 📝 Sign Up Screen

![Sign Up Screen](assets/signup-screen.jpg)
