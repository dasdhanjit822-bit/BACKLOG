# StudyTrack — private accounts edition

This package keeps the original StudyTrack interface and adds Firebase email/password accounts plus private cloud sync.

## What friends get
- Everyone opens the same published URL.
- Each person creates their own account or signs in.
- Study data is stored under that account's Firebase user ID.
- Firestore rules restrict each user to their own data.
- The app can be installed from the browser as a PWA.

## Before publishing: one-time Firebase setup

1. Go to https://console.firebase.google.com/ and create a project (for example `studytrack-yourname`).
2. In Project settings, add a **Web app**. Copy the Firebase config values.
3. Replace the placeholders in `firebase-config.js` with those exact values.
4. In Firebase Authentication → Sign-in method, enable **Email/Password**.
5. In Firestore Database, create a database. Choose production mode.
6. In Firestore → Rules, paste the contents of `firestore.rules` and Publish.
7. In Authentication → Settings → Authorized domains, ensure your published host domain is listed (for example `yourname.github.io`).

## Publish with GitHub Pages

1. Create a GitHub account at https://github.com/.
2. Create a **public** repository named `StudyTrack`.
3. Upload all files in this folder to the repository root:
   - `index.html`
   - `manifest.webmanifest`
   - `sw.js`
   - `firebase-config.js`
   - `firestore.rules` (reference copy; Firebase rules must also be published in console)
   - `README.md`
4. Open repository Settings → Pages.
5. Choose Deploy from a branch → `main` → `/(root)` → Save.
6. Wait for GitHub Pages to publish. Your app URL will look like:
   `https://YOUR-GITHUB-USERNAME.github.io/StudyTrack/`
7. Open that URL on your phone. Android Chrome: menu → Install app/Add to Home screen. iPhone Safari: Share → Add to Home Screen.
8. Share that URL with your friends. Each friend chooses Create account.

## Important
- Do not share your Firebase service-account key. The browser config contains public web-app identifiers; Firestore security rules provide the data access control.
- Test with two different accounts before sharing widely: create data in account A, sign out, create account B, and confirm A's data is not visible in B.
- This project uses Firebase's free Spark plan features, subject to Firebase quotas and current terms. Usage beyond free quotas may require a paid plan.
- This is a starter implementation. For a public launch, consider adding email verification, password reset, account deletion/export controls, and stronger validation/rate limiting.
- The existing export/import backup remains available in Profile.
