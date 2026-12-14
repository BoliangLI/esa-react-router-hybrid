# ESA React Router Hybrid Rendering Template

Zero-config full-stack hybrid rendering reference template built with **React Router 8.5**, **React 19**, **Vite 8**, and **Tailwind CSS v4**, packaged directly by **`esa-pcg-cli`** without any `@alicloud-esa/*` runtime dependency.

## Routes

| Route | Mode | Mechanism |
| --- | --- | --- |
| `/` | SSG | `prerender: ['/', '/ssg']` in `react-router.config.ts` + quick `/api/time` probe |
| `/ssg` | SSG | Build-time prerendered HTML & `ssg.data` emitted into `.pcg/output/assets` |
| `/isr` | ISR | Header-driven ISR (`CDN-Cache-Control` + `Cache-Tag: isr-demo`) co-caching HTML & `/isr.data` + live cache headers inspector |
| `/ssr` | SSR | Per-request `loader` inspecting headers, `?name=` query reflection & `context.esa` |
| `/streaming` | Streaming | Deferred loader Promises rendered via `<Suspense>` + `<Await>` |
| `/api-demo` | API | Resource routes `GET /api/time` and `POST /api/echo` |
| `/actions` | Actions | React Router `loader` + `action` + `useFetcher` with `HttpOnly` `createCookie` persistence |

## Local Build & Preview

```bash
npm install
pcg build
pcg serve --port 3005
```
