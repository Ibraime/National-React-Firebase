# National-React

**Group project** (March 2022), made by a cross-country team of students: a progressive web app built with **React** and **Firebase** that helps people new to Gran Canaria find well-known places to visit, with a focus on places that work towards the UN Sustainable Development Goals.

<p>
  <img src="docs/screenshots/home.jpg" alt="Home screen" width="200">
  <img src="docs/screenshots/map.jpg" alt="Map with a place's popup" width="200">
  <img src="docs/screenshots/details.jpg" alt="Place details" width="200">
</p>

## What it does

- **Map of places** (Leaflet + OpenStreetMap) centred on Las Palmas de Gran Canaria. Each marker opens a popup with a photo and a link to the place's page; a button flies the map back to the start.
- **Place pages** with a photo carousel, how the place contributes to sustainability, a description and a "Start Route" button that opens the route in Google Maps.
- **Accounts** with Firebase Authentication: register (username, email, password and a profile picture) and log in with the username or the email. The forms validate as you type and show toast notifications. Guests can use the map and the place pages.
- **Comments** on each place and a **live chat** between logged-in users, both updated in real time from Cloud Firestore.
- Mobile-first layout with a bottom navigation bar; installable as a PWA (service worker from Create React App).

<p>
  <img src="docs/screenshots/login.jpg" alt="Log in form" width="200">
  <img src="docs/screenshots/comments.jpg" alt="Comments on a place" width="200">
  <img src="docs/screenshots/chat.jpg" alt="Live chat" width="200">
</p>

## My part

The Leaflet map (markers, popups, the "back to start" button and the start animation), the login and register forms with their validation and toast notifications, the home screen, the seven places and the styling of the contact and info pages.

## Tech

React 17, React Router 6, Firebase 9 (Authentication and Cloud Firestore), React Leaflet, react-alice-carousel, react-toastify, Sass modules, Create React App 5.

## Status and screenshots

The app no longer works as it is: the original Firebase project is no longer maintained and its Storage images don't load, so running it again needs a new Firebase project (or the emulators). Known bugs in the code: the map's "Show more" links point to place IDs `0`–`3`, which don't exist in the database; the login and register validation fails when a CSS module class name contains a `+` (it needs `CSS.escape`); and comment dates always show the current date (`Date(...)` without `new`).

The screenshots were taken from a local copy running against the **Firebase emulators**, with the team's place descriptions and invented users, comments and chat messages. Images that lived in Firebase Storage were replaced with local placeholders, except the Fat Frank photo, which is in the repository.

## Documentation

The full documentation (developer manual, database and prototype) is in the [`Documentation`](../../tree/Documentation) branch.

> Migrated from my previous GitHub account, asoret717, which I lost access to.
