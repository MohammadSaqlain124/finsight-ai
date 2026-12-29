# FinSight AI frontend

The React app for [FinSight AI](../README.md), built with Vite.

```bash
npm install
npm run dev
```

It opens on http://localhost:5173 and calls the backend at http://localhost:8000. For a deployed build, set `VITE_API_URL` to the backend's address.

| Folder | What is in it |
|---|---|
| `src/pages` | Login, Register, Upload and Dashboard |
| `src/components` | shared form and layout components, and the protected route |
| `src/context` | sign-in state |
| `src/lib` | API calls, token storage and number formatting |
