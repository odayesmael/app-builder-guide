# Backend with Supabase

## Database
- **Migrations only.** Every schema change is a numbered SQL file (`0007_add_x.sql`) committed to git and applied with the Supabase CLI. Never click-edit production tables.
- **RLS in the same migration** that creates the table. A table without policies is closed to the app (good default for server-only tables like usage logs).
- Policy speed: write `(select auth.uid())` instead of `auth.uid()` inside policies — it is evaluated once per query instead of once per row. Add indexes on every foreign key and on `user_id`.
- **Protect money columns.** Users must not be able to update `plan`, `premium_until`, `credits`, quota counters, etc. Use column-level grants or let only server functions (service role / `security definer` functions with fixed `search_path`) change them.
- Run `supabase db advisors` (security + performance) before each release and fix warnings.

## Storage
- One bucket per kind of file, private by default.
- Path convention `<user_id>/<kind>/<file>`; policies check that the first folder equals the caller's id.
- Serve images with signed URLs; cache them on the device.
- Background removal / thumbnails: do it once, save the result, never re-process on every view.

## Edge functions (Deno)
Pattern for every function:
1. Verify the caller (JWT) — unless the function is public on purpose (share pages, webhooks with a secret).
2. Load the user's plan and check the quota for this action **on the server**.
3. Call the vendor (AI, payments, etc.) with a secret from `Deno.env`.
4. Log usage (tokens, cost, feature, user) to a usage table.
5. Return a small, typed JSON result. Refund the quota if the vendor failed.

Keep shared code in `functions/_shared/`. Remember: deploying *any* function that imports a shared file ships your local edits of that file too — don't deploy while unreleased shared changes are sitting locally.

## Secrets
- `supabase secrets set NAME=value` — never in code, never in the app, never pasted in chat.
- Rotate keys when a vendor key expires or might have leaked; write down where each secret is used.
- Temporary test functions (comparisons, labs) must be token-protected and deleted, together with their secrets, before release.

## Public pages that hit your backend
Share/vote pages viewed without an account: rate-limit by device + IP, single-use or expiring share tokens, no personal data in URLs.

## Logs and debugging
- Read function logs through the Management API / dashboard; filter by function name and request id.
- Light load test only (hundreds of requests). Never stress-test production; use a separate project for heavy tests.

## Database triggers that call functions
`pg_net` triggers can call an edge function on insert (e.g. "new signup" notification to the owner). Guard them: run once per row (a timestamp column), skip old rows, and disable JWT on that function only if it checks its own secret.
