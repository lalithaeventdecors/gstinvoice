# Lalitha Event Decors — GST Invoice

A single-page billing app for Lalitha Event Decors.

- **Home**: animated dashboard — billed, GST, advance and balance due by period, 12-month chart, collection ring, upcoming events, recent bills, top kinds of work
- **Bills**: search by customer name, mobile, GST number, invoice number or work; filter by event/bill date and paid/due
- **New bill**: bill entry with live invoice preview and PDF download; draw or upload a digital signature
- **Design**: business details, 17 themes (incl. Retro Fest Poster, Red Burst, Cubist Collage, Geometric Mosaic, Banknote Engraved), watermark and drag-and-drop layout
- **Settings**: bill numbering, new-bill defaults, digital signature, dashboard, PDF quality, backup/restore

Open `index.html` in a browser, or enable GitHub Pages (Settings → Pages → main branch). Bills are kept in the browser — download a backup from Settings now and then.

## Sync across devices with Google sign-in

The website version can keep bills in your Google account (via a free Firebase project) and sync them live to every device.

1. https://console.firebase.google.com → **Create a project** (`lalitha-billing`).
2. **Authentication → Get started → Google** → enable → Save.
3. **Authentication → Settings → Authorized domains** → add `lalithaeventdecors.github.io`.
4. **Firestore Database → Create database** (asia-south1, production mode) → **Rules**:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

5. **Project settings → Your apps → Web** → copy `firebaseConfig` and either paste it into `FIREBASE_CONFIG` in `index.html` (all devices) or into Settings → Sync and sign-in (one device).

The Firebase web config is not a secret; access is protected by the rules above.
