# Projects index

Repo တစ်ခု ထည့်တိုင်း အောက်က table မှာ တစ်လိုင်းထည့်ပါ။
(`scripts/new-project.sh` သုံးရင် အလိုအလျောက် ထည့်ပေးတယ် — Stack နဲ့ မှတ်ချက်ကို ကိုယ်တိုင်ဖြည့်)

**Status** — `active` / `maintenance` / `paused` / `archived`
**Product** — repo အများကြီးပါတဲ့ product ရဲ့နာမည်၊ repo တစ်ခုတည်းဆိုရင် `—`

<!-- table ကို ဒီဖိုင်ရဲ့ အောက်ဆုံးမှာ ထားပါ — script က ဒီနောက်မှ လိုင်းထည့်တယ် -->

| Product | Repo | Stack | Status | Local URL | မှတ်ချက် |
|---|---|---|---|---|---|
| nda | nda-api | Laravel 13, PHP 8.4, PostgreSQL | active | http://nda-api.test | API |
| nda | nda-admin | Nuxt 4.6 | active | http://localhost:3300 | admin app |
| nda | nda-judge-web | Nuxt 4.6 | active | http://localhost:3310 | judge app |
| nda | nda-contestant-web | Nuxt 4.6 | active | http://localhost:3320 | contestant app |
| hardwaremart | hardwaremart-api | Laravel 12, PHP 8.3+, PostgreSQL | active | http://hardwaremart-api.test | API (GitHub HardwareMart) |
| hardwaremart | hardwaremart-gateway | Laravel 12, PHP 8.3+, PostgreSQL | active | http://hardwaremart-gateway.test | SAP B1 middleware (GitHub HardwareMartMiddleware) |
| myanmarpost | myanmarpost-api | Laravel 12, PHP 8.3+, Vue 3, PostgreSQL | active | http://myanmarpost-api.test | EPost monolith — API + Vue SPA (GitHub myanmarpost) |
| zabackend | zabackend-api | Laravel 12, PHP 8.3+, Vue 3, PostgreSQL | active | http://zabackend-api.test | Za Platform Controller Backend — API + Vue SPA (GitHub zabackend) |
| — | odoo | Laravel package `za/odoo` (illuminate 11/12), PHP 8.3+, Pest 3 | active | — (library) | Odoo 17–20 client; used by myanmarpost-api erp-monitoring branch (GitHub Odoo) |
| sms-gateway | sms-gateway-api | Laravel 13, PHP 8.4, PostgreSQL, Redis, Horizon | active | http://sms-gateway-api.test | ZA SMS Gateway — client API, SMSPoh v3, DLR, webhooks, admin API (empty, phase 1) |
| sms-gateway | sms-gateway-admin | Nuxt 4 (ssr: false) | active | http://localhost:3000 | admin SPA (empty, phase 4) |
| sms-gateway | sms-gateway-client | Composer package `zacompanydeveloper/sms-gateway-client` | active | — (library) | client SDK for ZA Laravel projects (empty, phase 5) |
| — | file-upload-api | Laravel 13, PHP 8.3+, Livewire 4 + Flux, PostgreSQL, Horizon, DO Spaces (S3) | active | http://file-upload-api.test | Za file upload service shared by all projects (GitHub fileUploadService) |
| ai-engineer | ai-engineer-api | Rust (Axum, SQLx), PostgreSQL | active | http://127.0.0.1:8100 | Agent run API + worker — spawns `claude -p` in git worktrees, approvals, review loop (GitHub azpzadev/ai-engineer-api, HTTPS only) |
| ai-engineer | ai-engineer-web | Next.js 16, React 19, Tailwind 4, pnpm | active | http://127.0.0.1:3100 | UI — tasks, agents, runs, approvals, notes, chat (GitHub azpzadev/ai-engineer-web, HTTPS only) |
| — | voice-datacollection-api | Laravel 11, PHP 8.3+, Vue 3 + TS, Tailwind 3, PostgreSQL, Redis, Horizon, DO Spaces | active | http://voice-datacollection-api.test | Myanmar Voice Collection — speech-corpus platform, OTP login, dataset API for AI server (GitHub Voice-DataCollection) |
| recruitment | recruitment-api | Laravel 13, PHP 8.3+, Inertia 3 + Vue 3, Tailwind 4, Fortify, Pest 4 | active | http://recruitment-api.test | Recruitment backend + Inertia admin UI; DB sqlite in .env.example (GitHub Recruitment) |
| recruitment | recruitment-web | Nuxt 4.4 (SSR, PM2), Tailwind 4, Headless UI | active | http://localhost:3000 | public frontend, early skeleton; calls api via NUXT_PUBLIC_API_BASE (GitHub RecruitmentFrontend) |
| — | api-gateway | Laravel 13, PHP 8.3+, PostgreSQL, Horizon, Breeze (Blade + Alpine), Tailwind 4, Pest 4 | active | http://api-gateway.test | Za API Gateway — outbound proxy to providers (JoyTel), inbound store-and-forward, call logs, admin RBAC (GitHub ApiGateway) |
