# ZameenRX starter

A mobile-first Next.js + TypeScript starting point for an India-wide property marketplace.

## Run locally
1. Install Node.js 20 or newer.
2. In this folder run `npm install`.
3. Copy `.env.example` to `.env.local` and fill in Firebase web app settings.
4. Run `npm run dev` and open http://localhost:3000.

## Firebase setup
1. Create a Firebase project.
2. Add a Web App in Project settings.
3. Copy its config values into `.env.local`.
4. Create Firestore and Storage.
5. Deploy `firestore.rules` and `storage.rules` using Firebase CLI.

## Important security note
The included rules are a starter baseline, not a complete production security review. Admin roles must only be assigned through a trusted server-side process. Do not let public clients assign themselves admin roles. Add schema validation, moderation functions, rate limiting, audit logging and tests before launch.

## Current status
This is a starter implementation. Search filters, authentication screens, listing submission, admin moderation, payment plans, multilingual content and production deployment are not yet implemented.
