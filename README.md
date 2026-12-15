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

## Latest list — 2026-12-15 12:21 UTC

New packages created between 2026-12-15 11:19 UTC and 2026-12-15 12:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-15T12-21-52-23245Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-15 11:20:32 | [ophelix/ophelix-php](https://www.nuget.org/packages/ophelix%2Fophelix-php) | v0.2.0 | Ophelix | Bibliothèque PHP officielle de l'API Ophelix : facturation de l'Assurance Malad… |
| 2026-12-15 11:24:23 | [regnatech/primiero-gateway](https://www.nuget.org/packages/regnatech%2Fprimiero-gateway) | v1.0.0 | Regna Tech | Client PHP per Primiero Payments: pagamenti online, terminali in negozio (Cloud… |
| 2026-12-15 11:31:01 | [ephort/resilient-storage](https://www.nuget.org/packages/ephort%2Fresilient-storage) | 1.0.0 | Rene Petersen | Durable storage failover, replication, and verified recovery for Laravel filesy… |
| 2026-12-15 11:42:23 | [studio-variable/kirby-backup](https://www.nuget.org/packages/studio-variable%2Fkirby-backup) | v1.0.1 | Studio Variable | A Backup area for the Kirby Panel: download the content as a zip archive, resto… |
| 2026-12-15 11:43:10 | [kalle/pdf](https://www.nuget.org/packages/kalle%2Fpdf) | 0.1.0-alpha1 | kalle/pdf contributors | Alpha PDF generation library for PHP with deterministic output, text, vector dr… |
| 2026-12-15 11:49:05 | [adachsoft/secrets-keeper-pull](https://www.nuget.org/packages/adachsoft%2Fsecrets-keeper-pull) | v0.1.0 | Arkadiusz Adach | CLI client that retrieves secrets delivered by Secrets Keeper and stores them i… |
| 2026-12-15 11:58:41 | [johnhenry/craft-hiccup](https://www.nuget.org/packages/johnhenry%2Fcraft-hiccup) | 1.0.0-beta.1 | John Henry | Self-hosted error monitoring for Craft CMS. Know what broke, who it affected an… |
| 2026-12-15 12:02:19 | [cc2562/flarum-ext-cap](https://www.nuget.org/packages/cc2562%2Fflarum-ext-cap) | v1.0.0 | cc2562 | Open-source, privacy-friendly Cap (trycap.dev) CAPTCHA and capd Account Protect… |
| 2026-12-15 12:08:44 | [ismailnakkar/laravel-flash-outcome](https://www.nuget.org/packages/ismailnakkar%2Flaravel-flash-outcome) | v1.0.0 | Ismail Nakkar | A typed flash outcome for Laravel: a string-backed enum case flashed under its… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
