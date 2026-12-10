LLANGENNECH & BRYN — LITTER PICKING APP PROTOTYPE

This version focuses only on litter picking:
- Public-facing map of submitted litter-pick reports (OpenStreetMap tiles).
- Report form with date, area, bag count, volunteer count, notes and up to five photos.
- Optional current-location capture when the volunteer allows browser location access, or manually drop a pin on the map.
- Recent reports and simple impact totals.

IMPORTANT: THIS IS A FRONT-END PROTOTYPE, NOT A LIVE PUBLIC SERVICE.
Reports are saved in local browser storage on the device used to submit them. They are NOT uploaded to a shared server and cannot yet be seen by other people. The sign-in screen is illustrative only; it does not authenticate volunteers. Do not use this prototype for real member accounts or sensitive information.

To make the intended public/private arrangement real, the next build needs:
1. A backend/database shared by all users.
2. Real volunteer sign-in and administrator approval.
3. Public read-only access to approved reports, photos and map pins.
4. Authenticated volunteer-only report creation.
5. Image storage, moderation/removal controls, backups and privacy/retention rules.
6. Map location review before publishing; volunteers should avoid photographing identifiable people, car registration plates or private property details.

Preview: extract the ZIP and open index.html. The map requires an internet connection for OpenStreetMap tiles and Leaflet. Geolocation requires browser permission and a secure HTTPS deployment (or localhost).
Install: once deployed to HTTPS, open in Android Chrome and choose Install app / Add to Home screen.
