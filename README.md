# VOID VALKYRUS — Free Fire Esports Platform

A deployable starter project with:
- Firebase Authentication (email/password)
- Player profiles with Free Fire UID and username
- Match browsing and registration
- Match-specific private room credentials (approved participants only)
- Admin match and result management
- Automatically calculated leaderboard totals
- Announcements
- Friend requests and duel challenges
- Cloudinary profile/result image uploads

## Architecture
- `frontend/`: static HTML/CSS/JavaScript; deploy to GitHub Pages.
- `backend/`: Node.js + Express API; deploy to Railway.
- Firestore is accessed by the backend using Firebase Admin SDK. The browser never receives service-account credentials.

## 1. Firebase setup
1. Create a Firebase project.
2. Enable **Authentication → Email/Password**.
3. Create a Firestore database.
4. In Project settings → General → Your apps, create a Web app and copy its config.
6. Set the frontend config in `frontend/config.js`.
7. Create a service account in Project settings → Service accounts. Keep its private key secret.

## 2. Backend setup
Copy `backend/.env.example` to `backend/.env` and fill in:
- `FIREBASE_SERVICE_ACCOUNT`: the complete service-account JSON on one line.
- `ADMIN_EMAILS`: comma-separated admin email addresses.
- `FRONTEND_ORIGIN`: your GitHub Pages origin, e.g. `https://YOURNAME.github.io`.
- `CLOUDINARY_*`: optional image upload credentials.

Run:
```bash
cd backend
npm install
npm start
```

For Railway, deploy the `backend` folder as the service root and set the same variables in Railway → Variables. The start command is `npm start`.

**Important:** Put your own email in `ADMIN_EMAILS` before first login. Admin status is checked by the backend from this environment variable, never from a browser-editable role field.

## 3. Frontend setup
Edit `frontend/config.js`:
- Set your Firebase web config.
- Set `API_BASE` to your Railway public URL, ending without a slash.

For local preview, serve the frontend folder with any static server. For GitHub Pages, push the contents of `frontend/` to the repository root (or configure Pages to publish that folder).

If the repository is a project site such as `https://name.github.io/repo/`, set `BASE_PATH` in `frontend/config.js` to `/repo/`. For a user/org site, use `/`.

## 4. First admin login
Register using an email listed in `ADMIN_EMAILS`. The backend will automatically recognize that account as an admin.

## 5. Security model
- Every API request except health and public match/announcement listings requires a Firebase ID token.
- Room ID/password are returned only by `GET /api/matches/:id/room` after the backend verifies the player has an approved registration for that exact match.
- Only admin accounts can create matches, approve registrations, publish room credentials, create announcements, and publish results.
- Player totals are recalculated from published match results; players cannot submit their own points.
- Never commit `.env`, service-account JSON, or private keys.

## Current feature notes
This is a working foundation, not a payment gateway or automated Free Fire game integration. Admins enter and publish match results manually. Chat and proof upload are represented in the match-room interface and can be extended with moderation/storage policies.
