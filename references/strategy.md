# Strategy: idea, niche, name, pricing, unit economics

## 1. Pick a painful, frequent moment
Good apps fix a moment that happens often and feels bad ("I have a full closet and nothing to wear" happens every morning). Write it as:
> For **[audience]**, who struggle with **[moment]**, **[app]** gives **[outcome]** in **[time]**.

## 2. Own a niche first
General markets are crowded. A clearly underserved group gives you word of mouth, easier marketing and a strong story for App Review ("this audience is unserved by existing apps"). Example: modest / hijab fashion inside a general stylist app. The niche must be *built in end-to-end* (data, AI prompts, images, copy), not just mentioned.

## 3. Naming
- Expect to test 50–100 names. Short English words are almost always taken in the stores.
- Check together: App Store, Google Play, the `.app`/`.com` domain, Instagram/TikTok handle.
- One name for all languages is simpler than per-language names.
- The store listing name can carry keywords: `Name: Short Benefit` (e.g. "Name: AI Outfit Planner").
- Internal IDs (bundle id, project slug, storage keys) can stay old after a rename — renaming them later is expensive and risky. Decide the bundle id (`com.yourname.app`) once.

## 4. Unit economics (do this before building AI features)
Make a one-page table:

| Item | Per user / month |
|---|---|
| AI text calls × cost per call | |
| AI image calls × cost per call | |
| Storage + bandwidth | |
| Store fee (15% small-business programs, else 30%) | |

- Compute the **worst case** for each plan (a user who maxes every quota) — every plan, including annual, must stay profitable at full use.
- Free tier: cap it hard (e.g. a lifetime allowance of the expensive action, a monthly allowance of the cheap one). Our free user cost ≤ ~$0.45/month → ~3% paid conversion broke even.
- Re-check when you add an expensive feature (e.g. real-time video AI at ~$0.02/second changed the whole price table).
- Prefer a **seconds/credits bank** over "sessions" for metered features: easier to price and to explain.

## 5. Pricing
- 3 tiers is enough: Free / Premium / Premium+ (monthly + annual each).
- Optional points/credits packs for one-off heavy actions.
- Compare with competitors, then consider lower prices per country (stores let you set regional prices) for price-sensitive markets.
- Price changes on live subscriptions need care (store rules about notifying users) — change prices with a new app version, not silently.

## 6. MVP scope
- One wow flow, reachable in < 60 seconds by a new user **and** by a reviewer with a demo account.
- A no-account demo mode ("try it now") removes friction and helps App Review see value fast.
- Cut everything that isn't on the path to the wow moment. Keep a "later" list instead.

## 7. Release plan
- v1.0: core flow, payments, account deletion, privacy policy, 1–2 languages done well.
- v1.1+: features from the "later" list, cheaper models, onboarding improvements based on real drop-off.
- Never mix unreleased server changes into production while a store review is pending.

## 8. Timeline reality (solo founder + AI agent)
| Step | Typical time |
|---|---|
| First working MVP | 2–4 weeks |
| Apple first review → approval (with rejections) | 1–7 weeks |
| Google: 12 testers × 14 days + production review | 3–4 weeks minimum |
| EU availability on iOS (DSA trader verification) | can take weeks — submit early |
