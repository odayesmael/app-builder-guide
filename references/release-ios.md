# iOS release: builds, App Store Connect and review

## Builds
- **Cloud (EAS Build)** is easiest, but the free monthly iOS quota runs out fast.
- **Local** (`eas build --platform ios --local`) is free and unlimited on a Mac with Xcode. Needs: a recent Xcode, CocoaPods with a modern Ruby (system Ruby is too old), the Apple WWDR intermediate certificate in the keychain. Use `DEVELOPER_DIR` if `xcode-select` points elsewhere.
- Build numbers auto-increment remotely, even for failed builds — that's fine.
- When you add a capability (Sign in with Apple, push), let EAS re-sync capabilities/profiles once (give it the App Store Connect API key env vars).

## Uploading
If the uploader hangs, upload the `.ipa` directly with the App Store Connect API (`buildUploads` → `buildUploadFiles` → PUT the upload operations → mark uploaded with a checksum), then poll until the build is `VALID` and attach it to the version. Keep these small scripts in a safe folder (not `/tmp`).

## Before the first submission
- Screenshots for every required size: iPhone 6.9"/6.5" **and iPad 13"** if tablets are supported. Real UI, real content, no device frames required.
- App Privacy labels filled honestly; update them when adding login providers or chat.
- Age rating, category, support URL, privacy URL, marketing URL.
- **App Review Information**: demo account with a full, realistic dataset and premium unlocked, plus notes with the exact 3–5 taps to reach the wow moment.
- Export compliance answers, content rights (you own or licensed every image).
- In-app purchases attached to the version (first-time subscriptions must go with a version).
- Release type "after approval" if you want it live automatically.

## Common rejections and fixes
| Guideline | What it means | What worked |
|---|---|---|
| 2.1 Information Needed | They want a screen recording on a real device + answers | Record the full flow on a physical iPhone, answer every question in the notes and in the reply |
| 4.3(b) Spam / "too similar" | Reviewer didn't see what's unique (often tested on iPad, didn't reach the core feature) | Native iPad layout, original art, a no-account demo, clear review notes, then **appeal to the App Review Board** with a concrete list of what's unique — our appeal won |
| 4.8 Login | Third-party login without Sign in with Apple | Add Sign in with Apple |
| 5.1.1 Account deletion | No in-app deletion | Add it, revoke Apple tokens |
| 3.1.1 Payments | Digital goods outside IAP | Move to IAP |

Tips:
- After a rejection, press "Update Review" on the version page before "Resubmit".
- Reply in Resolution Center briefly and factually; put the long version in the review notes too (the reply thread can disappear after resubmission).
- Server logs show whether the reviewer actually signed in and which features they used — use that in your appeal.
- Don't swap builds while a version is in review; ship fixes as the next version.
- Expedited review exists for genuine urgency; use it rarely.

## EU availability (Digital Services Act)
Your app won't appear in the 27 EU countries until **trader status** is declared and verified in App Store Connect (Business → Compliance). Do it **before** the first submission; verification can take weeks. Use the same legal details as your Google Play trader declaration. If stuck "In Review" for weeks, contact Developer Support by phone during business hours with the case number.

## After approval
- Check territory availability (some countries may be blocked for compliance reasons).
- Reply to reviews from App Store Connect (web or the iPhone app).
- Ask for ratings in-app at a happy moment (after a saved look), not on launch.
