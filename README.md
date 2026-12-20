# FitPilot MVP — iPhone-ready PWA

A responsive, no-dependency browser prototype for personal trainers. It now includes an iPhone-friendly layout, bottom tab navigation, safe-area spacing, a web app manifest, app icons and a small offline app-shell service worker.

## Test on an iPhone
1. Host this folder on an HTTPS website (for example, a Vercel static deployment). Service workers and PWA installation do not work from a `file://` URL.
2. Open the HTTPS URL in **Safari** on the iPhone.
3. Tap **Share** → **Add to Home Screen** → **Add**.
4. Launch FitPilot from the new Home Screen icon.

## Run locally
Open `index.html` in a modern browser to test the responsive interface. For PWA/service-worker testing, serve this folder from `localhost` or HTTPS rather than opening the file directly.

## Included
- Dashboard with client, revenue, pending-payment and workout counts
- Client create/edit/delete/search
- Workout and nutrition plans
- Progress logs, payment tracking and daily attendance
- Trainer settings and JSON data export
- Mobile bottom navigation and touch-friendly controls
- iPhone safe-area support and home-screen metadata
- PWA manifest, app icons and offline app-shell cache
- Browser localStorage persistence

## Important limitations
This is still a front-end prototype, not a production multi-tenant SaaS or native iOS App Store app. Data stays in the current browser on the current device. There is no login, cloud sync, server-side authorization, payment gateway, automated messaging or privacy/security review. Offline caching covers the app shell, not cross-device data sync. Do not store sensitive client health information or rely on this prototype as the only copy of business records.

## Production next steps
1. Create a Supabase project and add authentication.
2. Create tenant-scoped tables and enforce Row Level Security.
3. Deploy to HTTPS and test Add to Home Screen on real iPhones.
4. Add secure payment processing and verified server-side webhooks.
5. Add consent, privacy policy, data export/deletion, backups and security testing.
