# Safe Learners Australia

A modern **driving school website** for Safe Learners Australia. Students can book driving
lessons, and instructors can manage their schedules, payments, and learner progress through
dashboards. Hosted on **Firebase** (Hosting + Firestore).

## Features

- **Lesson booking** for learner drivers
- **Instructor profiles** and availability
- **Dashboards** for managing schedules, payments, and learner progress
- Responsive single-page site

## Tech Stack

- **Frontend:** HTML, CSS, JavaScript (TypeScript build → `index.js`)
- **Hosting / Backend:** Firebase Hosting + Cloud Firestore

## Project Structure

```
index.html        Main page
index.js          Compiled site script (from TypeScript)
index.js.map      Source map
images/           Image assets (hero, instructor photos, etc.)
404.html          Not-found page
firebase.json     Firebase Hosting/Firestore config
firestore.rules   Firestore security rules
storage.rules     Storage security rules
tsconfig*.json    TypeScript config
package.json      Dependencies / build scripts
```

## Local Development

```bash
npm install
# Serve locally with the Firebase emulator
firebase emulators:start
# Deploy
firebase deploy
```
