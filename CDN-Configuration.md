# CDN caching is configured via two files:

**vite.config.ts** — `build.manualChunks` splits node_modules into named vendor chunks so browsers/CDN cache them independently of app code changes:
- `vendor-react`: react, react-dom, react-router, **scheduler** (critical — must be co-located with react-dom)
- `vendor-mui`: @mui/material, @mui/icons-material, @emotion, tss-react
- `vendor-apollo`: @apollo/client, graphql
- `vendor-auth`: @auth0/auth0-react
- `vendor-redux`: @reduxjs/toolkit, react-redux, redux
- `vendor-ai`: @google/genai
- `vendor`: everything else in node_modules

**vercel.json** — cache headers on top of the existing SPA rewrite rule:
- `/assets/(.*)` → `Cache-Control: public, max-age=31536000, immutable` (cache forever, hash guarantees freshness)
- `/(.*)` → `Cache-Control: public, max-age=0, must-revalidate` (index.html never cached)

**Why:** Large deps (MUI, Auth0, AI SDK) were bundling into a single 500kB+ chunk, triggering a Vite build warning. Splitting them lets CDN cache vendor code independently of app code.

**Lesson learned:** The first deploy caused a blank page with `TypeError: Cannot read properties of undefined (reading 'unstable_scheduleCallback')`. Root cause: `scheduler` (an internal dep of `react-dom`) landed in the generic `vendor` chunk instead of `vendor-react`, so it wasn't initialized when React tried to use it. Fix: add `id.includes('/scheduler/')` to the `vendor-react` condition.
