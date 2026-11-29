# Changelog

## [Unreleased] — from 49e4e19 to 1762cdd (2026-11-29)

### Changed
- The PDF download controller now runs in PHP strict typing mode, so type mismatches fail loudly instead of being silently coerced.
- The development-only webpack build helper dependency now points to its `5.x-dev` branch instead of `dev-master`, aligning it with Silverstripe 5.
- `composer.json` was reindented (2 spaces instead of 4). This is formatting only and has no functional effect.

### Dependencies
- Updated (dev): `sunnysideup/sswebpack_engine_only` constraint changed from `dev-master` to `5.x-dev`. No major version bumps are involved, and no runtime requirements changed (`silverstripe/framework` stays at `^5.0`, `silverstripe/admin` at `^2.0`).

### ⚠️ Review carefully
- Strict typing in the download controller could surface a `TypeError` if any value passed to a built-in function has an unexpected type (for example, a null or non-string request value). Check PDF download tracking after deploying.
