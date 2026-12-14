# Industrial Ops Hub

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Industrial Ops Hub is a mobile and web demo for people who run safety and warehouse shifts. You pick a role, then record safety observations, check employees in, request leave, and read a short operations snapshot. The screens run from seed data held in memory for the session.

It is one Expo app for the browser, Android, and iOS. Plant supervisors, safety officers, and engineers can click through the workflows without a server account.

## Features

These are the behaviors implemented in `App.tsx` today.

- **Demo role gate.** Six roles: System Admin, Manager, Assistant Manager, Safety Officer, Supervisor, and Engineer. Choosing a role and pressing Enter Hub opens the shell. Sign-in is the role picker.
- **Role-based navigation.** Each role sees a fixed set of modules:
  - System Admin and Manager: Home, Safety, Workforce, Reports, Settings
  - Assistant Manager and Supervisor: Home, Safety, Workforce, Reports
  - Safety Officer: Home, Safety, Reports
  - Engineer: Home, Safety, Workforce
- **Home hub.** A card grid links to the modules that role can open.
- **Safety observations.** Create a draft with title, area, assignee, severity (Low, Medium, High), and an optional photo note. List and open records. Move a record along Draft → Submitted → Assigned → Open → In Progress → Closeout → Verification → Closed. Reopen a closed record, which returns it to Open on the next step. File an appeal with a reason and an evidence reference. An appeal on a closed record marks it Reopened. A status chart counts the records currently in memory.
- **Workforce.** Schedule cards for Morning, Afternoon, and Night, tinted yellow (`#F9D549`), orange (`#F5973A`), and cyan (`#39D4E6`). Check an employee in. The attendance rate is the share of seeded rows already checked in. Submit a leave request as Annual, Sick, Comp-Off, or Emergency. New requests stay Pending. The list can also show an Approved row from the seed data.
- **Reports.** Snapshot of open observations, in-progress observations, and the attendance rate. PDF and Excel buttons are on the screen and do not run an export yet.
- **Settings.** Shows the current role, an email-alert switch stored only in the session, and the latest notifications raised by actions in the app.
- **Responsive shell.** At a window width of 960 or wider, a sidebar holds navigation and Sign out. Narrower widths use a bottom nav. Sign out is only in the sidebar.
- **Seed data.** Three observations, three attendance rows, and two leave requests are present on first load so the UI is filled without a backend.

## Tech stack

| Piece | In this repo |
| --- | --- |
| App framework | Expo SDK `~57.0.20` (`package.json`) |
| UI | React `19.2.3`, React Native `0.86.3`, React Native Web `~0.21.0` |
| Language | TypeScript `~6.0.3`, `strict` in `tsconfig.json` |
| Entry | `index.ts` registers `App.tsx` |
| Config | `app.json` (name `industrial-ops-hub`, version `1.0.0`, portrait, tablet supported on iOS) |
| State | React `useState` in `App.tsx`. No router, database client, or test runner |

Expo is the stack for this MVP so one TypeScript project can run on the web and in Expo Go. The app does not call Supabase. `.env.example` only reserves `EXPO_PUBLIC_SUPABASE_URL` and `EXPO_PUBLIC_SUPABASE_ANON_KEY` for a later client.

## Prerequisites

- Node.js and npm. Dependencies were installed and `npx tsc --noEmit` was run with Node.js 22.24.0 and npm 10.9.9.
- A browser for `npm run web`
- For a device: the Expo Go app, or an Android emulator / iOS Simulator. `npm run ios` needs macOS

## Install

```bash
npm install
```

The app starts without an env file. To keep a local copy of the placeholders:

```bash
cp .env.example .env
```

`.env` is gitignored. Do not commit real keys. The running app does not read those variables yet.

## Run

Start the Expo dev server:

```bash
npm start
```

Then press `w` for web, `a` for Android, or `i` for iOS.

Or start a target directly:

```bash
npm run web
npm run android
npm run ios
```

`package.json` scripts:

| Script | Command |
| --- | --- |
| `start` | `expo start` |
| `web` | `expo start --web` |
| `android` | `expo start --android` |
| `ios` | `expo start --ios` |

There is no production build script and no test script. Check types with:

```bash
npx tsc --noEmit
```

## Usage

1. Open the app and choose a role. Manager is selected by default. Press **Enter Hub**.
2. On Home, open a module card. The sidebar or bottom nav lists the same modules.
3. In Safety, fill title, area, and assignee, then **Create Draft**. Select the row and press **Move to …** to advance the status. Add an appeal with both reason and evidence.
4. In Workforce, press **Check In** on an employee. Pick a leave type and date, then **Request Leave**. The new row is stored as Pending for "Current User".
5. In Reports, read the three snapshot figures. The export buttons do not download a file.
6. On a wide window, **Sign out** in the sidebar returns to the role gate. Reload the page or app to reset seed data. Edits are not saved.

## Roadmap

The next work, in the order the code suggests:

1. Keep observations, attendance, leave, and notifications after a reload. The Supabase placeholders in `.env.example` are the reserved place for that client.
2. Attach a real photo. The safety form stores a text note only.
3. Apply each role to actions, not only to which modules appear. Anyone who can open a module can use every control on it.
4. Make the Reports PDF and Excel buttons produce a file from the snapshot already on screen.
5. Add a test script and a workflow that runs `tsc` on pull requests. None exists in this repo today.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Codex does a first-pass review of every pull request before the maintainer reviews it.

## Security

See [SECURITY.md](SECURITY.md) for supported versions and private vulnerability reports.

## License

[MIT](LICENSE). Copyright (c) 2026 Sabith Salim.
