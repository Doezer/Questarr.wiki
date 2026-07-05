# Release process

Maintainer checklist for shipping a stable release.

## 1. Freeze and validate

1. Freeze scope (release blockers only).
2. Ensure documentation is updated for API/security/architecture changes.
3. Run the release validation gates:
   - `npm run lint`
   - `npm run check`
   - `npm run test:run`
   - `npm run build`

## 2. Versioning and changelog

1. Bump `package.json` version.
2. Update [`docs/CHANGELOG.md`](https://github.com/Doezer/Questarr/blob/main/docs/CHANGELOG.md) with final release notes.
3. Commit and merge to `main`.

## 3. Tag and publish

1. Create and push a Git tag `vX.Y.Z`.
2. Run/verify deployment workflow (`.github/workflows/deploy.yml`) for production image publish.
3. Confirm published images on:
   - GHCR: `ghcr.io/doezer/questarr`
   - Docker Hub: `doezer/questarr`

## 4. GitHub release and announcement

1. Create the GitHub Release from the pushed tag.
2. Reuse changelog highlights and include:
   - breaking changes
   - upgrade/migration notes
   - known issues/workarounds
3. Post announcements (GitHub release notes, Discord, and other community channels).
