## What is CDN (Content Delivery Network)?

- CDN is a network of globally distributed servers.
- It delivers your static assets from the **nearest server** to the user -> reducing loading time.

## CDN Strategies in React 

1. Code-Split with Dynamic Imports - `React.lazy()` + `Suspense`

2. Manual Chunking - **Why:** Large deps (MUI, Auth0, AI SDK) were bundling into a single 500kB+ chunk, triggering a Vite build warning. Splitting them lets CDN cache vendor code independently of app code.

3. Build warning (npm run build) - "Some chunks are larger than 500 kB after minification" warning occurs because Vite flags any single JavaScript bundle that exceeds 500 KiB uncompressed"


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



### References
- https://vercel.com/docs/cdn

