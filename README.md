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

## Latest list — 2026-12-11 22:20 UTC

New packages created between 2026-12-11 21:20 UTC and 2026-12-11 22:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-11T22-20-28-509237Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-11 21:23:31 | [radiance/sdk](https://www.nuget.org/packages/radiance%2Fsdk) | v0.1.0 | Radiance Innovation Centers i… | PHP SDK for Radiance apps: Radiance ID sign-in (OIDC + PKCE), Radiance Flow job… |
| 2026-12-11 21:37:27 | [ziso96/az-number-words](https://www.nuget.org/packages/ziso96%2Faz-number-words) | v1.0.0 | Zülfü İsayev | Convert numbers and money amounts to Azerbaijani words ("on iki manat əlli qəpi… |
| 2026-12-11 21:41:58 | [damienharper/auditor-eloquent-provider](https://www.nuget.org/packages/damienharper%2Fauditor-eloquent-provider) | 1.0.0 | Damien Harper | Eloquent ORM provider for the auditor audit-log library. |
| 2026-12-11 21:52:16 | [damienharper/auditor-laravel](https://www.nuget.org/packages/damienharper%2Fauditor-laravel) | 1.0.0 | Damien Harper | Laravel integration for the auditor audit-log library. |
| 2026-12-11 22:02:08 | [payluy/khqr](https://www.nuget.org/packages/payluy%2Fkhqr) | 1.0.0 | pokemon6777 | Official PHP Laravel SDK for PAYLUY KHQR Payment API. Integrate ABA KHQR paymen… |
| 2026-12-11 22:15:23 | [padam87/admin-bundle](https://www.nuget.org/packages/padam87%2Fadmin-bundle) | v0.1.0 | Adam Prager | Symfony admin bundle. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
