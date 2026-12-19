# MathVault — Project Documentation

A file-by-file guide: **what** each file does, **why** it is needed, and **how** it works. For a quick overview see [README.md](./README.md).

---

## 1. Project in one page

**MathVault** is a front-end-only React single-page application (SPA) that lets B.Sc Mathematics Honors students at Delhi University browse semesters → subjects → resources (notes, videos, PYQs, syllabus).

- The site stores **no study material**. A separate REST API (base URL in `src/config.js`) provides metadata and resource links.
- The browser never gets a resource link directly: it first asks `/auth/init` for a token, then calls `/resource/...` with `Authorization: Bearer <token>`, and finally opens the returned URL in a new tab.
- Pages share one visual language: near-black background (`#050505`), emerald accent, uppercase heavy type, floating math symbols, Framer Motion transitions.

### Data flow

```
LandingPage ──GET /metadata/maths?of=cores──▶ semester numbers (cached in localStorage)
     │ click "SEM 0N"
SemesterPage ─GET /metadata/maths?of=cores──▶ { semId: { coreId: subjectName } }
     │ click a subject  (navigate state carries subjectName)
SubjectDetailsPage
     ├─GET ?of=units&core_id=   ──▶ unit titles
     ├─GET ?of=pyqs&core_id=    ──▶ list of years
     └─ on click: POST /auth/init → GET /resource/maths/{id}/{type} → window.open(url)
```

### Routes (defined in `src/App.jsx`)

| Path | Component |
|---|---|
| `/` | `LandingPage` |
| `/motivation` | `Motivation` |
| `/contact` | `Contact` |
| `/reviews` | `ReviewsPage` |
| `/semester/:semId` | `SemesterPage` |
| `/semester/:semId/subject/:subjectId` | `SubjectDetailsPage` |

---

## 2. Root-level files

### `index.html`
- **What:** The single HTML page the browser loads. Contains an empty `<div id="root">` and loads `/src/main.jsx`.
- **Why:** Vite uses it as the entry point. It is also where SEO lives, since search engines and link previews read it before JavaScript runs.
- **How:** Defines the title, description, keywords, canonical URL (`https://www.xuzu.in/`), geo tags (Delhi, India), Open Graph and Twitter card tags (for link previews on WhatsApp/Twitter/etc.), the theme color, and two JSON-LD blocks (`WebSite` with a search action, `EducationalOrganization`) that help Google show rich results.

### `package.json` / `package-lock.json`
- **What:** Project manifest and the exact dependency tree.
- **Why:** Lets anyone reproduce the same install (`npm install`, or `npm ci` in CI).
- **How:** Scripts: `dev`, `build`, `lint`, `preview`. `"type": "module"` makes `.js` files ES modules. Runtime deps: React 19, React Router 7, Axios, Framer Motion, Lucide icons, React GA4, Tailwind 4 (+ its Vite plugin). Dev deps: Vite, the React plugin, ESLint (+ React plugins), Playwright, type packages.

### `vite.config.js`
- **What:** Vite build/dev configuration.
- **Why:** Vite needs to know how to compile JSX and process Tailwind.
- **How:** Registers `@vitejs/plugin-react` (JSX, fast refresh) and `@tailwindcss/vite` (Tailwind 4 compiler). `base: '/'` means the app is served from the domain root.

### `vercel.json`
- **What:** Hosting rewrite rule for Vercel.
- **Why:** In an SPA, `/semester/3` exists only in JavaScript. Without a rewrite, refreshing or sharing that URL would give a 404 from the server.
- **How:** The regex `/((?!assets/|.*\.).*)` matches any path that isn't under `assets/` and has no file extension, and serves `/index.html` for it; React Router then renders the right page. Real files (JS, images) are still served normally.

### `eslint.config.js`
- **What:** ESLint flat config.
- **Why:** Catches mistakes (unused variables, bad hook usage) before they reach production.
- **How:** Applies ESLint recommended rules + `react-hooks` + `react-refresh` (Vite) to all `.js/.jsx`, ignores `dist`, uses browser globals, and errors on unused variables except those starting with an uppercase letter or `_`.

