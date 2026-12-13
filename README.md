<p align="center">
  <img src="public/assets/heroBanner.png" alt="Restro restaurant landing page" />
</p>

<div align="center">
    <img src="https://img.shields.io/badge/-Vite-black?style=for-the-badge&logo=vite&logoColor=FFD62E" alt="Vite" />
    <img src="https://img.shields.io/badge/-React-black?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
    <img src="https://img.shields.io/badge/-Tailwind_CSS-black?style=for-the-badge&logo=tailwindcss&logoColor=38B2AC" alt="Tailwind CSS" />
    <img src="https://img.shields.io/badge/-JavaScript-black?style=for-the-badge&logo=javascript&logoColor=F7DF1E" alt="JavaScript" />
    <img src="https://img.shields.io/badge/-Vercel-black?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel" />
</div>

<p align="center">
  <img src="public/assets/logo.svg" alt="Restro Logo" width="220" />
</p>

# 🚀 Restro

Restro is a responsive restaurant landing page built with React and Vite. It showcases the restaurant, its signature dishes, guest testimonials, opening hours, and reservation information in a polished single-page experience.

---

## 📑 Table of Contents

- [✨ Features](#-features)
- [🛠️ Tech Stack](#️-tech-stack)
- [📁 Project Structure](#-project-structure)
- [⚡ Getting Started](#-getting-started)
- [📜 Scripts](#-scripts)
- [🚀 Deployment](#-deployment)

---

## ✨ Features

- Responsive navigation with a mobile menu
- Restaurant introduction and featured dish menu
- Animated page sections and smooth scrolling
- Restaurant features, guest testimonials, and FAQs
- Opening hours and a three-step reservation information section
- Static image assets served from `public/assets`
- Vercel rewrite configuration for the single-page app

---

## 🛠️ Tech Stack

- **React** – Component-based UI development
- **Vite** – Fast development server and production bundler
- **Tailwind CSS** – Utility-first styling
- **Motion** – UI animations
- **Lenis** – Smooth scrolling
- **Lucide React** – Interface icons
- **Vercel** – Deployment platform

---

## 📁 Project Structure

```text
restro/
├── public/
│   └── assets/           # Restaurant photos, dish images, icons, and logos
├── src/
│   ├── assets/           # Imported application assets
│   ├── components/       # Shared navigation, footer, and animation components
│   ├── data/             # Menu, testimonials, opening hours, and page content
│   ├── sections/         # Landing page sections
│   ├── App.jsx           # Page composition
│   ├── index.css         # Global styles and Tailwind theme
│   └── main.jsx          # React entry point
├── index.html
├── vercel.json           # Single-page app rewrite for Vercel
├── vite.config.js
└── package.json
```

---

## ⚡ Getting Started

### Prerequisites

- Node.js 20.19+ or 22.12+
- npm

### Installation

1. **Clone the repository:**

   ```bash
   git clone https://github.com/Abhishek-raj093/restro.git
   cd restro
   ```

2. **Install dependencies:**

   ```bash
   npm install
   ```

3. **Start the development server:**

   ```bash
   npm run dev
   ```

4. **Open the local app:**

   Visit [http://localhost:5173](http://localhost:5173), or the URL printed by Vite.

No environment variables are required for the current frontend.

---

## 📜 Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint across the project |

---

## 🚀 Deployment

The project includes a `vercel.json` rewrite that routes requests to the app entry point, supporting client-side navigation on Vercel.

- **Build command:** `npm run build`
- **Output directory:** `dist`

---

**Restro** – A polished restaurant landing page built with React and Vite.
