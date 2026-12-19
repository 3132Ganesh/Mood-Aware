# 🌿 MoodAware — Habit, Routine & Wellness Tracker

A mobile-first web app for tracking daily habits and routines. Log check-ins, record screen time and activity, and get insights that nudge you back on track when your day drifts.

**Live demo:** https://ganesh-moodawareapp.onrender.com

## What it does

- **Habit & routine tracking** — daily check-ins for routine completion, mood, screen time, and physical activity.
- **Usage signals** — screen time recorded per day; step counting and sleep windows inferred from device motion instead of phone SDKs.
- **Insights that prompt action** — screen time and activity are correlated with mood and sleep, and the app surfaces alerts and suggestions (for example, reducing screen time) so you can adjust rather than just observe.
- **AI goal roadmaps** — generate a step-by-step plan toward a goal using the OpenAI API.
- **Mood garden** — a plant that levels up with your check-in streaks, with watering/sun actions and animations.
- **Guided breathwork** — 4-4-4-4 box breathing, 4-7-8, and resonant breathing, with a 432Hz chime generated on the fly via the Web Audio API.
- **Voice journaling** — speech-to-text check-ins via the Web Speech API.
- **Future self capsules** — write an uplifting note on high-energy days; it's delivered to you on low days.
- **Privacy by design** — scrypt password hashing, session cookies (httpOnly, sameSite), and every record scoped to its user.

## Tech stack

- **Frontend:** React 18, TypeScript, Vite, Tailwind CSS, Framer Motion, Recharts, Lucide, Wouter
- **Backend:** Node.js, Express, TypeScript, Passport.js (local email/password), express-session, OpenAI SDK
- **Database:** PostgreSQL (production) / SQLite / in-memory (dev), Drizzle ORM
- **Mobile:** Capacitor (Android build); the web build is responsive and runs in mobile browsers

## Getting started

```bash
git clone https://github.com/3132Ganesh/Mood-Aware.git
cd Mood-Aware
npm install
cp .env.example .env   # fill in DATABASE_URL, SESSION_SECRET, and optionally OPENAI_API_KEY
npm run db:push       # create tables
npm run dev           # http://localhost:5000
```

Production build: `npm run build && npm start`
Android: `npm run build:android && npm run android:sync && npm run android:open`

## Status

Active development — features and the data model may change. Accounts are isolated; there are no social or sharing features yet.

## License

MIT
