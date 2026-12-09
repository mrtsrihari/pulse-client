# PulseWorks AI — Client (React front-end)

The front-end of PulseWorks AI: a React 18 single-page app built with Vite.
It talks to the PulseWorks AI REST API to sign users in, manage tasks and attachments, and show the admin panel.

> **Live app:** `https://<your-client-url>`
> **API it uses:** `https://<your-server-url>/api/v1` (see the server README)

---

## Features

| Screen | Route | What it does |
|---|---|---|
| SCR-01 Login | `/login` | Email/password login with inline validation and an "Invalid email or password" banner |
| Signup | `/signup` | Create an account (password ≥ 8 chars, confirm password) |
| SCR-03 Tasks dashboard | `/tasks` | Task cards, All / To do / Doing / Done filter tabs, activity feed, navbar search |
| SCR-04 New Task | modal on `/tasks` | Title (3–120 chars), description, status, priority, due date (dd-mm-yyyy) |
| SCR-05 Task detail | `/tasks/:id` | Edit/delete, change status, drag-and-drop PNG/JPG uploads (≤ 5 MB), AI summary, "Ask your documents" |
| Analytics | `/analytics` | Totals, completion rate, overdue count, charts by status and priority |
| Settings | `/settings` | Profile and logout |
| Admin | `/admin` | **Admins only:** paginated list of all users |

**Route protection:** if you open a protected page while logged out, `ProtectedRoute` sends you to `/login` and returns you to that page after login. The Admin link and the `/admin` page are shown only to users with the `admin` role. The server also returns 403 to everyone else.

---

## Tech stack

React 18 · Vite 5 · React Router 6 · Axios · plain CSS (no UI library)

## Folder structure

```
client/
├── public/
│   └── _redirects        SPA rewrite rule for Netlify
├── src/
│   ├── components/       Button, Badge, Modal, Spinner, SystemBanner, Navbar, Sidebar,
│   │                     TaskCard, TaskFormModal, ActivityFeed, AttachmentManager
│   ├── context/          AuthContext.jsx: logged-in user, login(), signup(), logout()
│   ├── layouts/          PublicLayout (login/signup), AppLayout (banner + navbar + sidebar)
│   ├── routes/           AppRoutes, ProtectedRoute, PublicOnlyRoute
│   ├── pages/            Login, Signup, TasksDashboard, TaskDetail, Analytics, Settings, Admin, NotFound
│   ├── services/         api.js (axios instance), authService, taskService, adminService
│   ├── utils/            format.js: date, size and label helpers
│   ├── styles.css
│   └── index.jsx         App entry point
├── index.html
├── vite.config.js        Dev server + /api proxy to localhost:5000
└── vercel.json           SPA rewrite rule for Vercel
```

---

## Environment variables

Vite only exposes variables that start with **`VITE_`**. They are baked in at **build time**, so you must **redeploy** after changing one.

| Variable | Example | What it does |
|---|---|---|
| `VITE_API_URL` | `https://pulseworks-api.onrender.com/api/v1` | Full URL of the deployed API, **ending in `/api/v1`**. Leave it unset locally; Vite then forwards `/api` to `localhost:5000`. |

---

## Run locally

Start the server first (see the server README), then:

```bash
cd client
npm install
npm run dev        # http://localhost:5173
```

| Script | What it does |
|---|---|
| `npm run dev` | Dev server with hot reload |
| `npm run build` | Production build into `dist/` |
| `npm run preview` | Serve the built `dist/` locally to test it |

---

## Deployment

### Vercel
1. **New Project** → import the repo → set **Root Directory** to `client`.
2. Framework preset: **Vite**. Build command: `npm run build`. Output directory: `dist`.
3. Add the environment variable `VITE_API_URL=https://<your-server-url>/api/v1`.
4. Deploy. `vercel.json` already sends every route to `index.html`, so refreshing `/tasks/123` works.

### Netlify
1. **Add new site** → import the repo. Base directory: `client`. Build command: `npm run build`. Publish directory: `client/dist`.
2. Add `VITE_API_URL` under *Site configuration → Environment variables*.
3. Deploy. `public/_redirects` handles page refreshes on inner routes.

### After deploying, connect it to the server
On the **server's** host, set `CLIENT_URL` to this site's URL (e.g. `https://pulseworks.vercel.app`) and `COOKIE_SAMESITE=none`, then redeploy the server. Without this, the browser blocks the requests (CORS) or doesn't keep you logged in.

---

## How login works (for the viva)

1. `LoginPage` calls `AuthContext.login()`, which calls `POST /auth/login`.
2. The server replies with the user and sets an **HTTP-only cookie** holding the JWT. JavaScript can't read this cookie, so the token is never stored in `localStorage`.
3. Axios is created with `withCredentials: true`, so that cookie goes with every API request.
4. On page load, `AuthContext` calls `GET /auth/me` to restore the session.
5. If any request returns `401`, the user is cleared and `ProtectedRoute` redirects to `/login`.
6. Logout calls `POST /auth/logout` (the server clears the cookie) and resets the user in context.

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| **404 when refreshing** a page like `/tasks` | The SPA rewrite is missing. Check that `vercel.json` / `_redirects` were deployed. |
| Requests go to `/api/v1/...` on the client's own domain and fail | `VITE_API_URL` wasn't set at build time. Add it and **redeploy**. |
| **CORS error** in the console | The server's `CLIENT_URL` doesn't match this site's URL. |
| Login works, then you're bounced back to Login | Set the server's `COOKIE_SAMESITE=none`. Safari and incognito windows block cross-site cookies, so test in normal Chrome. |
| Attachment links return 404 after a while | The free server's disk was reset (see the server README). |
