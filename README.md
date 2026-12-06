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

## Latest list — 2026-12-06 20:20 UTC

New packages created between 2026-12-06 19:21 UTC and 2026-12-06 20:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-06T20-20-01-234524Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-06 19:26:11 | [kerustudio/laravel-whatsapp-flows-crypto](https://www.nuget.org/packages/kerustudio%2Flaravel-whatsapp-flows-crypto) | v1.0.0 | Keru Studios; Derrick Obedgiu | Laravel middleware, responses, commands and testing helpers for WhatsApp Flows… |
| 2026-12-06 19:34:02 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.80.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |
| 2026-12-06 19:37:20 | [shoplygg/shoply-php](https://www.nuget.org/packages/shoplygg%2Fshoply-php) | v0.12.10 |  | Shoply's API from your own server: every route as a method, safe retries, pages… |
| 2026-12-06 19:53:53 | [abdur-rahaman/laravel-app-installer](https://www.nuget.org/packages/abdur-rahaman%2Flaravel-app-installer) | v0.1.0-beta.1 | Abdur Rahaman | A production-ready, modern Laravel application installer with license verificat… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
