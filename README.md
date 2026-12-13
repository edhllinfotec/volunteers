# EDHLL Volunteer Sign-Up

Public sign-up page for El Dorado Hills Little League volunteer shifts.

- Live page: https://edhllinfotec.github.io/volunteers/
- Mass send-out links: `?src=league` (all shifts) or `?type=Tryout`
- Team links: `?team=<team-name-slug>`, for example `?team=aaa-river-cats`

This repo holds only the static page. All data stays in the league's Google Sheet and is reached through the
Apps Script web app (`doPost`). The page sends requests with `credentials: 'omit'`, so parents signed into
several Google accounts at once are not affected.

**Do not edit `index.html` by hand.** It is generated from `apps_script/volunteer_portal/VolunteerPortal.html`
in the private `sports_connect_sync` repo:

```
uv run python build_volunteer_site.py --api-url https://script.google.com/macros/s/<DEPLOYMENT_ID>/exec
```
