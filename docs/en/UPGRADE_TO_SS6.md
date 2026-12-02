# Upgrade to Silverstripe CMS 6

## Dependency Updates

### ⚠️ BREAKING CHANGE: Framework & Admin Requirements

Update your `composer.json` to require the following versions:

```json
"require": {
    "silverstripe/framework": "^6.3.10",
    "silverstripe/admin": "^3"
}
```

**Action required**: Run `composer update` after making these changes. Review the [official Silverstripe 6 upgrade guide](https://docs.silverstripe.org/en/6/changelogs/6.0.0/) for additional framework-level breaking changes.

## Metadata Changes

- Author name encoding corrected from `Siôn Madden` to proper UTF-8 encoding (`Si\u00f4n Madden`)
