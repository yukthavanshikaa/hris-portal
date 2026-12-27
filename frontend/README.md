# HRIS Portal — Frontend

React 19 + Vite single-page application for the
[HRIS Portal](../README.md), a role-based Human Resource Information System
with Employee, HR, and Admin portals.

## Stack

- React 19, Vite, React Router 7 (nested layouts, protected routes)
- Axios with credentials and JWT handling (`src/config.js`)
- Custom modular CSS

## Local development

```bash
npm install
npm run dev
```

Open http://localhost:5173. The backend API must be running separately
(see the root README); by default the frontend calls
`http://localhost:5001`.

To point at a different backend, copy `.env.example` to `.env.local` and set:

```env
VITE_API_URL=http://localhost:5001
```

## Scripts

- `npm run dev` — Vite development server
- `npm run build` — production build to `dist/`
- `npm run preview` — preview the production build
- `npm run lint` — ESLint
- `npm start` — serve the production build (`serve -s dist -l $PORT`)

## Structure

- `src/App.jsx` — routing, layout wrappers, route guards (19 named routes + catch-all)
- `src/config.js` — API base URL and Axios interceptors
- `src/components/` — employee/HR layouts, sidebars, `ProtectedRoute`
- `src/pages/` — Login, employee pages (Dashboard, Attendance, Leave,
  Payroll, Documents, Organization, Assistant) and HR pages (HRDashboard,
  HREmployees, HRAttendance, HRLeaveApproval, HRDocuments, HRPayroll)

See the [root README](../README.md) for features, roles, security notes,
deployment status, and full setup instructions.
