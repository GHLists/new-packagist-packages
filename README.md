# New Packagist packages

Hourly lists of packages newly created on
[Packagist.org](https://packagist.org/), the default package registry for
[Composer](https://getcomposer.org/). New packages are discovered through
Packagist's [metadata changes feed](
https://packagist.org/metadata/changes.json), which lists every package
updated since a cursor timestamp; because the feed does not distinguish new
packages from updates, each touched package is checked against its p2
metadata, whose earliest version release date decides whether the package was
created inside the window.
A GitHub Actions workflow runs every hour, fetches the packages created since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-packagist-packages-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-18 15:20 UTC

New packages created between 2026-12-18 14:23 UTC and 2026-12-18 15:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-18T15-20-48-549278Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-18 14:31:21 | [mage2expert/hyva-compat-countdown-timer](https://www.nuget.org/packages/mage2expert%2Fhyva-compat-countdown-timer) | 1.0.0 | Magento Expert | Hyvä Theme compatibility module for Mage2Expert Countdown Timer (mage2expert/mo… |
| 2026-12-18 14:44:42 | [adachsoft/secrets-keeper-generator-auth-api-key](https://www.nuget.org/packages/adachsoft%2Fsecrets-keeper-generator-auth-api-key) | v0.1.0 | Arkadiusz Adach | A Secrets Keeper generator that creates and revokes API keys through the auth-s… |
| 2026-12-18 14:50:19 | [adachsoft/secrets-keeper-generator-git-platform](https://www.nuget.org/packages/adachsoft%2Fsecrets-keeper-generator-git-platform) | v0.1.0 | Arkadiusz Adach | A secrets-keeper generator for creating and managing Ed25519 SSH keys on GitLab… |
| 2026-12-18 14:55:45 | [adachsoft/secrets-keeper-enroll-bundle](https://www.nuget.org/packages/adachsoft%2Fsecrets-keeper-enroll-bundle) | v0.2.0 | Arkadiusz Adach | Symfony bundle with the secrets-keeper:enroll command: an application on auth-s… |
| 2026-12-18 14:58:37 | [granam/latvian-vocative](https://www.nuget.org/packages/granam%2Flatvian-vocative) | 1.0.0 | Jaroslav Týc | Vocative of Latvian names: Jānis Bērziņš → Jāni Bērziņ, Toms → Tom |
| 2026-12-18 15:08:01 | [achyutn/laravel-log-parser](https://www.nuget.org/packages/achyutn%2Flaravel-log-parser) | v1.0.0 | Achyut Neupane | A Laravel package to parse Monolog/Laravel logs into rows. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
