---
name: mobile-app-playbook
description: End-to-end playbook for building, securing, publishing and marketing a mobile app (iOS + Android) as a solo founder working with an AI coding agent. Covers the recommended stack (Expo + React Native + Supabase + RevenueCat), the right order of steps, libraries, AI-feature cost control, a security checklist, App Store / Google Play review traps and how to get through them, pricing and unit economics, onboarding, and a $0 marketing plan. Use when someone wants to build or launch an app, plan an MVP, choose a stack, prepare a store submission, handle an App Store rejection, set up subscriptions, audit app security, or plan app marketing — even if they only say "I want to make an app".
---

# Mobile App Playbook

Lessons from taking a real consumer app (AI stylist, iOS + Android, 5 languages, subscriptions, AI image generation) from idea to live in both stores, built by one non-technical founder together with an AI coding agent. Everything here was learned the hard way: each "trap" below cost days.

## How to use this skill

1. Find out where the person is: **idea**, **building**, **pre-launch**, **in review**, or **live**.
2. Jump to the matching phase below and read the reference file it points to *before* acting.
3. Keep the **Golden rules** in force for the whole project.
4. Speak the person's language and keep it simple: many app builders are not developers.

## Golden rules (apply at every phase)

1. **Docs over memory.** Expo, React Native, store rules and AI model APIs change every few months. Before writing code against any SDK, read the versioned docs (Expo: `https://docs.expo.dev/llms.txt`). Never trust remembered API names.
2. **Never put secrets in the app.** Only public keys (Supabase publishable/anon key, RevenueCat public SDK key) ship in the client. Everything else lives as a server secret. See `references/security.md`.
3. **Every table gets Row Level Security on day one.** No exceptions, no "later".
4. **Every AI call goes through your server, with a per-user quota.** A loop or a bad actor can burn hundreds of dollars overnight otherwise.
5. **The owner approves anything irreversible or public:** store submissions, production deploys, price changes, posts, deleting user data. Ask, list what's missing, then act.
6. **Verify before saying "done".** Run the type-checker and linter, test on a real device, and check the actual result (screenshot, log, DB row) — not just "the code compiles".
7. **Keep a decisions log.** Short dated notes: what was decided, why, and what's still open. Future sessions (and future you) depend on it.
8. **Ship small, ship often.** One feature per build. Server changes for an unreleased app version stay local until that version ships.

## Phase 1 — Idea & strategy (before any code)

Read `references/strategy.md`. Outcomes of this phase:
- One sentence: *who* it's for, *what* painful moment it fixes, *why* now.
- A niche you can own (ours: modest/hijab fashion — a big, underserved audience).
- Name checked against both stores, domain and social handles (expect to test dozens of names; short English words are taken).
- Unit economics on one page: cost per active user (AI calls!), price, conversion needed to break even.
- MVP scope: the single "wow" flow a reviewer and a new user must reach in under 60 seconds.

## Phase 2 — Setup & stack

Read `references/stack.md`. Default stack (proven, solo-friendly, one codebase for iOS + Android + iPad):
- **Expo (managed) + React Native + TypeScript + Expo Router**
- **Supabase**: Postgres + Auth + Storage + Edge Functions (Deno)
- **RevenueCat** for subscriptions and one-time purchases on both stores
- **TanStack Query** (server state) + **Zustand** (small client state) + **i18next** (languages, incl. RTL)

Set up in this order: accounts (Apple Developer, Google Play Console, Supabase, RevenueCat, Expo) → repo + `.gitignore` + `.env` → database schema with RLS → auth → first screen → first edge function.

## Phase 3 — Building features

- Backend patterns, migrations, edge functions, storage: `references/backend.md`
- AI features (model choice, cost per call, quotas, prompt rules, logging cost): `references/ai-features.md`
- Payments, plans, points, webhooks: `references/payments.md`
- UX that passes review and keeps users: `references/ux-onboarding.md`

Build the core "wow" flow first and polish it until it is fast and obvious. Everything else is secondary.

## Phase 4 — Security pass (before every release)

Run the checklist in `references/security.md`. Minimum: RLS on all tables, users can't write their own plan/credits columns, every function verifies the user server-side, rate limits on every paid/AI endpoint, no secrets in the bundle, account deletion works end-to-end (including revoking Sign in with Apple tokens).

## Phase 5 — Release

- iOS / App Store Connect: `references/release-ios.md` — builds (cloud or local), upload via API, review notes, demo account, the 2.1 / 4.3(b) traps and the appeal path, EU DSA trader status.
- Android / Google Play: `references/release-android.md` — the 12 testers × 14 days rule for new personal accounts, trader status, license testers, production access.

Prepare both stores in parallel from day one: Google's closed-testing clock (14 days) and Apple's review (days to weeks) are the longest waits in the whole project.

## Phase 6 — Launch & growth

Read `references/marketing.md`: $0 plan, content pillars, honest AI labeling, scheduling, what to measure, and the rules about using other people's photos.

## Phase 7 — Working with an AI coding agent

Read `references/working-with-ai.md`: how to brief the agent, the guard-rails that saved this project, and the routine (plan → small change → type-check/lint → device test → log the decision).

## Quick "first message" checklist for a new app

When someone says "I want to build an app", confirm or decide:
1. Audience + the one painful moment + the wow flow.
2. iOS, Android or both? (Default: both via Expo.) iPad? (If iOS, Apple may test on iPad — support it or turn tablets off explicitly.)
3. Accounts needed? (Default: email + Sign in with Apple + Google. If you offer any third-party login on iOS, Apple requires Sign in with Apple.)
4. Does money change hands? Digital features must use in-app purchase on both stores.
5. Any AI? Then: which model, cost per call, quota per plan, and a consent screen if personal data or photos go to an AI provider.
6. Languages? Plan RTL early if Arabic/Hebrew/Persian/Urdu is in scope.
7. Budget per month for servers + AI + store fees ($99/yr Apple, $25 once Google).
