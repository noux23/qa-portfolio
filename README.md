# QA Practice Portfolio

Manual testing practice against [saucedemo.com](https://www.saucedemo.com/) — a demo e-commerce site with six test user profiles.

## What's here

- [`test-cases.md`](test-cases.md) — 12 manual test cases covering login, catalogue, cart and checkout
- [`bug-reports.md`](bug-reports.md) — defect reports with steps, expected vs actual, severity
- [`notes/exploration.md`](notes/exploration.md) — per-user exploration notes
- [`screenshots/`](screenshots/) — evidence for reported defects
- `tests/` — Playwright (Python) automation (in progress)

## Summary

| Result | Count | Cases |
|---|---:|---|
| Pass | 5 | TC-01, TC-02, TC-10, TC-11, TC-12 |
| Fail | 6 | TC-03, TC-04, TC-06, TC-07, TC-08, TC-09 |
| Re-verify | 1 | TC-05 (`performance_glitch_user` load time) |

> Different behaviour per demo user profile is by design (the username selects the fixture). Defects are reported inside each profile only.

## Environment

- Browser: Chrome (desktop), Windows 11 / Linux
- Site: https://www.saucedemo.com/ (demo fixture, no real data)
