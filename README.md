# Sangeet & Ankush · Baby Shower Invite

A single-page digital invitation: envelope opening, scratch-to-reveal date, countdown, venue, schedule, FAQ and RSVP.

## Editing details
All event details live in the `CONFIG` block near the bottom of `index.html` (time, venue address, RSVP deadline, schedule, FAQ, contact line).

## RSVP backend
The RSVP form works today but only remembers the answer on the guest's own device.
To collect responses, set `CONFIG.rsvpEndpoint` to a URL that accepts a `POST` with a JSON body
(sent as `text/plain` to avoid CORS preflight, so Google Apps Script, Formspree, a Cloudflare Worker, etc. all work):

```json
{ "name": "Priya Sharma", "attending": "yes", "message": "…", "submittedAt": "2026-12-18T12:00:00.000Z", "page": "https://…" }
```

Return any 2xx status for success; anything else shows the guest a "please try again" message.

## Hosting
Static files only (`index.html` + `assets/`), served by GitHub Pages.
