# UX & onboarding that keeps users (and passes review)

## Count the interruptions
Walk through a fresh install and count every screen, popup and permission prompt before the first wow moment. We had ~19 — too many. Target: ≤ 5.

What helped:
- 1 welcome screen, not a 5-page tour. Offer a floating "How it works" button with an on-screen spotlight tour instead.
- Ask permissions **in context** with one line of why: location on the first weather-based action, notifications after the first saved result, camera when adding the first photo. Never all at launch.
- No Face ID prompt on first sign-in; put the option in settings/login.
- Put profile questions in 2 short pages (about you / your style) instead of many steps.
- Make Apple/Google sign-in the prominent option.
- A no-account demo so people (and reviewers) see the result before signing up.

## Make the core flow obvious
- The main action is one big button that appears only when the input is ready.
- Show progress for slow AI work with something engaging (animation, partial results), never a frozen screen.
- Explain *why* a result fits ("matches today's 12°C and rain").
- If the user lacks something (e.g. a missing piece), say what's missing instead of showing a broken result.

## Details that matter
- Light theme as the default even if the phone is dark, if your brand is light; offer dark mode as a choice.
- Text-size setting for accessibility.
- RTL: mirror layouts, use logical start/end paddings, test every screen in Arabic. Pluralization and gendered grammar need i18n contexts.
- Keyboard: inputs and bottom buttons must stay above the keyboard on both platforms.
- iPad: centered column, larger tiles — or disable tablets.
- Haptics on key actions, subtle animations; respect "reduce motion".

## Retention hooks
- Morning reminder tied to real value (today's outfit/weather), opt-in.
- Weekly plan, history ("Recent"), insights about the user's own data.
- Social: share a link friends can vote on without installing.
- In-app help chat that can open the right screen.
- Ask for a rating after a success moment.
