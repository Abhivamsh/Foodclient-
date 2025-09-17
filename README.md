# 🍽️ Food Recipe Finder — Full Stack Project

An end-to-end recipe discovery platform built with a **React frontend** and a **Node.js/Express backend**, integrating with **TheMealDB API** and **Gemini API** to provide an enhanced user experience.

---

## 📌 Executive Summary

The **Food Recipe Finder** application enables users to **search, filter, and explore recipes** with modern UI/UX and advanced backend support. Unlike standard APIs (e.g., free tier of **TheMealDB**), our system introduces **multi-ingredient search, reliable content links, and a superior user interface**, making it a significant improvement over existing solutions.

---

## 🏗️ Project Structure

```
client/     → React frontend (UI/UX, user interaction)
server/     → Node.js/Express backend (API logic, integrations)
services/   → External API integrations (MealDB, Gemini)
```

* **Client:** React + TailwindCSS for responsive, modern UI.
* **Server:** Node.js/Express with modular services.
* **Integrations:** TheMealDB + Gemini APIs.

---

---

## ✨ Features

### Frontend (React)

* Responsive, mobile-friendly design.
* Multi-ingredient recipe search.
* Favorites management.
* Curated YouTube and recipe sources.
* Modular components for scalability.
* Axios-based API integration.

### Backend (Node.js/Express)

* RESTful API server.
* Custom multi-ingredient recipe search logic.
* Integrations with TheMealDB and Gemini APIs.
* `.env` configuration for API keys.
* CORS-enabled endpoints.

---

## ⚙️ Setup & Installation

### 1. Clone the Repository

```bash
git clone <repo-url>
cd <repo-folder>
```

### 2. Install Dependencies

```bash
# Frontend
cd client
npm install

# Backend
cd ../server
npm install
```

### 3. Environment Variables (`server/.env`)

```env
GEMINI_API_KEY=your_gemini_api_key
MEALDB_API_KEY=your_mealdb_api_key
PORT=5000
```

### 4. Run the Application

```bash
# Backend
cd server
npm start  # or nodemon server.js

# Frontend
cd client
npm start
```

---

## 📡 API Endpoints

* `GET /api/health` → Server health check
* `GET /api/test` → Test endpoint
* `GET /api/recipes?ingredients=chicken,rice` → Multi-ingredient recipe search
* `GET /api/gemini/...` → Gemini API integration
* `GET /api/mealdb/...` → MealDB API integration

---


---

## 🚀 Key Differentiators

### 🔎 Multi-Ingredient Search

* **MealDB (Free):** Single-ingredient only (multi-ingredient requires premium).
* **Our App:** Search with **multiple ingredients simultaneously**.

### 🎥 Verified Links & Sources

* **MealDB:** Often unclear or unreliable links.
* **Our App:** **Direct YouTube links** and **original recipe sources**.

### 🎨 Superior UI/UX

* **MealDB:** Outdated and less user-friendly.
* **Our App:** **Modern, clean, and responsive UI** powered by React + Tailwind.

---
## 📊 Advantages at a Glance

| Feature                 | MealDB (Free)      | Our App                 |
| ----------------------- | ------------------ | ----------------------- |
| Multi-ingredient search | ❌ Premium-only     | ✅ Available             |
| YouTube links           | ❌ Poor / unclear   | ✅ Curated, direct       |
| Source links            | ❌ Often unreliable | ✅ Original sources      |
| UI/UX                   | ❌ Outdated         | ✅ Modern, responsive    |
| Extensibility           | Limited            | ✅ Gemini + custom logic |

---

## 📜 License

Licensed under the **MIT License**.

---

## 🙌 Acknowledgments

* [TheMealDB API](https://www.themealdb.com/)
* [Gemini API](https://ai.google.dev/)
* [React](https://reactjs.org/)
* [Express](https://expressjs.com/)
