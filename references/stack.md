# Stack, libraries and setup order

## Why this stack
- **One codebase** for iPhone, iPad and Android.
- **No servers to manage**: Supabase gives database, auth, file storage and serverless functions.
- **Payments on both stores** through one SDK (RevenueCat).
- Everything has a free tier good enough until real traction.

## Core
| Need | Library / service | Notes |
|---|---|---|
| App framework | `expo`, `react-native`, TypeScript | Managed workflow. Never hand-edit `ios/` or `android/` — configure via `app.json` + config plugins (Continuous Native Generation). |
| Navigation | `expo-router` | File-based routes in `src/app/`. Keep components/hooks/utils outside `src/app/`. |
| Backend | `@supabase/supabase-js` | Postgres + Auth + Storage + Edge Functions. |
| Server state | `@tanstack/react-query` | Caching, refetch, optimistic updates. |
| Client state | `zustand` | Small stores only (settings, UI flags). |
| Payments | `react-native-purchases` (RevenueCat) | Subscriptions + consumables, both stores, webhook to your DB. |
| Languages | `i18next`, `react-i18next`, `expo-localization` | Plan RTL (Arabic) from day one. |
| Fonts | `expo-font` + `@expo-google-fonts/*` | One family with Latin + Arabic glyphs if you need both. |

## Expo modules we used (install with `npx expo install <pkg>`, never plain npm)
- Images: `expo-image`, `expo-image-picker`, `expo-image-manipulator`, `expo-file-system`
- Auth: `expo-apple-authentication`, `@react-native-google-signin/google-signin`, `expo-secure-store`, `expo-local-authentication` (Face ID), `expo-crypto`
- Device: `expo-location` (weather-based features), `expo-notifications` (push), `expo-haptics`, `expo-clipboard`, `expo-linking`
- UI: `expo-blur`, `expo-linear-gradient`, `react-native-svg`, `lucide-react-native` (icons), `react-native-reanimated` (animations), `react-native-keyboard-controller` (inputs that stay above the keyboard), `react-native-safe-area-context`
- Lifecycle: `expo-splash-screen`, `expo-updates` (OTA fixes), `expo-store-review` (ask for a rating at a happy moment, lazy-loaded), `expo-dev-client`

## Setup order
1. Accounts: Apple Developer ($99/yr), Google Play Console ($25 once; a *personal* account means the 12-tester rule), Supabase, RevenueCat, Expo.
2. `npx create-expo-app`, TypeScript, Expo Router. Add `.env` to `.gitignore` immediately.
3. Supabase project → first migration with tables **and RLS policies together**.
4. Auth (email + Apple + Google). On iOS, any third-party login requires Sign in with Apple.
5. Storage buckets with per-user folders (`<user_id>/...`) and policies that check the folder.
6. First edge function (verifies the user's JWT, checks quota, calls the AI/vendor with a server secret).
7. RevenueCat: create products in both stores → import into RevenueCat → entitlements → offerings → webhook to an edge function that updates the user's plan.
8. Push notifications: Apple key + Firebase (FCM v1) for Android, store tokens in a table (one row per device — a single `push_token` column breaks multi-device).
9. `npx tsc --noEmit` and `npx expo lint` must pass before every build.

## Project layout that worked
```
src/app/            screens (Expo Router)
src/components/     reusable UI
src/lib/            api clients, auth, i18n, theme, layout helpers
supabase/migrations numbered SQL files (0001_init.sql, 0002_...)
supabase/functions  one folder per edge function + _shared/
store/              store listing text, screenshots, review notes, replies
docs/plans/         one plan file per feature/release
web/                privacy, terms, support, landing page, share pages
```

## Native gotchas
- After adding a library with native code, you need a new dev build (Expo Go won't have it).
- Permission strings (`NS...UsageDescription`) go in `app.json`; missing ones crash or get rejected (e.g. WebRTC needs the microphone string even for video).
- Android notification icon must be a monochrome PNG configured in the notifications plugin, or it shows as a grey circle.
- iPad: either support it properly (centered column layout, tablet-sized tiles) or set `supportsTablet: false`. Apple often reviews on iPad.
- New Xcode/iOS versions can break launch (e.g. UIScene adoption) — keep a config plugin for such fixes instead of editing native files.
