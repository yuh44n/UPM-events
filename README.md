# UPM Events

Campus event management, polls, and club platform built with **Vue 3**, **Vite**, **Tailwind CSS**, **Firebase**, and **Cloudinary**.

## Features

- **Authentication:** User login and registration with Firebase Auth and protected routes.
- **Events Feed & Details:** Browse, filter, view details, comment, and track attendance on campus events.
- **Polls & Voting:** Participate in campus polls (`PollsView`).
- **Club Admin Dashboard:** Create new events with image uploads (Cloudinary) and manage club activities (`/admin`, `/create-event`).
- **Notifications:** In-app notification panel for updates.

## Tech Stack

- **Frontend:** Vue 3 (`<script setup>`), Vue Router 5, Vite 8
- **Styling:** Tailwind CSS 4, Lucide Vue Next icons
- **Forms:** VeeValidate + `@vee-validate/rules`
- **Backend / Media:** Firebase (Auth & Firestore), Cloudinary (unsigned uploads)

## Routes

| Path | View | Auth Required |
|---|---|---|
| `/` | `HomeView` | Yes |
| `/login` | `LoginView` | No |
| `/register` | `RegisterView` | No |
| `/polls` | `PollsView` | Yes |
| `/event/:id` | `EventDetailView` | Yes |
| `/admin` | `AdminClubView` | Yes (club) |
| `/create-event` | `CreateEventView` | Yes (club) |

## Getting Started

```bash
npm install
npm run dev
```

Build for production:

```bash
npm run build
npm run preview
```

## Notes

- Configure Firebase settings in `src/firebase/config.js` and Cloudinary preset details in `src/composables/useCloudinary.js`.
- Make sure Firestore security rules and Cloudinary unsigned upload preset restrictions are properly configured before public deployment.
