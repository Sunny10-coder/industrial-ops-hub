# Changelog

## 1.0.0

Version `1.0.0` matches `package.json` and `app.json`. This is the current Expo MVP on `main`.

- Single-screen Expo app (`App.tsx`) for web, Android, and iOS, registered from `index.ts`.
- Demo role gate for System Admin, Manager, Assistant Manager, Safety Officer, Supervisor, and Engineer, with navigation limited by role.
- Home hub with module cards.
- Safety observations: create, list, detail, status flow from Draft through Closed, reopen, appeals with evidence references, a text photo note, and a status count chart. Seeded with three records.
- Workforce: Morning, Afternoon, and Night schedule cards with yellow, orange, and cyan accents, attendance check-in, and leave requests (Annual, Sick, Comp-Off, Emergency). Seeded attendance and leave rows are included.
- Reports snapshot for open observations, in-progress observations, and attendance rate. PDF and Excel buttons are present and do not export a file.
- Settings for the active role, a session-only email alert switch, and recent in-app notifications.
- Responsive shell: sidebar and Sign out at width 960 and above, bottom navigation below that.
- `.env.example` placeholders for a future Supabase URL and anon key. The app does not read them.
