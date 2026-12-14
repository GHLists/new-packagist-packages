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

## Latest list — 2026-12-14 21:23 UTC

New packages created between 2026-12-14 20:22 UTC and 2026-12-14 21:23 UTC.

[Full CSV](data/new-packagist-packages-2026-12-14T21-23-14-602106Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-14 20:40:43 | [milpa/filtered-queries](https://www.nuget.org/packages/milpa%2Ffiltered-queries) | v0.1.0 | Rodrigo Vicente - TeamX Agency | Zero-ORM filtered queries, sorting, pagination, reusable QuerySpec composition,… |
| 2026-12-14 20:42:28 | [atk14/iso-date-time-with-seconds-field](https://www.nuget.org/packages/atk14%2Fiso-date-time-with-seconds-field) | v1.1 | ATK14 Development Team | Form field validating and normalizing date and time values in ISO format (YYYY-… |
| 2026-12-14 21:04:41 | [afiqiqmal/name-based-username-generator](https://www.nuget.org/packages/afiqiqmal%2Fname-based-username-generator) | v1.0.0 | Hafiq | Generate usernames from real names in any culture and script: Latin, Cyrillic,… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
