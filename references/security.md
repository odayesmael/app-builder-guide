# Security checklist (run before every release)

Mark each item ✅ / ❌ and fix every ❌ before submitting.

## 1. Secrets
- [ ] Only public keys in the app bundle (Supabase anon/publishable, RevenueCat public SDK keys, OAuth client ids).
- [ ] `.env`, keystores (`.jks`), `.p8`/`.p12` keys, service-account JSON are in `.gitignore` and stored outside the repo (e.g. `~/keys/`).
- [ ] Server secrets only in the function environment. Never paste them in chat, tickets or screenshots.
- [ ] Search the repo and the built bundle for `sk_`, `secret`, `service_role`, `-----BEGIN` before release.

## 2. Database (RLS)
- [ ] RLS enabled on **every** table; each policy limits rows to `(select auth.uid())`.
- [ ] Users cannot update plan, expiry, credits or quota columns (column grants or server-only functions).
- [ ] `security definer` functions set a fixed `search_path` and check the caller.
- [ ] Server-only tables (usage, tokens, logs) have RLS on and no client policies.
- [ ] Storage policies restrict each user to their own folder.
- [ ] `supabase db advisors` shows no security warnings.

## 3. Authentication
- [ ] Every edge function verifies the JWT unless public on purpose; public ones use a secret (webhooks) or are rate-limited (share pages).
- [ ] Strong password rules (min 8, mixed case + digit) enforced on server and in the app.
- [ ] Email confirmation decision documented (security vs. onboarding friction is the owner's call).
- [ ] Sign in with Apple tokens revoked on account deletion (Apple requires it).
- [ ] Session storage in the secure keystore (`expo-secure-store`); "remember me" respected.

## 4. Abuse & cost (rate limits)
- [ ] Every AI / paid endpoint has a per-user quota counted on the server, including "unlimited" plans (daily cap).
- [ ] Redo/retry endpoints are capped too (they are the easiest loop to abuse).
- [ ] Public endpoints: one vote per device + IP, expiring or single-use share tokens.
- [ ] Provider-side limits and prepaid balances checked before marketing pushes.

## 5. Privacy & compliance
- [ ] In-app account deletion that removes data and files.
- [ ] Privacy policy + terms online, linked in the app and stores; they name every third party that receives data (AI providers, analytics, payments).
- [ ] App Store privacy labels / Google Data safety match reality (update them when you add sign-in providers or chat features).
- [ ] Consent screen before sending photos/personal data to AI.
- [ ] No personal data in URLs or logs.

## 6. Release hygiene
- [ ] Temporary/test functions and their secrets deleted.
- [ ] Load test only on a copy, never on production.
- [ ] Leaked-password protection and other paid hardening options noted if your plan doesn't include them.

## Quick audit prompt for an AI agent
"Audit this app for: secrets in the client or git history, tables without RLS, columns users can write that control money or quotas, edge functions that don't verify the user, AI endpoints without server-side quotas, public endpoints without rate limits, and missing account deletion. Report each as ✅/❌ with file:line and a fix. Read-only: don't change anything."
