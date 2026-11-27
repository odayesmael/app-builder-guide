# Android release: Google Play

## The rule that surprises everyone
New **personal** developer accounts must run a **closed test with at least 12 opted-in testers for 14 days in a row** before they can apply for production. Start this on day one of building, not at the end.
- Testers must use Google accounts (other email providers can't join).
- They must *opt in* via the testing link, and stay opted in for the full 14 days; your own account may not count — invite 13–15.
- Then "Apply for production" asks about your testing (who, how much, what you changed). Answer honestly and specifically.
- Production review: up to ~7 days.

An organization account (needs a D-U-N-S number) skips this rule.

## Builds
- Build an `.aab` (cloud or `eas build --platform android --local` with JDK 17 + Android SDK).
- Keep the upload keystore and its passwords backed up outside the repo — losing it is painful.
- Play App Signing is on by default: add the **app-signing SHA-1** (from Play Console) to your Google OAuth Android client, or Google Sign-In fails in the store build.
- Large `.aab` files: upload by drag-and-drop in Play Console (browser automation tools often cap uploads at ~10 MB).

## Store setup
- App content declarations: privacy policy, ads, data safety, target audience, content rating, government apps, financial features, health, news.
- **Trader status** (EU DSA): declare it at account and app level; the details become public on your listing.
- Store listing: short + full description, feature graphic, phone screenshots (use real Android screenshots, not iPhone ones), category, contact email.
- Countries: add all countries + "rest of world" for production if you want global reach.

## Payments
- RevenueCat Android app with a Google service account; SDK key in the build env.
- License testers get free test purchases — test a consumable end-to-end.

## Push
- FCM v1 service-account key uploaded to your push provider; `google-services.json` referenced in `app.json`; notification channel id identical on client and server; monochrome notification icon.

## Test before production
- Install from the Play testing track on a real device or a Play-enabled emulator: sign-in (Google), purchases, push, keyboard/safe-area layout (Android phones differ — e.g. bottom buttons hidden behind the navigation bar).
