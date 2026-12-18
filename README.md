# HomeOS — Phases 1–5

A local smart-home simulator with virtual devices and sensors.

## Start on Windows

Clone or download the repository and open PowerShell in the folder containing requirements.txt.

    python -m venv .venv
    .\.venv\Scripts\python.exe -m pip install -r requirements.txt
    .\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload

Python 3.10 or newer is required. If python is unavailable, use the full path to your Python executable.

Open http://127.0.0.1:8000. On first visit, create the administrator with a password of at least 12 characters. There are no default credentials. Keep PowerShell open. Stop with Ctrl+C.

## Existing installation

Stop the old server first. Back up its smart_home.db, then copy that database into the extracted project folder before starting Phase 4 if you want to retain your latest devices, tariff, events and routines. A new database is created automatically if none exists. Keep a separate backup of any existing database. Database files are intentionally excluded from this repository.

## Features

- Phase 1 — device control, simulated sensors, built-in automation and activity history.
- Phase 2 — filters, estimated energy analytics, tariff, CSV export and recommendations.
- Phase 3 — daily schedules, IF/THEN routines, temperature preset and multiple conditions.
- Phase 4 — administrator setup, login and logout, admin/user roles, user creation, security audit and API validation.
- Phase 5 — colorful dashboard, light/dark themes, multicolor charts, and customizable home scenes.

Admins manage users, routines, sensors, settings and reset. Users can view the dashboard and control devices. Both roles can view energy and activity data. Security audit records mutation attempts and response status without storing passwords.

## Security notes

Passwords use salted scrypt hashes. Sessions use random tokens stored as hashes, expire after eight hours and use HttpOnly, SameSite=Strict cookies. Mutating requests require the X-HomeOS-Request: 1 header and reject cross-origin browser requests. Login attempts are rate limited per client in the running process. Host names default to localhost, 127.0.0.1 and ::1.

Keep this demo on localhost. For an HTTPS deployment, configure HOMEOS_SECURE_COOKIE=1 and HOMEOS_ALLOWED_HOSTS with comma-separated hostnames. Use a properly configured HTTPS reverse proxy and a single worker. This project has no production deployment hardening.

If an administrator forgets the password, stop the server and run:

    .\.venv\Scripts\python.exe -m app.reset_admin

This requires local access to the database and revokes that administrator's sessions.

## Automation and data

Schedules use server local time and run during the matching minute. Missed schedules are not replayed. Sensor routines trigger when the combined condition becomes true, including on startup or enable. Create a separate OFF routine when needed. Built-in rules run on sensor or switch updates. Avoid competing routines for the same device. Reset disables saved routines and turns devices off.

Device states, events, tariff, routines and accounts persist in SQLite. Sensor readings and built-in switches reset on restart. Energy and bill figures are estimates. Charts require internet access for Chart.js.

## Tests

    .\.venv\Scripts\python.exe -m unittest discover -s tests -v

Tests use temporary databases.

## Scenes and themes

Use Home scenes to apply Evening glow, Focus time or Lights out. Administrators can create, edit and delete scenes. Users can apply saved scenes. Each device can be left unchanged, switched on or switched off. Scenes persist in SQLite. The theme button saves your light/dark preference in the browser.


## Hosting on Render

HomeOS runs a FastAPI server, a background automation loop and SQLite. A static Netlify deployment alone cannot run this application.

1. In Render, create a **Web Service** connected to this GitHub repository.
2. Select Python and the main branch. Leave the root directory empty.
3. Set the build command to `pip install -r requirements.txt`.
4. Set the start command to `uvicorn app.main:app --host 0.0.0.0 --port $PORT --proxy-headers --forwarded-allow-ips="*"`.
5. Set `HOMEOS_SECURE_COOKIE=1` for the HTTPS service. Render's service hostname is automatically allowed.
6. For persistent accounts, routines and history, attach a persistent disk on a paid service, mount it at `/var/data`, and set `HOMEOS_DB_PATH=/var/data/smart_home.db`.
7. Deploy and open the Render HTTPS URL. Create the first administrator immediately before sharing the URL.

Without a persistent disk, SQLite changes can disappear on restart or redeploy. Sleeping services cannot reliably run schedules while asleep. Use a single instance and worker. Only trust forwarded headers when traffic reaches the server through your trusted hosting proxy.

See [Render's FastAPI guide](https://render.com/docs/deploy-fastapi) and [persistent disk documentation](https://render.com/docs/disks).
