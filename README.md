<img src="https://cdn.jsdelivr.net/gh/ramach05/ramach05@main/images/header.gif" alt="header gif" width="100%" />

<div align="center">

### <img src="https://cdn.jsdelivr.net/gh/ramach05/ramach05@main/images/hi-gif.gif" alt="hi" width="20" height="20" /> Welcome to my page!

**Roman Kovalenko**  
**Senior Fullstack Developer (TypeScript, React / Vue / Angular, Node.js)** · 5+ years in product development

*Moscow, Russia*

</div>

<br>

## About me

Senior fullstack developer, 5+ years in product teams: fintech, e-commerce, enterprise. I build frontends that hold up in production: typed end to end, covered by tests, quick on a cheap phone. Behind them sit the APIs: NestJS and Fastify, PostgreSQL with Prisma/Drizzle, Redis queues, WebSockets, JWT auth.

Most of my week goes into architecture and performance: micro-frontends on Module Federation / Native Federation, Feature-Sliced Design, Nx and Turborepo monorepos, Web Vitals and bundle budgets. I review code, mentor juniors, and have worked in product teams up to 60 people.

The showcase page runs eight of those demos in the browser, in English and Russian: [ramach05.github.io](https://ramach05.github.io/) and [/ru/](https://ramach05.github.io/ru/).

<br>

## Featured projects

### [3D WEB Racing Platform](https://github.com/ramach05/3D-WEB-Racing-Platform)

<a href="https://cdn.jsdelivr.net/gh/ramach05/ramach05@main/images/project-racing.jpg"><img src="https://cdn.jsdelivr.net/gh/ramach05/ramach05@main/images/project-racing.jpg" alt="3D racing in the browser: a time trial on Coastal Oval, a rainy lap and the track leaderboard" width="320" /></a>

Browser time-trial 3D racer: **React 19 + React Three Fiber + Rapier (WASM)** physics on the front, **NestJS 11 + Prisma 7** on the back. pnpm monorepo, Feature-Sliced Design, steady ~60 fps.

- 3 tracks with distinct weather and procedural graphics, 5-car garage
- Audio 100% synthesized at runtime (Web Audio API), zero audio files
- Rotating httpOnly refresh tokens with theft detection
- 572 unit/integration tests + 5 Playwright flows, CI-gated

[![CI](https://img.shields.io/github/actions/workflow/status/ramach05/3D-WEB-Racing-Platform/ci.yml?branch=main&label=CI&style=flat)](https://github.com/ramach05/3D-WEB-Racing-Platform/actions/workflows/ci.yml)
[![Tests](https://img.shields.io/badge/tests-572%20Vitest%20%2B%205%20Playwright-391468?style=flat)](https://github.com/ramach05/3D-WEB-Racing-Platform#testing)
[![License: MIT](https://img.shields.io/badge/License-MIT-391468?style=flat)](https://github.com/ramach05/3D-WEB-Racing-Platform/blob/main/LICENSE)

<br>

### [Finance Dashboard](https://github.com/ramach05/finance-dashboard)

<a href="https://cdn.jsdelivr.net/gh/ramach05/ramach05@main/images/project-finance-2026.jpg"><img src="https://cdn.jsdelivr.net/gh/ramach05/ramach05@main/images/project-finance-2026.jpg" alt="Finance dashboard: overview with charts and the markets page with live currency rates" width="320" /></a>

Angular work: an **Nx** monorepo with a shell and two independently deployed micro-frontends on **Native Federation**, a zoneless signals-only UI, six hand-written chart widgets, a live markets page and a **NestJS + Prisma** API.

- Three Angular apps: standalone components, signals + SignalStore, no NgRx observables, no Zone.js
- Runtime module federation with prefetched routes: the first page after login opens in about 0.1 s
- Markets page with CBR rates, CoinGecko candles, a correlation heatmap and an offline snapshot
- Money as integer minor units from Postgres to the table row; typed OpenAPI client generated in CI
- 125 Vitest + 20 Playwright tests; the pipeline fails on any OpenAPI contract drift

[![CI](https://img.shields.io/github/actions/workflow/status/ramach05/finance-dashboard/ci.yml?branch=main&label=CI&style=flat)](https://github.com/ramach05/finance-dashboard/actions/workflows/ci.yml)
[![Tests](https://img.shields.io/badge/tests-125%20Vitest%20%2B%2020%20Playwright-391468?style=flat)](https://github.com/ramach05/finance-dashboard#testing)
[![License: MIT](https://img.shields.io/badge/License-MIT-391468?style=flat)](https://github.com/ramach05/finance-dashboard/blob/main/LICENSE)

<br>

### [IT Service Desk](https://github.com/ramach05/service-desk)

<a href="https://cdn.jsdelivr.net/gh/ramach05/ramach05@main/images/project-service-desk.jpg"><img src="https://cdn.jsdelivr.net/gh/ramach05/ramach05@main/images/project-service-desk.jpg" alt="Service desk: ticket queue with filters, and the agent dashboard with SLA metrics" width="320" /></a>

Help-desk portal on **Vue 3 + Nuxt 4** with a **NestJS 12 API** over **PostgreSQL + Prisma**: role-based access carried from the API guards into the UI, a computed SLA engine and realtime ticket lists. pnpm + Turborepo monorepo, Pinia session store, TanStack Vue Query, typed client generated from the OpenAPI spec.

- Role-based access (requester / agent / admin) mirrored from the API guards to the UI
- Computed SLA engine with BullMQ breach scans and socket.io realtime ticket lists
- EN/RU i18n, server-side pagination, filtering and full-text search
- 82 Vitest + 5 Playwright tests, CI-gated against real Postgres and Redis

[![CI](https://img.shields.io/github/actions/workflow/status/ramach05/service-desk/ci.yml?branch=main&label=CI&style=flat)](https://github.com/ramach05/service-desk/actions/workflows/ci.yml)
[![Tests](https://img.shields.io/badge/tests-82%20Vitest%20%2B%205%20Playwright-391468?style=flat)](https://github.com/ramach05/service-desk#testing)
[![License: MIT](https://img.shields.io/badge/License-MIT-391468?style=flat)](https://github.com/ramach05/service-desk/blob/main/LICENSE)

<br>

### [Beautiful TodoApp](https://github.com/ramach05/Beautiful-todoApp)

<a href="https://cdn.jsdelivr.net/gh/ramach05/ramach05@main/images/project-todo.jpg"><img src="https://cdn.jsdelivr.net/gh/ramach05/ramach05@main/images/project-todo.jpg" alt="Beautiful TodoApp: the todo list and the statistics tab" width="320" /></a>

**React 19 + Vite** SPA on Feature-Sliced Design, **Fastify 5 + oRPC + better-auth + Drizzle/PostgreSQL** on the back. pnpm + Turborepo monorepo, one zod contract for the client, the server and the generated OpenAPI.

- End-to-end type safety from Postgres rows to button props, no codegen
- httpOnly session auth with rate limiting and a written threat model
- EN/RU i18n on the user profile, drag-and-drop ordering, URL filter state
- 57 Vitest + 13 Playwright tests, coverage ratchets, nightly mutation runs, Lighthouse CI budgets

[![CI](https://img.shields.io/github/actions/workflow/status/ramach05/Beautiful-todoApp/ci.yml?branch=main&label=CI&style=flat)](https://github.com/ramach05/Beautiful-todoApp/actions/workflows/ci.yml)
[![Tests](https://img.shields.io/badge/tests-57%20Vitest%20%2B%2013%20Playwright-391468?style=flat)](https://github.com/ramach05/Beautiful-todoApp#testing)
[![License: MIT](https://img.shields.io/badge/License-MIT-391468?style=flat)](https://github.com/ramach05/Beautiful-todoApp/blob/main/LICENSE)

<br>

## More projects

### [Buyer Cabinet](https://github.com/ramach05/buyer-cabinet)

<a href="https://cdn.jsdelivr.net/gh/ramach05/ramach05@main/images/v2/project-buyer.jpg"><img src="https://cdn.jsdelivr.net/gh/ramach05/ramach05@main/images/v2/project-buyer.jpg" alt="Buyer cabinet with the offer ready and the clarification branch: processing stages, per-line supplier matches and the invoice total" width="320" /></a>

B2B buyer portal on **Vue 3 + strict TypeScript**: processing stages decoupled from payment, per-line supplier matches, a preliminary total and an invoice PDF. Eight demo states switch by link.

- Five processing stages plus two branches, payment on its own axis: the buyer never confuses "where is the order" with "is the invoice paid"
- A line still being sourced shows a dash and a "not in the invoice" note instead of a free price
- Money as integer minor units, a zod schema over the demo JSON, Docker build alongside the static one
- 44 Vitest + 19 Playwright tests, CI-gated

<br>

### [withdraw-page](https://github.com/ramach05/withdraw-page)

<a href="https://cdn.jsdelivr.net/gh/ramach05/ramach05@main/images/v2/project-withdraw.jpg"><img src="https://cdn.jsdelivr.net/gh/ramach05/ramach05@main/images/v2/project-withdraw.jpg" alt="Withdrawal form: empty fields with validation errors, and a filled form with a simulated server error" width="320" /></a>

Money-withdrawal form on Next.js 16 + Zustand: idempotent submit, retry policy, request cancellation; 13 Vitest + 1 Playwright test, CI-gated.

<br>

### [product-catalog](https://github.com/ramach05/product-catalog)

<a href="https://cdn.jsdelivr.net/gh/ramach05/ramach05@main/images/v2/project-catalog-2026.jpg"><img src="https://cdn.jsdelivr.net/gh/ramach05/ramach05@main/images/v2/project-catalog-2026.jpg" alt="Product catalog: sortable table with search and pagination, and the add-product modal" width="320" /></a>

Authenticated products table on React 18 + Vite + Zustand: server-side search, sort and pagination, CSS Modules.

<br>

### [fitness-tariffs](https://github.com/ramach05/fitness-tariffs)

<a href="https://cdn.jsdelivr.net/gh/ramach05/ramach05@main/images/v2/project-fitness.jpg"><img src="https://cdn.jsdelivr.net/gh/ramach05/ramach05@main/images/v2/project-fitness.jpg" alt="Gym pricing landing: plan cards with discounts and the promo timer running, running out and expired" width="320" /></a>

Gym membership landing on Next.js 15 + Tailwind: live promo countdown, pricing plans from a runtime API.

<br>

- **[movies-explorer](https://github.com/ramach05/movies-explorer-frontend)** + [backend](https://github.com/ramach05/movies-explorer-api) — movie search app with a personal collection: React frontend, Express/MongoDB API with JWT auth.

Early learning projects (2021: layout, first React and Node) are archived and kept for reference.

<br>

## Live demos

Every demo below runs in the browser without installation. Each one is a static build that mocks its API in the browser, so data resets on reload.

| Project | Demo | Sign in | What to try |
| --- | --- | --- | --- |
| [3D WEB Racing Platform](https://github.com/ramach05/3D-WEB-Racing-Platform) | [Open](https://ramach05.github.io/3D-WEB-Racing-Platform/) | `demo` / `demo1234` | drive three tracks on Rapier physics, open the garage, check the leaderboard |
| [Finance Dashboard](https://github.com/ramach05/finance-dashboard) | [Open](https://ramach05.github.io/finance-dashboard/) | any email + `DemoPass123!` | open analytics and the operations table across both micro-frontends, then the markets page |
| [IT Service Desk](https://github.com/ramach05/service-desk) | [Open](https://ramach05.github.io/service-desk/) | `agent@demo.test` | open the ticket queue, change a status, add a comment, check the agent dashboard |
| [Buyer Cabinet](https://github.com/ramach05/buyer-cabinet) | [Open](https://ramach05.github.io/buyer-cabinet/) | no login | switch the demo state in the header, drop a line in the clarification branch, download the invoice PDF |
| [Beautiful TodoApp](https://github.com/ramach05/Beautiful-todoApp) | [Open](https://ramach05.github.io/Beautiful-todoApp/) | signed in already | reorder, filter, switch locale, open stats |
| [withdraw-page](https://github.com/ramach05/withdraw-page) | [Open](https://ramach05.github.io/withdraw-page/withdraw/) | no login | submit a withdrawal, then repeat it to see the idempotency `409` and the simulated `500` |
| [product-catalog](https://github.com/ramach05/product-catalog) | [Open](https://ramach05.github.io/product-catalog/) | `emilys` / `emilyspass` | search, sort, page through and add a product |
| [fitness-tariffs](https://github.com/ramach05/fitness-tariffs) | [Open](https://ramach05.github.io/fitness-tariffs/) | no login | promo countdown, plan cards, terms consent and the purchase flow |

<br>

## Tech stack

**Core**

[![JavaScript](https://img.shields.io/badge/JavaScript-391468?style=flat&logo=javascript)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![TypeScript](https://img.shields.io/badge/TypeScript-391468?style=flat&logo=typescript)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-391468?style=flat&logo=react)](https://reactjs.org/)
[![Next.js](https://img.shields.io/badge/Next.js-391468?style=flat&logo=next.js)](https://nextjs.org/)
[![Vue.js](https://img.shields.io/badge/Vue.js-391468?style=flat&logo=vuedotjs)](https://vuejs.org/)
[![Nuxt](https://img.shields.io/badge/Nuxt-391468?style=flat&logo=nuxt)](https://nuxt.com/)
[![Angular](https://img.shields.io/badge/Angular-391468?style=flat&logo=angular)](https://angular.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-391468?style=flat&logo=node.js)](https://nodejs.org/)

**3D & backend**

[![Three.js](https://img.shields.io/badge/Three.js-391468?style=flat&logo=threedotjs)](https://threejs.org/)
[![React Three Fiber](https://img.shields.io/badge/React%20Three%20Fiber-391468?style=flat&logo=reactthreefiber)](https://r3f.docs.pmnd.rs/)
[![WebGL](https://img.shields.io/badge/WebGL-391468?style=flat&logo=webgl)](https://www.khronos.org/webgl/)
[![NestJS](https://img.shields.io/badge/NestJS-391468?style=flat&logo=nestjs)](https://nestjs.com/)
[![Prisma](https://img.shields.io/badge/Prisma-391468?style=flat&logo=prisma)](https://www.prisma.io/)

**State & architecture**

[![Redux](https://img.shields.io/badge/Redux-391468?style=flat&logo=redux)](https://redux.js.org/)
[![MobX](https://img.shields.io/badge/MobX-391468?style=flat&logo=mobx)](https://mobx.js.org/)
[![Zustand](https://img.shields.io/badge/Zustand-391468?style=flat)](https://github.com/pmndrs/zustand)

**Styling & UI**

[![Styled Components](https://img.shields.io/badge/Styled%20Components-391468?style=flat&logo=styled-components)](https://styled-components.com/)
[![SASS](https://img.shields.io/badge/SASS-391468?style=flat&logo=sass)](https://sass-lang.com/)
[![CSS Modules](https://img.shields.io/badge/CSS%20Modules-391468?style=flat&logo=cssmodules)](https://github.com/css-modules/css-modules)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-391468?style=flat&logo=tailwindcss)](https://tailwindcss.com/)
[![Ant Design](https://img.shields.io/badge/Ant%20Design-391468?style=flat&logo=antdesign)](https://ant.design/)
[![PrimeVue](https://img.shields.io/badge/PrimeVue-391468?style=flat&logo=primevue)](https://primevue.org/)
[![PrimeNG](https://img.shields.io/badge/PrimeNG-391468?style=flat&logo=primevue)](https://primeng.org/)

**Testing & tools**

[![Jest](https://img.shields.io/badge/Jest-391468?style=flat&logo=jest)](https://jestjs.io/)
[![Vitest](https://img.shields.io/badge/Vitest-391468?style=flat&logo=vitest)](https://vitest.dev/)
[![Storybook](https://img.shields.io/badge/Storybook-391468?style=flat&logo=storybook)](https://storybook.js.org/)
[![Vite](https://img.shields.io/badge/Vite-391468?style=flat&logo=vite)](https://vitejs.dev/)
[![Webpack](https://img.shields.io/badge/Webpack-391468?style=flat&logo=webpack)](https://webpack.js.org/)
[![Docker](https://img.shields.io/badge/Docker-391468?style=flat&logo=docker)](https://www.docker.com/)
[![Nx](https://img.shields.io/badge/Nx-391468?style=flat&logo=nx)](https://nx.dev/)
[![Turborepo](https://img.shields.io/badge/Turborepo-391468?style=flat&logo=turborepo)](https://turbo.build/)
[![Git](https://img.shields.io/badge/Git-391468?style=flat&logo=git)](https://git-scm.com/)

<br>

## Contact

[![Gmail](https://img.shields.io/badge/Email-mrroman6552%40gmail.com-391468?style=flat&logo=gmail)](mailto:mrroman6552@gmail.com)
[![Telegram](https://img.shields.io/badge/Telegram-ramach05-391468?style=flat&logo=telegram)](https://t.me/ramach05)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-ramach05-391468?style=flat&logo=linkedin)](https://www.linkedin.com/in/ramach05/)
[![Facebook](https://img.shields.io/badge/Facebook-ramach05-391468?style=flat&logo=facebook)](https://www.facebook.com/ramach05)
