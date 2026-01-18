# Release Process

## Branch and versioning policy
- `development` and `main` both hold the latest production code. Keep them in sync; never let fixes diverge.
- Use semantic versions in `package.json` (and commit the matching `package-lock.json`). CI tags releases using that version.

## CI/CD workflow (GitHub Actions)
- Trigger: push to `development` **or** `main`.
- Matrix builds on Ubuntu ARM, macOS, and Windows; runs `npm ci` + platform-specific pkg build scripts.
- Artifacts: `station-cli-linux-arm64`, `station-cli-macos-arm64`, `station-cli-windows-x64.exe`.
- Release job:
  - Tags as `dev-v<version>` when triggered from `development` (prerelease flag on).
  - Tags as `v<version>` when triggered from `main` (production release).
  - Uploads the three executables and publishes release notes using the latest commit message.

## How to cut a release
1) Finish work in a feature branch; merge into `development`. Keep `main` aligned (fast-forward or cherry-pick) so both branches reflect production.
2) Bump the version in `package.json` + `package-lock.json` following semver. Commit as `chore: bump version to X.Y.Z`.
3) Verify locally: `npm test`, `npm run build`, optionally `npm run build:executable:macos|linux|windows`.
4) Push to `development` for a prerelease (`dev-vX.Y.Z`). Validate the downloadable artifacts.
5) Merge/fast-forward the same commit to `main` to publish the production release (`vX.Y.Z`).

## Update behavior for users
- Production installs update only to `v*` releases; development installs update only to `dev-v*`.
- On update failure, the existing binary remains in place; the CLI reports the error and continues running the requested command.