### `playwright.config.js`
- **What:** Configuration for Playwright end-to-end tests.
- **Why:** Enables automated browser testing across engines.
- **How:** Looks for tests in `./tests`, runs them in parallel, retries twice and uses one worker on CI, writes an HTML report, and defines three projects: Chromium, Firefox, WebKit. No `webServer` or `baseURL` is configured yet.

### `.github/workflows/playwright.yml`
- **What:** GitHub Actions workflow.
- **Why:** Automatically runs tests on every push/PR to `main`/`master`.
- **How:** Checks out the code → sets up Node LTS → `npm ci` → installs Playwright browsers → `npx playwright test` → uploads `playwright-report/` as an artifact (kept 30 days).

### `.gitignore`
- **What:** Files Git should skip.
- **Why:** Keeps `node_modules`, build output (`dist`), logs, editor settings and Playwright reports out of the repo.

### `README.md`
- **What:** The public landing page of the repository (overview, setup, structure, API list).

---

## 3. `public/` — static assets

Served as-is from the site root.

| File | What / why |
|---|---|
| `image.jpeg` | The favicon referenced in `index.html` (`<link rel="icon" href="/image.jpeg">`). |
| `favicon.svg` | Leftover Vite-template icon; not referenced by `index.html`. |
| `icons.svg` | Leftover Vite-template sprite of social icons; not used by the app. |

> Note: `index.html` references `https://www.xuzu.in/og-image.jpg` for link previews, but no `og-image.jpg` exists in `public/`. Add one (1200×630) so previews show an image.

## 4. `tests/`

### `tests/example.spec.js`
- **What:** The default Playwright example (visits playwright.dev, checks the title and the "Get started" link).
- **Why:** It proves the test pipeline works.
- **How / caveat:** It tests an external site, **not MathVault**. Replace it with tests of your own routes (e.g. landing page loads, semester card navigates to `/semester/N`).

---

## 5. `src/` — application code

### `src/main.jsx`
- **What:** The JavaScript entry point.
- **Why:** Something must mount React into the DOM.
- **How:** `ReactDOM.createRoot(#root).render(...)` wraps `<App />` in `React.StrictMode` and `BrowserRouter` (history-based routing, giving clean URLs), and imports `index.css`.

### `src/App.jsx`
- **What:** The top-level component: route table + analytics.
- **Why:** Central place to define which URL shows which page.
- **How:**
  1. At module load, initialises Google Analytics 4 (`ReactGA.initialize("G-…")`).
  2. A `useEffect` on `useLocation()` sends a `pageview` event on every route change — necessary because an SPA never does a full page load, so GA would otherwise only see the first page.
  3. Renders `<ScrollToTop />` and the `<Routes>` listed above.

### `src/ScrollToTop.jsx`
- **What:** An invisible component (returns `null`).
- **Why:** React Router keeps the scroll position when navigating; opening a new page halfway down would feel broken.
- **How:** An effect keyed on `pathname` calls `window.scrollTo(0, 0)`. (Note: `LandingPage.jsx` defines its own, different, floating "scroll to top" *button* with the same name — they are unrelated.)

### `src/config.js`
- **What:** Exports `API_BASE_URL`, the backend root (`…/api/v1`).
- **Why:** One place to change when the backend moves; every page imports it instead of hard-coding URLs.

### `src/index.css`
- **What:** A single line, `@import "tailwindcss";`.
- **Why:** Activates Tailwind 4. All styling is done with utility classes in the JSX.

### `src/App.css`
- Empty template leftover. Safe to delete.

### `src/assets/`
- `hero.png`, `react.svg`, `vite.svg` — template leftovers, not imported anywhere. Safe to delete.

---

## 6. `src/components/` — pages

