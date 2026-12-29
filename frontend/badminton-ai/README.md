# Shuttleye frontend

React 19 + TypeScript + Vite SPA (Tailwind v4, Radix UI, React Router 7, Firebase Auth + Firestore).

See the [root README](../../README.md) for architecture and setup, and [`data-flow.md`](../../data-flow.md) for the payload contracts.

```bash
npm install
npm run dev     # http://localhost:5173
npm run lint
npm run build   # tsc -b && vite build
```

Env vars (`.env.local`): `VITE_FIREBASE_API_KEY`, `VITE_FIREBASE_AUTH_DOMAIN`, `VITE_FIREBASE_PROJECT_ID`, `VITE_FIREBASE_STORAGE_BUCKET`, `VITE_FIREBASE_MESSAGING_SENDER_ID`, `VITE_FIREBASE_APP_ID`.
