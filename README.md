<div align="center">

# ∆ MathVault

### The student-built study vault for B.Sc Mathematics Honors, University of Delhi

**PYQs · Notes · Syllabus · Lecture references — every semester, one clean place.**

[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)](https://react.dev)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)](https://vite.dev)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![Framer Motion](https://img.shields.io/badge/Framer%20Motion-12-0055FF?logo=framer&logoColor=white)](https://www.framer.com/motion/)
[![Playwright](https://img.shields.io/badge/Tested%20with-Playwright-2EAD33?logo=playwright&logoColor=white)](https://playwright.dev)
[![Deploy](https://img.shields.io/badge/Deployed%20on-Vercel-000?logo=vercel&logoColor=white)](https://vercel.com)

[**Live site → xuzu.in**](https://www.xuzu.in/) · [Full documentation](./PROJECT_DOCS.md) · [Contact](#-contributing)

</div>

---

## ✨ What is MathVault?

Students of Rajdhani College (DU) used to hunt for old question papers across WhatsApp groups and random drives. **MathVault** puts everything in one fast, free, ad-free site:

| | Feature | What you get |
|---|---|---|
| 📝 | **Previous Year Questions** | Papers sorted by subject and year, one tap to open |
| 🗒️ | **Unit-wise Notes** | Downloadable notes for every unit of every core subject |
| 🎬 | **Lecture references** | Curated video links mapped to each unit |
| 📚 | **Syllabus** | Up-to-date syllabus per subject |
| ⭐ | **Reviews** | Students rate the vault and leave feedback |
| 💬 | **Community** | Direct links to the WhatsApp group and contact options |

## 🧭 How it works (in 30 seconds)

```
 Landing ──▶ Semester page ──▶ Subject page ──▶ Notes / Videos / PYQs / Syllabus
 (pick sem)   (pick subject)    (pick resource)        (opens in a new tab)
```

The site is a **React single-page app**. It holds no study material itself — all content and metadata come from a separate REST API (FastAPI). Each download first requests a short-lived access token, then fetches the resource link with it.

## 🛠️ Tech stack

- **React 19** + **React Router 7** — pages & routing
- **Vite 8** — dev server and build
- **Tailwind CSS 4** — styling
- **Framer Motion** — animations (loader, floating math symbols, transitions)
- **Axios** — API calls
- **Lucide React** — icons
- **React GA4** — anonymous usage analytics
- **Playwright** + **GitHub Actions** — end-to-end test scaffold and CI
- **Vercel** — hosting (SPA rewrites in `vercel.json`)

## 🚀 Getting started

**Prerequisites:** Node.js 18+ and npm.

```bash
# 1. Clone
git clone https://github.com/aryajidhruv/maths.git
cd maths

# 2. Install
npm install

# 3. Run the dev server
npm run dev
```

Open the URL Vite prints (normally <http://localhost:5173>).

### Scripts

| Command | Purpose |
|---|---|
| `npm run dev` | Start the dev server with hot reload |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | Run ESLint |
| `npx playwright test` | Run end-to-end tests |

## 🗂️ Project structure

```
maths/
├── index.html                 # HTML shell + SEO / social / JSON-LD metadata
├── vite.config.js             # Vite + React + Tailwind plugins
├── vercel.json                # SPA rewrite rule for deep links
├── playwright.config.js       # E2E test config (Chromium, Firefox, WebKit)
├── eslint.config.js           # Lint rules
├── .github/workflows/         # CI: runs Playwright on push / PR
├── public/                    # Static files (favicon, logo image)
├── tests/                     # Playwright tests
└── src/
    ├── main.jsx               # App entry: React + Router
    ├── App.jsx                # Route table + Google Analytics page views
    ├── ScrollToTop.jsx        # Scroll to top on every route change
    ├── config.js              # API base URL
    ├── index.css              # Imports Tailwind
    └── components/
        ├── LandingPage.jsx        # Home: hero, stats, features, semesters, reviews, team
        ├── SemesterPage.jsx       # Subjects of one semester + search
        ├── SubjectDetailsPage.jsx # Units, notes, videos, PYQs, syllabus
        ├── ReviewsPage.jsx        # Read and submit reviews
        ├── Motivation.jsx         # "Why we built this" story page
        └── Contact.jsx            # Pick a reason → get the right channel
```

> 📖 **Want every file explained in depth?** See **[PROJECT_DOCS.md](./PROJECT_DOCS.md)**.

## 🌐 Routes

| Path | Page |
|---|---|
| `/` | Landing page |
| `/semester/:semId` | Subjects for a semester |
| `/semester/:semId/subject/:subjectId` | Resources for a subject |
| `/reviews` | Reviews & feedback form |
| `/motivation` | Project story |
| `/contact` | Contact & contribution options |

## 🔌 Backend API

The API base URL lives in [`src/config.js`](./src/config.js). Endpoints used:

| Method | Endpoint | Used for |
|---|---|---|
| GET | `/metadata/maths?of=cores` | Semesters and their subjects |
| GET | `/metadata/maths?of=units&core_id=` | Units of a subject |
| GET | `/metadata/maths?of=pyqs&core_id=` | Years with available PYQs |
| POST | `/auth/init` | Get an access token before fetching a resource |
| GET | `/resource/maths/{core_id}/{type}` | Resource link (`notes`, `v_refs`, `pyqs`, `syllabus`) |
| GET | `/review/get-top?top=N` | Fetch reviews |
| POST | `/review/insert` | Submit a review |

## ☁️ Deployment

The project is deployed on **Vercel**. `vercel.json` rewrites every non-file path to `index.html` so deep links like `/semester/3` don't 404 on refresh. Build command: `npm run build`, output: `dist`.

## 🤝 Contributing

MathVault is a non-profit student initiative. You can help by:

- 🐛 Reporting a broken link or wrong file
- 📤 Sharing notes, PYQs, or playlists
- 💡 Suggesting features
- 👩‍💻 Joining the dev team (open a PR!)

Use the in-app **Contact** page or join the community from the site.

## 👥 Creators

| | Role |
|---|---|
| **Dhruv Arya** — [@aryajidhruv](https://github.com/aryajidhruv) | Frontend |
| **Aditya Balotra** — [@aditya7balotra](https://github.com/aditya7balotra) | Backend & API |

---

<div align="center">

Built with ❤️ by students, for students — Rajdhani College, University of Delhi.

</div>
