## Summary

What changed, and which screen or file it touches.

## How to run it

- [ ] `npm install`
- [ ] `npx tsc --noEmit`
- [ ] Walked through the changed screen on web (`npm run web`) or a device

## Checks

- [ ] Role navigation still matches the map in `App.tsx` for any role this change affects
- [ ] Observation status changes still follow Draft → Submitted → Assigned → Open → In Progress → Closeout → Verification → Closed, including Reopened
- [ ] New buttons have a handler. The Reports export buttons are still inert unless this PR is the one that wires them
- [ ] No secrets, `.env` files, or real API keys

## Notes for review

Codex does a first-pass review of every pull request before the maintainer reviews it. Call out anything that review should look at twice.
