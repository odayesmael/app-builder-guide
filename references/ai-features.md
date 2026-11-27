# AI features: quality, cost and control

## Architecture
App → your edge function (auth + quota) → AI provider. Never call an AI provider directly from the app with a key.

## Choose models by task, then measure
- Run a small side-by-side test (10–20 real cases) before switching models. Record quality, latency and cost per call in a table.
- Typical split that worked:
  - Short structured text (suggestions, tagging, translations): the provider's small/fast model at low or medium effort.
  - Harder reasoning or long plans: mid model, or small model + code checks + one automatic retry.
  - Images: the cheaper "lite" image model only where a quality check proves it's good enough; keep the main model as fallback.
- "Lower effort" can silently drop rules (we lost hijab consistency at the lowest effort). Test the rules that matter most to your niche.
- Log real token usage per call and compute cost from it (don't estimate). Keep prices in one constant and re-check them when the provider changes pricing.

## Make output reliable
- Ask for JSON with a fixed schema; validate it in code.
- Put hard rules in code, not only in the prompt: e.g. filter by occasion, "only one jacket", "shoes must suit the weather", fill to N results with one retry.
- For images, add an automatic check step (a cheap vision model answers yes/no questions, e.g. "is there more than one bag?") and redo once if it fails.
- Keep user-specific facts (gender, modest dress, height, skin tone) as explicit inputs on every call.
- Strip placeholder or junk text before showing it.

## Control cost
- Per-plan quotas for every AI action, counted on the server (daily caps even for "unlimited" plans).
- Cache everything reusable: translations, colors, per-day analyses, generated images.
- Do expensive work once and store it (e.g. a 360° view generated as one sheet and cut into 3 instead of 3 separate generations — half the price).
- Watch prepaid balances and provider rate limits before marketing pushes; they are the first thing to break under load.

## Consent and privacy
- If photos or personal data go to an AI provider, show a clear consent step (once) and name the providers in the privacy policy.
- Real-time camera features: say that video is sent to the vendor during the session; mint short-lived, single-session tokens on the server.
- Label AI-generated people as AI ("AI try-on") in the app and in marketing.

## Real-time / metered AI
- Price by seconds, not sessions. Server counts seconds used; stop on app background or when the user leaves the frame.
- Prepare inputs before connecting (so paid seconds aren't spent waiting).
