# Payments with RevenueCat (iOS + Android)

## Rules first
- Digital features and credits must be sold through in-app purchase on both stores. No external payment links for digital goods unless the store explicitly allows it in that region.
- You need: Paid Apps agreement + banking + tax forms (Apple), payments profile + merchant account (Google).

## Product setup (same ids on both stores)
```
yourapp_premium_monthly   yourapp_premium_annual
yourapp_plus_monthly      yourapp_plus_annual
yourapp_coins_100 / _300 / _700   (consumables)
```
- Apple: one subscription group with both tiers (levels set the upgrade/downgrade order).
- First-time subscriptions on Apple must be submitted **together with an app version** ("Add for Review" on each product page; the API refuses the first one).
- Google: create subscriptions with base plans; consumables as one-time products.

## RevenueCat wiring
1. Add both apps (App Store: in-app purchase key; Google: service account with the right Play Console permissions).
2. Import products → create entitlements (`premium`, `plus`) → offerings (what the paywall shows).
3. SDK keys: one public key per platform in the app config (build-time env). Missing key = paywall silently empty on that platform.
4. Webhook → edge function (checks the shared secret) → updates the user's plan/expiry or adds credits. The server is the source of truth, not the device.
5. Connect Google real-time developer notifications for faster updates.

## Testing
- Apple: sandbox testers / TestFlight.
- Google: add testers as **license testers** — their purchases become free test orders. Test a consumable end-to-end (store → webhook → credits in DB).

## Paywall that passes review
- Show price, period, what's included, auto-renew wording, Restore Purchases, links to Terms and Privacy.
- Don't promise a free trial unless one is configured. "Free plan" is fine as the trial.

## Free plan design
- Hard caps on expensive actions (e.g. 1 lifetime AI photo, 5 suggestions/month).
- Show remaining quota in the UI; offer points packs for one-offs.
