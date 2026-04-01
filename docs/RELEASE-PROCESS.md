# Release Process

## Versioning

Semantic Versioning (MAJOR.MINOR.PATCH):
- **MAJOR**: Breaking changes
- **MINOR**: New features, backward-compatible
- **PATCH**: Bug fixes, backward-compatible

## Changelog

Keep a CHANGELOG.md following [Keep a Changelog](https://keepachangelog.com/) format. Update it with every release.

## Tagging

Tag releases as `vX.Y.Z`.

## Release Workflow

1. Ensure all PRs for the release are merged
2. Update version in package.json
3. Update CHANGELOG.md with release notes
4. Commit: `chore: release vX.Y.Z`
5. Tag: `git tag vX.Y.Z`
6. Push: `git push origin main --tags`

## Rollback

1. Revert the release commit
2. Create a patch release with the revert
3. Or: redeploy the previous tag
