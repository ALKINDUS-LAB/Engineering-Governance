# ALKINDUS LAB 1188 — Engineering Governance

**Version:** 1.0  
**Status:** Active  
**Scope:** Engineering rules for ALKINDUS LAB applications.

## Operating Rules

- One canonical GitHub repository per application.
- `hamiouiReda` owns the organization; `shikamaru1988` develops.
- All application changes go through Pull Requests.
- Production releases require G1–G9 approval.
- Never commit secrets, credentials, client data, or production data.
- Keep UAT and production environments and data isolated.

## Policy Index

| Document | Purpose |
|---|---|
| [Release Policy](RELEASE-POLICY.md) | Branch flow, release gates, rollback |
| [ADR-001](decisions/ADR-001-github-organization.md) | Organization and ownership |
| [ADR-002](decisions/ADR-002-three-branch-workflow.md) | Three-branch workflow |
| [ADR-003](decisions/ADR-003-cloudflare-hosting.md) | Hosting decision |
| [PR Template](templates/PR-TEMPLATE.md) | Required PR review checklist |
| [Node CI Template](templates/ci-node-app.yml) | CI workflow for application repos |
| [Governance CI](.github/workflows/ci-governance.yml) | Secret & Markdown checks for this repo |
