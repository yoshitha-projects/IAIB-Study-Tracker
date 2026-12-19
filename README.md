# 📚 StudySprint — Smart Study Planner

> **IAIB 2026 Screening Project**  
> A lightweight, browser-based smart study planner that turns daily study logs into clear visual feedback, actionable revision alerts, and focused study habits — with zero sign-up required.

![Platform](https://img.shields.io/badge/Platform-Web%20(Desktop%20%26%20Mobile)-22a85a?style=flat-square)
![Storage](https://img.shields.io/badge/Storage-Browser%20localStorage-3b82f6?style=flat-square)
![Auth](https://img.shields.io/badge/Login-None%20Required-10b981?style=flat-square)

---

## 🔗 Project Links

- **Live App:** [https://yoshitha-projects.github.io/IAIB-Study-Tracker/](https://yoshitha-projects.github.io/IAIB-Study-Tracker/)
- **GitHub Repository:** [https://github.com/yoshitha-projects/IAIB-Study-Tracker](https://github.com/yoshitha-projects/IAIB-Study-Tracker)
- **Explanation Video (2–3 min):** `[Add your Unlisted YouTube or Google Drive link here]`

---

## 🎯 Problem Statement

Students often struggle to see where their study time actually goes, which subjects are being neglected, and which topics need more revision before exams. **StudySprint** solves this by transforming simple daily study logs into an interactive dashboard, smart revision alerts, and a complete personal study workspace.

---

## ✨ Core Features (IAIB 2026 Requirements)

StudySprint implements all six mandatory features, tested for both **laptop and mobile** screens:

| Requirement | Feature | How It Works in StudySprint |
| :--- | :--- | :--- |
| **F1** | **Add an Entry** | Log study sessions with **Date**, **Subject** (autocomplete + custom subjects), **Minutes studied**, and **Confidence (1–5)**. Strict validation rejects blank fields, future/impossible dates, non-positive or `> 1440` minute values, and invalid ratings. |
| **F2** | **Saved History** | Displays all logged sessions newest first. All data is persisted automatically in browser `localStorage` — no account or backend server needed. |
| **F3** | **Edit & Delete** | Edit any session via a quick modal or delete it in one click, with **Undo / Redo** support. Dashboard totals, charts, streaks, and alerts update immediately. |
| **F4** | **Filter & Search** | Search records by subject name, filter by subject dropdown, or narrow down by a custom **From / To** date range. |
| **F5** | **Goal & Dashboard** | Set a custom weekly study-hours target (default `10h/week`). View **Total study hours (last 7 days)**, **Study Time by Subject** bar chart, **Priority (weakest) subject** by lowest average confidence, and a **Weekly Goal Progress** bar with streak tracking. |
| **F6** | **Smart Alerts** | Dynamic alerts that recalculate automatically as sessions change — including date-based inactivity reminders (e.g., *"You haven't studied Science for 3 days. Time to revise it!"*), weekly target shortfall alerts, and low-confidence revision prompts. |

---

## 🚀 Bonus Features

- **📊 Performance Analysis:** Deep-dive analytics featuring a 7-day daily bar chart, 4-week comparison, Subject Ranking, Confidence Overview, tailored Recommendations, Subject Distribution donut chart, 14-day trend line, and Weekday Performance breakdown.
- **⏱️ Focus Timer:** Customizable study and break intervals (Pomodoro-style) with cycle tracking, a gentle Web Audio completion chime, motivational quotes, and one-click **+ Log session** pre-fill.
- **🗓️ Planner & Tasks:** Interactive monthly Study Calendar (highlighting Studied days, Tests, and Plans), a Task Manager with Undo/Redo, Upcoming Assessments tracker, and Upcoming Schedule view.
- **📝 Study Notes:** Capture key concepts, formulas, and reminders with **Pin/Unpin**, keyword search, and date filtering.
- **✨ Study Assistant (AI Study Coach):** Floating assistant that reads your live dashboard stats to answer progress, goal, and revision questions. Includes a built-in math expression evaluator and offline school-subject knowledge base, plus optional client-side Gemini API support (users can enter their own key locally in Settings — no API keys are stored in this repository).
- **🌿 Botanical Themes & Accessibility:** Choose from 5 palettes (**Leaf**, **Lavender**, **Cherry Blossom**, **Sunflower**, **Bluebell**) with matching ambient petals, Light/Dark mode, and an adjustable font-size slider (`13px–20px`).
- **💾 Sample Data & Reset:** One-click **Load sample data** (fictional data for quick testing) and **Erase everything** controls in Settings.

---

## 📸 Screenshots

> *Replace the placeholders below with screenshots of your app on desktop and mobile.*

| Home Hub & Smart Alerts | Performance Dashboard |
| :---: | :---: |
| ![Home Hub](screenshots/home.png) | ![Dashboard](screenshots/dashboard.png) |

| Performance Analysis | Focus Timer & Planner |
| :---: | :---: |
| ![Analysis](screenshots/analysis.png) | ![Planner](screenshots/planner.png) |

---

## 🛠️ Tech Stack, Libraries & Tools Used

### Libraries & Web Technologies
- **HTML5, CSS3 & Vanilla JavaScript (ES6+)** — Single-file architecture (`StudySprint.html`) with zero build step.
- **[Tailwind CSS](https://tailwindcss.com/)** (via CDN) — Responsive layout, mobile-first grid, and dark mode utilities.
- **[Google Fonts](https://fonts.google.com/)** — `Plus Jakarta Sans` (UI typography) and `JetBrains Mono` (timers & metrics).
- **Web Audio API** — Synthesized chime when a Focus Timer cycle completes.
- **Browser `localStorage` API** — Client-side persistence for sessions, preferences, tasks, assessments, plans, and notes.
- **Gemini API (Optional, Client-Side)** — Optional live AI tutoring if a user supplies their own API key in Settings.

### AI Tools & Builders Used
- **Google Gemini** — Used for brainstorming, UI/UX refinement, code assistance, and documentation drafting.

---

## 💻 Running Locally

Because StudySprint is a self-contained single-file web app, no installation or server setup is required:

1. Clone or download this repository:
   ```bash
   git clone https://github.com/yoshitha-projects/IAIB-Study-Tracker.git
   ```
2. Open `StudySprint.html` directly in any modern browser (Chrome, Edge, Safari, Firefox).
3. *(Optional)* Open **Settings & Preferences** and click **Load sample data** to explore the dashboard and charts right away.

---

## 🔒 Privacy & Data

- All study logs, tasks, notes, and preferences are stored **only in your browser's `localStorage`**.
- No personal data is sent to any external server unless you explicitly provide your own Gemini API key in Settings.
- Sample data provided in the app is completely fictional.

---

## 📄 License

This project was created for the **IAIB 2026 Screening Round**. Feel free to use and adapt it for educational purposes.
