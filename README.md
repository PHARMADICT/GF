# Incentive Ledger — private single-user build

## Included
- Existing Incentive Ledger catalogue, pricing, promo and per-row/per-store incentive calculation code retained from the supplied source.
- Teal PWA shell with dashboard, entries, ledger, reports, product analytics, history and settings.
- JSON backup/restore and CSV export.
- Optional Firebase email/password authentication and private Firestore sync scaffold.
- Offline service-worker shell and iOS-safe viewport support inherited from the original app.

## Important data-preservation note
The app retains the existing `incentiveledger.v2` and `incentiveledger.v1` localStorage keys and original calculation functions. Deploy this updated app at the same origin/path as the previous app to retain browser-local data. Before first use, download a JSON backup from Settings. Do not clear browser/site data.

## Enable private cloud sync
1. Create a Firebase project and register a Web app.
2. Enable Authentication → Email/Password.
3. Create a Firestore database.
4. Copy the Firebase web config into `firebase-config.js` (replace all `REPLACE_...` values).
5. Publish the contents of `firestore.rules` in Firebase Console → Firestore → Rules.
6. Deploy the folder over HTTPS (GitHub Pages is suitable).
7. Open Settings, create/sign in to the private account, then choose Sync now.

Firebase client config is not a secret. Access control is enforced by Authentication and the Firestore rules, which restrict each user to their own UID path. The current sync is a manual whole-ledger snapshot with a conflict prompt; it is not a background real-time merge queue. Local data remains available when cloud is unavailable.

## Deploy
Upload the folder contents to the root of a GitHub Pages repository. Keep `index.html`, `manifest.json`, `sw.js`, `firebase-config.js`, `firebase-sync.js`, `firestore.rules`, `icon.svg`, and `icons/` together.