All pages repeat a few building blocks: `fadeInUp` / `staggerContainer` (Framer Motion variants for entrance animations), `FloatingMathParticles` (random math symbols drifting in the background; generated once with `useMemo` so they don't re-randomise on each render), and, on data-driven pages, a `VaultLoader` splash screen.

### `LandingPage.jsx` (home, ~690 lines)
- **What:** The marketing + navigation hub.
- **Why:** First impression and the entry to every semester.
- **How, section by section:**
  - **State & data:** On mount it fetches `?of=cores` and takes the object keys as semester numbers (sorted). They are cached in `localStorage` (`vault_semesters`) so repeat visitors see them instantly while a fresh fetch runs in the background; if the API fails and nothing is cached it falls back to `[1..6]`. It also fetches the top 3 reviews. The loader is held for at least 1 second (`Math.max(0, 1000 - elapsed)`) so it doesn't flash.
  - **`VaultLoader`:** Full-screen splash shown until `siteReady`.
  - **Navbar + mobile sidebar:** Desktop links (Motivation, Creators anchor, Reviews, Contact); a hamburger opens an animated side drawer on mobile.
  - **Hero:** Headline, "Explore Vaults" (anchor `#resources`) and "Join Community" (WhatsApp).
  - **`StatsBar` + `AnimatedCounter`:** Numbers count up once the section scrolls into view (`onViewportEnter`). The values are hard-coded marketing figures, not live data.
  - **`FeaturesSection`:** Four cards describing PYQs, notes, syllabus, lectures.
  - **`ReviewCTA`:** A fake input box; clicking anywhere navigates to `/reviews`, encouraging feedback with minimal friction.
  - **Vault Access:** One card per semester → `/semester/{n}`.
  - **`ReviewsSection`:** Shows 3 reviews (hidden if none/loading).
  - **Creators / Join the Collective / Footer:** Two profile cards that open GitHub (and fire a GA `github_click` event), a community CTA, and the footer.
  - **`ScrollToTop` button:** Appears after 600 px of scrolling.

### `SemesterPage.jsx`
- **What:** Lists the core subjects of one semester.
- **Why:** The middle step between choosing a semester and choosing a resource.
- **How:**
  - Reads `semId` from the URL (`useParams`).
  - Fetches `?of=cores`; the response looks like `{ "1": { "<coreId>": "<name>" } }`. It picks `response.data[semId]`.
  - Subject ids may arrive with a prefix (e.g. `h:12`); `id.replace(/\D/g,'')` keeps digits only so the next API call doesn't fail with a 422.
  - Names are capitalised; a search box filters them client-side (`useMemo`).
  - Clicking a card navigates to `/semester/:semId/subject/:id` and passes `subjectName` via router `state`, so the next page can show the title without another request.
  - Shows an error box if the semester is missing or the API fails, and an empty-state when the filter matches nothing. Same 1-second minimum loader as the landing page.

### `SubjectDetailsPage.jsx`
- **What:** The core page: every resource for one subject.
- **Why:** This is where students actually get what they came for.
- **How:**
  - Parses `subjectId` into a number (`cleanCoreId`); if invalid it renders "Invalid Subject ID" rather than a blank screen.
  - On load fetches **units** (`?of=units`, array or object → array) and **PYQ years** (`?of=pyqs`, sorted newest first).
  - **`handleResourceAccess(type, unit, year, mode)`** is the heart of the app:
    1. Sends a GA `resource_access` event (type, mode, subject, unit, year).
    2. Shows a full-screen "Authorizing" overlay.
    3. `POST /auth/init` (`discipline=maths`, `core_id`, `type`) to get a token.
    4. `GET /resource/maths/{core}/{type}` with `Authorization: Bearer …` and optional `unit`/`yr` query params. Videos use the type `v_refs`.
    5. Opens the returned `resource_url` in a new tab (for videos, the first link of the list). Alerts on a missing token, empty result or error.
  - UI: "Papers" (opens a year-picker modal) and "Syllabus" tiles, then one row per unit with **Download** (notes) and **Video** buttons.

### `ReviewsPage.jsx`
- **What:** Submit a review and read recent ones.
- **Why:** Social proof and feedback loop.
- **How:**
  - `GET /review/get-top?top=30`; response is `{ id: [name, institute, comment, rate] }`, so it uses `Object.values(...)` and reverses to show newest first.
  - Form fields: name, institute (max 50 chars each), star rating (hover preview), comment (5–1000 chars) with live counters.
  - `validateForm()` checks lengths client-side; `POST /review/insert` sends the data as **query parameters** (the API schema requires it, hence `null` body). On success it clears the form and refetches after 1 s; FastAPI validation errors (`detail[0].msg`) are shown if present.
  - Inline `<style>` provides a slim emerald scrollbar for the log panel.

### `Motivation.jsx`
- **What:** A long-form "why this exists" page.
- **Why:** Explains the mission (non-profit, student-built, always free) and invites participation.
- **How:** Static content using small helper components — `Rule` (divider), `StatBlock` (big number + label), `TierCard` (icon, title, description, CTA) — plus the shared animations. CTAs lead to `/contact`, `/`, or the WhatsApp community.

### `Contact.jsx`
- **What:** A guided contact page: pick your situation, get the right channel.
- **Why:** Routes reports, contributions and suggestions to where they're handled best, instead of one generic form.
- **How:**
  - `REASONS` lists six scenarios (broken resource, share resources, join team, outdated content, suggestion, review), each with an icon, urgency badge and a `channel`.
  - `URGENCY_STYLE` maps urgency labels to badge colours; `CHANNELS` maps `email` / `community` / `reviews` to a label and link (the `reviews` channel is internal, so it uses `navigate`).
  - `selected` state shows the matching channel panel. Additional static buttons (email via `mailto:`, WhatsApp, reviews) appear at the bottom.

---

## 7. Dependencies — why each one

| Package | Why |
|---|---|
| `react`, `react-dom` | UI library |
| `react-router-dom` | Client-side routing, `useParams`, `useNavigate`, route `state` |
| `axios` | HTTP client (query params, headers, error shape) |
| `framer-motion` | Entrance animations, loaders, particles, modals (`AnimatePresence`) |
| `lucide-react` | Icon set |
| `react-ga4` | Google Analytics 4 page views and events |
| `tailwindcss`, `@tailwindcss/vite` | Utility-first CSS |
| `vite`, `@vitejs/plugin-react` | Dev server & bundler |
| `eslint` + plugins, `globals` | Linting |
| `@playwright/test` | End-to-end tests |
| `@types/*` | Editor typings (project is plain JS) |

---

## 8. Known issues & suggested improvements

Found while reading the code:

1. **Landing page review cards read the wrong shape.** `ReviewsSection` uses `review.rating`, `review.text`, `review.name`, but the API returns arrays `[name, institute, comment, rate]` (as `ReviewsPage` correctly handles). The cards likely show an empty quote and "Anonymous". Fix by indexing `review[0..3]`.
2. **`tests/example.spec.js`** tests playwright.dev, not this app; CI therefore proves nothing about MathVault. Also needs `webServer` / `baseURL` in `playwright.config.js`.
3. **Missing `public/og-image.jpg`**, which `index.html` references for social previews.
4. **GA label typo:** both creator cards log `person: "Dhrub Arya"`; the second should be Aditya Balotra.
5. **`Contact.jsx` `CHANNELS.email.href`** is a bare address without `mailto:`; the email shown in `sub` looks truncated.
6. **Stats on the landing page are hard-coded** (and say 8 semesters while the app lists what the API returns).
7. **Tailwind typo:** `shadow-[0_0_40_rgba(...)]` on the hero button is missing `px` and has no effect.
8. **Unused files:** `src/App.css`, `src/assets/*`, `public/favicon.svg`, `public/icons.svg`; unused imports (e.g. `Loader2` in `SemesterPage`, `ChevronRight`, `Sparkles` in `SubjectDetailsPage`) — `npm run lint` will flag some.
9. **Duplicated code:** animation variants, `FloatingMathParticles` and `VaultLoader` are copy-pasted across pages; extract into a shared `components/common/` folder.
10. **Alerts for errors** (`alert(...)`) could become inline toasts, and the typo "Resoure" in `SubjectDetailsPage` should be corrected.
