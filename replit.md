# React + Firebase App

## Overview
A React + Vite single-page application with Firebase and React Router.

## Tech Stack
- **React 18** + **Vite 5**
- **React Router v6** — client-side routing
- **Firebase 10** — Auth, Firestore, Storage
- **Port 5000** — dev server

## Project Structure
```
src/
  main.jsx          # Entry point — mounts BrowserRouter + App
  App.jsx           # Route definitions
  firebase.js       # Firebase init — exports auth, db, storage
  index.css         # Global styles
  pages/            # One file per route
  components/       # Shared UI components
  hooks/            # Custom React hooks
  context/          # React context providers
```

## Firebase Configuration
Firebase credentials are loaded from environment variables. Copy `.env.example` to `.env` and fill in your project values:
```
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=
VITE_FIREBASE_PROJECT_ID=
VITE_FIREBASE_STORAGE_BUCKET=
VITE_FIREBASE_MESSAGING_SENDER_ID=
VITE_FIREBASE_APP_ID=
```

## Running
```bash
npm run dev
```

## User Preferences
- Split code into pages/, components/, hooks/, context/ folders
- Use named exports for components where possible
- Keep firebase.js as the single Firebase init file
