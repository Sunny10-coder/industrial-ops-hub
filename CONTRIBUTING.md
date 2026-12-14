# Contributing to Industrial Ops Hub

Thanks for helping with this Expo demo. The app code lives in `App.tsx`. `index.ts` only registers that component.

## Set up

1. Install Node.js and npm. The known-good setup for this repo is Node.js 22.24.0 and npm 10.9.9, which installed the lockfile and passed `npx tsc --noEmit`.
2. Clone the repository and install dependencies:

   ```bash
   git clone https://github.com/Sunny10-coder/industrial-ops-hub.git
   cd industrial-ops-hub
   npm install
   ```

3. Start the dev server and open web:

   ```bash
   npm start
   ```

   Press `w`, or run `npm run web`. `npm run android` and `npm run ios` use the same Expo server for a device or simulator. iOS needs macOS.

4. Copy `.env.example` to `.env` only if you are working on a future backend client. The current app does not read those variables. `.env` is gitignored.

## Branch

Branch from `main`. Use a short name that says what the change does, such as `fix-mobile-sign-out` or `docs-shift-hours`.

## Check your change

`package.json` has no test script. Before you open a pull request, run the typecheck:

```bash
npx tsc --noEmit
```

Also walk through the screen you changed: role gate, the module for at least two roles, and both a wide window (960px and up, sidebar) and a narrow window (bottom nav).

## Open a pull request

1. Push your branch and open a pull request against `main`.
2. Fill in `.github/PULL_REQUEST_TEMPLATE.md`.
3. Link an issue when one exists.

**Codex does a first-pass review of every pull request before the maintainer does.** That pass looks for regressions in the role-to-module map, the observation status flow, and controls that render without a handler. Address that review, then the maintainer reviews the pull request.

## Reporting bugs and ideas

Use the templates in `.github/ISSUE_TEMPLATE` for bug reports and feature requests. Security reports go through [private vulnerability reporting](SECURITY.md), not a public issue.
