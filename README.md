# Athar Volunteer Operations System

Athar is a bilingual, browser-only educational prototype for organizing a small volunteer initiative using fictional data.

## What can be tried

- Volunteer directory with skills
- Task creation, assignment, and visible status transitions
- Fictional hour logging and dashboard totals
- Community-need tracking and status updates
- CSV export, activity log, reset-to-seed data, and responsive RTL/LTR UI
- Coordinator, Volunteer, and Viewer role-aware interface examples
- Security and privacy panel explaining why this is not production authorization

## Run locally

```bash
python3 -m http.server 3000
```

Open `http://localhost:3000` and select `index.html`.

## Scope and privacy boundary

The prototype stores fictional demo data in browser `localStorage`. It has no server authentication, server-side authorization, database, real beneficiary records, or production security claim. The role switcher is a UI teaching aid, not an access-control mechanism.

## Documentation

- [`docs/system-design.md`](docs/system-design.md) — problem, stakeholders, requirements, use cases, architecture, and data model
- [`docs/security-privacy.md`](docs/security-privacy.md) — threat model, privacy boundary, and mitigations
- [`docs/testing-evidence.md`](docs/testing-evidence.md) — executed static and interactive checks
- [`docs/field-validation-and-learning.md`](docs/field-validation-and-learning.md) — consented feedback protocol, learning axes, and honest evidence boundary

## Attribution

Ali Faisal defined the direction, problem framing, learning goals, user-facing requirements, documentation requirements, and review criteria. Implementation was completed with tool-assisted development and is kept readable for inspection and continued learning. This is an educational portfolio project, not a production service.

[Portfolio repository](https://github.com/ali1nfosec/ali-faisal-portfolio)
