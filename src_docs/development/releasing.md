# Releasing

## Checklist

1. All tests pass on main.
1. `CHANGELOG.md` has an entry for the new version.
1. No uncommitted changes.

## Tagging

```bash
git tag v1.x.y
git push origin v1.x.y
```

The `release.yml` GitHub Actions workflow fires on `v*` tags and publishes to PyPI via trusted publishing (OIDC — no API token needed in the workflow).

## Version numbering

UICU follows [Semantic Versioning](https://semver.org/):

| Change                            | Version bump              |
| --------------------------------- | ------------------------- |
| Backwards-incompatible API change | major (`1.0.0` → `2.0.0`) |
| New public API added              | minor (`1.0.0` → `1.1.0`) |
| Bug fix, no API change            | patch (`1.0.0` → `1.0.1`) |
