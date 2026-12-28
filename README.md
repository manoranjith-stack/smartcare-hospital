# SmartCare Hospital

A responsive, single-file hospital management web application preview with patient records, appointments, live emergency monitoring, hardware device management, staff administration, and audit logging.

## Administrator Login

Only the administrator account can sign in. Newly created staff accounts cannot log in to this static preview.

| Field | Value |
| --- | --- |
| **Username / Admin ID** | `demo.admin` |
| **Password** | `Admin@12345` |

Alternative accepted IDs: `DEMO-ADM` and `demo.admin@smartcare.example`.

## Project Description

SmartCare Hospital brings the core workflows of a hospital monitoring workspace into one browser-based interface:

- **Dashboard** — welcome summary, live status strip (active emergencies, connected devices, pending appointments), date/time and admin-only notice, and one-click Quick actions.
- **Patients** — searchable and filterable patient directory, automatic patient ID generation on registration, and detailed patient profiles with personal information, registered address, assigned doctor, latest sensor reading, last reported location, appointment history, and emergency history.
- **Appointments** — create and track patient visits with doctor, department, date/time, reason, and status.
- **Emergency monitoring** — live alert cards fed by device readings, with acknowledge and resolve actions; auto-updates while the page is open.
- **Emergency history & Audit logs** — complete timeline of alerts, status changes, and user actions (passwords and API keys are never logged).
- **Patient location** — displays only coordinates actually reported by a device; registered home addresses are never plotted as live positions.
- **Sensor history** — temperature, heart rate, and emergency status trends rendered on charts.
- **Hardware devices** — register devices, view connection status based on the last heartbeat/reading, and generate device API keys for the simulated data endpoint (`POST /api/hardware/sensor-data`).
- **Staff accounts** — administrators can add staff members (doctor, nurse, receptionist, etc.); role-based permissions are retained in the UI.
- **My profile & Settings** — change password, configure monitoring thresholds, run the sensor simulator, and load or clear demo data.

## How It Works

- Everything lives in a single `index.html` (HTML + CSS + vanilla JavaScript).
- It is a **static front-end preview**: data is simulated in the browser's memory and resets when the page is reloaded. There is no server, database, or real authentication backend.
- It is published with GitHub Pages directly from this repository's root `index.html`.

## Running Locally

Open `index.html` in any modern browser, or serve the folder locally (for example `python -m http.server`) and visit `http://localhost:8000`. Sign in with the administrator credentials above.

## Deploying on GitHub Pages

1. In this repository, go to **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch `main` and folder `/ (root)`, then **Save**.
4. After a short wait the site is live at `https://manoranjith-stack.github.io/smartcare-hospital/`.

## Security Notice

This project is a **demo preview only**. The administrator username and password are hardcoded in `index.html` and therefore visible to anyone who views the page source or this public README. Do not use it with real patient data or as a public production system; a real deployment requires server-side authentication, role enforcement, encrypted storage, and HTTPS.
