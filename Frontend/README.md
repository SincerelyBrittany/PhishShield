# 🛡️ PhishShield Frontend

This is the frontend for **PhishShield**, a cybersecurity awareness app built with **React**, **TypeScript**, and **Vite**. It connects to the Flask backend to power an interactive phishing quiz, a keyword dashboard, and an info hub.

---

## 🚀 Getting Started

### 1. Navigate to the frontend directory

```bash
cd Frontend
```

### 2. Install dependencies

```bash
npm install
```

### 3. Start the development server

```bash
npm run dev
```

The app will be available at **http://localhost:5173** (or the port shown in your terminal).

> Make sure the Flask backend is running at `http://127.0.0.1:5000` before using the app. See the [Backend README](../Backend/README.md) for setup instructions.

---

## 📁 Project Structure

```
Frontend/
├── src/
│   ├── App.jsx        # Root component and routing
│   ├── App.css        # Global styles
│   ├── main.tsx       # App entry point
│   └── assets/        # Static assets
├── index.html
├── package.json
└── vite.config.ts
```

---

## 🔧 Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the development server with hot reload |
| `npm run build` | Build for production |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

---

## 🌐 Features

- **Phishing Quiz** — Interactive questions simulating real phishing scenarios; shows missed red flags after submission
- **Keyword Dashboard** — Displays the most common phishing terms from real datasets, labeled "Common Threat" when frequency is high
- **Info Hub** — Best practices and links to official resources (FTC, CISA)
