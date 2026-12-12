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

## Latest list — 2026-12-12 17:22 UTC

New packages created between 2026-12-12 16:19 UTC and 2026-12-12 17:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-12T17-22-00-199867Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-12 16:34:12 | [ismailnakkar/laravel-testing](https://www.nuget.org/packages/ismailnakkar%2Flaravel-testing) | v1.0.0 | Ismail Nakkar | Shared dev tooling for Laravel apps and packages: committed-database race tests… |
| 2026-12-12 16:39:38 | [renish437/saasify-filament](https://www.nuget.org/packages/renish437%2Fsaasify-filament) | v1.0.0 | Renish Siwakoti; Renish Siwak… | Saasify for Filament 5 — a polished light and dark admin theme with a full-heig… |
| 2026-12-12 16:56:08 | [pustipd/laravel-sso](https://www.nuget.org/packages/pustipd%2Flaravel-sso) | 1.0.0 | PUSTIPD UIN Raden Fatah Palem… | Official Laravel OAuth 2.0, OpenID Connect (OIDC + PKCE), and App-to-App SDK fo… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
