# ThinkTogether – frontend

React 18 + Vite 7 + Tailwind CSS. Needs **Node.js 20.19+ (22 recommended)**.

```
npm install
npm run dev       # http://localhost:5173 (forwards /api to XAMPP, see .env.example)
npm run lint      # ESLint (React + hooks rules)
npm test          # unit tests with Node's built-in test runner
npm run build     # production build in dist/
```

`VITE_API_BASE_URL` is baked in at build time (Render sets it to `https://pncreators.in/tt` in `render.yaml`).
The `/setup` diagnostics page exists only in `npm run dev`.

See the project README and `docs/` for the full picture.
