# Ignition 2027

A mobile-first, offline-capable PWA for daily habits, CAT study tracking, expenses, budgets, weekly reviews and history.

## Run locally

Because service workers and installability require a local web server, run this folder with any static server, e.g. `python -m http.server 8000`, then open `http://localhost:8000`.

## Deploy to GitHub Pages

1. Create a GitHub repository and upload the contents of this folder to its root.
2. In repository Settings → Pages, select **Deploy from a branch**, choose `main` and `/ (root)`.
3. Open the Pages URL on Android/iPad and use **Add to Home Screen** / **Install app**.

## Enable Firebase sync

1. Create a Firebase project and register a Web App.
2. Enable Authentication → Email/Password.
3. Create a Cloud Firestore database.
4. Paste the Firebase web app config object into `firebase-config.js` as `window.FIREBASE_CONFIG = {...};`.
5. Apply restrictive Firestore rules so each signed-in user can access only their own `users/{uid}/app/{document}` data. Do not use open read/write rules in production.

The app stores data locally first. When Firebase is configured and a user signs in, it uploads and retrieves the user's data. The first sync asks before replacing existing local data with an existing cloud copy.

## Current implementation notes

- Local-first storage uses browser localStorage; offline UI works after the first successful load.
- Firebase cloud sync is optional and requires your own Firebase project configuration.
- This is an MVP starter, not yet a production-audited financial data product.
- Monthly category budgets cover PG rent, Food, Social, Personal care and Travel. Investments are tracked separately as savings.
- Weekly/monthly spend summaries, largest transactions, repeated-name expense insights, historical day editing and JSON backup/import are included.

A starter Firestore security rules file is included as `firestore.rules`. Review it before publishing and deploy it in Firebase Console → Firestore → Rules.
