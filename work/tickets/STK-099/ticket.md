# STK-099: Record each release in the org-admin-api release log

| Field | Value |
|---|---|
| State | BACKLOG |
| Priority | P3 |
| Size | XS |
| Areas | security |
| Depends on | org-admin-api ADM-034, ADM-037 (MERGED) |
| Needs Ming | Register app `stoktok` in org-admin-api (an app row only; stoktok sign-in stays on Supabase Auth) and issue its `releases` credential as `MMLABS_RELEASE_CREDENTIAL` in the `release` Environment |
| Attempts | 0 |
| Created | 2026-12-07 |
| Claimed by | — |
| PR | — |

## Goal
Every stoktok release (web + worker images) is recorded in the org-admin-api release log, so it appears with
the other mmlabs apps on the admin-pan Releases screen.

## Scope reference
- org-admin-api `docs/release-log.md` (App write, changes from merged PRs, copy-paste workflow step).
- Same job as org-admin-api / simap / ricotdin `release.yml` → `release-log` + `.github/scripts/release_log.py`
  (ricotdin is the two-image example).

## Scope
- `release-log` job in `.github/workflows/release.yml`: `needs: release`, `continue-on-error: true`,
  app key `stoktok`, both images (`stoktok-web`, `stoktok-worker`) with their digests.
- Copy `.github/scripts/release_log.py`; migrations path `db/migrations`.

## Out of scope
- Deploy report in `deploy-stoktok.yml` (deployment repo, org-admin-api ADM-066).
- Any auth change (R6: stoktok keeps Supabase Auth).

## Acceptance criteria
- [ ] The job sends `PUT /api/v1/apps/stoktok/releases/production/vX.Y.Z` with git sha, both image digests,
      deployment PR URL and the PRs merged since the previous tag.
- [ ] Missing secret → `::notice::`; failure → `::warning::`; the release never fails.
- [ ] The credential reaches curl only through a 0600 header file; only the HTTP status is printed.
- [ ] Next release logs `recorded (HTTP 201)`.

## Technical notes
- Files: `.github/workflows/release.yml`, `.github/scripts/release_log.py`.
- stoktok release branches are `release/vX.Y.Z` (with `v`); the script takes the tag, so no change needed.

## Test plan
- Manual: next `release/vX.Y.Z` push; read the `release-log` job log.

## Handoff
- 2026-12-07 — claude — BACKLOG; created from the cross-app release-log audit.
