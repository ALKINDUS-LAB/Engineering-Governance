# Release Policy

**Version:** 1.0

## Branch Flow

- No direct commits to `main`, `uat`, or `dev`.
- No `release/*` branch.
- Tag the exact `main` commit intended for production (`vX.Y.Z`).
- Use one authoritative deployment trigger.
- Record the deployed commit SHA and tag.

## G1–G9 Go/No-Go Checklist

| Gate | Required condition |
|---|---|
| G1 — Scope | PR describes the change, impact, and acceptance criteria. |
| G2 — Review | PR reviewed and approved by an authorized reviewer. |
| G3 — CI | Lint, build, and required tests pass. |
| G4 — Secrets | Gitleaks scan passes; no secrets committed. |
| G5 — Security | Trivy scan passes; no unaccepted HIGH/CRITICAL findings. |
| G6 — Data | No client/production data exposed; migrations reviewed. |
| G7 — UAT | UAT validation completed using isolated UAT data and config. |
| G8 — Rollback | Previous deployable version identified; rollback checked. |
| G9 — Release | PR to `main` merged, tag created, deploy and smoke test verified. |

**NO-GO:** Any failed or unverified gate blocks production release.

## Rollback Procedure

1. Stop or disable the faulty deployment if causing ongoing damage.
2. Identify the last known-good production tag and deployed commit SHA.
3. Redeploy that exact version using the documented hosting procedure.
4. Verify health, authentication, critical routes, and essential flows.
5. For database migrations, verify backward compatibility before rolling back schema.
6. Record the incident, rollback commit/tag, and verification result.
7. Reopen release only after fixing the defect and revalidating G1–G9.
