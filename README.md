# SmartCare Hospital

SmartCare Hospital is a responsive hospital operations and patient monitoring web application designed for hospital administrators. It brings patient records, appointment scheduling, live emergency alerts, sensor analytics, device management, staff administration, and compliance auditing together in a unified workspace.

## Administrator Sign In

Access to the application is restricted to the administrator account.

| Credential | Value |
| --- | --- |
| **Username / Admin ID** | `demo.admin` |
| **Password** | `Admin@12345` |

Alternative accepted administrator IDs: `DEMO-ADM` and `demo.admin@smartcare.example`.

> Note: Staff accounts created inside the application are for organizational records and role management; only the administrator can sign in to this hosted demo.

## Capabilities

- **Executive Dashboard** — At-a-glance operational status with active emergencies, connected devices, pending appointments, date/time, and one-click shortcuts to common tasks.
- **Patient Management** — Searchable patient directory, streamlined registration with automatic patient ID assignment, and comprehensive patient profiles containing demographics, contact details, registered address, assigned doctor, appointment history, latest sensor readings, and emergency history.
- **Appointment Scheduling** — Create and monitor patient visits with doctor, department, schedule, reason, and status tracking.
- **Live Emergency Monitoring** — Real-time alert feed driven by device readings, with acknowledge and resolve workflows and automatic refresh.
- **Emergency History & Audit Trail** — Chronological record of every alert, status change, and administrative action. Credentials and device keys are never written to the audit log.
- **Patient Location** — Displays only device-reported coordinates; registered home addresses are never shown as live positions.
- **Sensor History & Analytics** — Visual trends for temperature, heart rate, and emergency status over time.
- **Hardware Device Management** — Device registration, heartbeat-based connection status, and API key generation for sensor data ingestion (`POST /api/hardware/sensor-data`).
- **Staff & Role Administration** — Administrator-controlled staff directory with role-based permission definitions.
- **Profile & System Settings** — Password management, monitoring threshold configuration, sensor simulator, and demo dataset controls.

## Architecture & Deployment

The application is a client-side browser demo hosted via GitHub Pages from the repository root. Data is simulated in the browser session and resets on reload; no server, database, or backend authentication service is connected.

To publish updates, commit changes to `index.html` on the `main` branch. GitHub Pages automatically serves the updated site at:

`https://manoranjith-stack.github.io/smartcare-hospital/`

## Security Notice

This is a demonstration environment. The administrator username and password are embedded in the client-side application and are visible to anyone inspecting the published source. Do not use this demo with real patient information or as a production system. A production deployment requires server-side authentication, role enforcement, encrypted storage, and HTTPS.
