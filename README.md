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

## Latest list — 2026-12-25 15:19 UTC

New packages created between 2026-12-25 14:22 UTC and 2026-12-25 15:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-25T15-19-05-165417Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-25 14:30:15 | [eugene-erg/sync-centrifugo](https://www.nuget.org/packages/eugene-erg%2Fsync-centrifugo) | v0.1.0 |  | Sends the signals of eugene-erg/sync through Centrifugo: whoever looks at the d… |
| 2026-12-25 14:30:28 | [sevoda/relay-laravel](https://www.nuget.org/packages/sevoda%2Frelay-laravel) | v0.1.0 |  | Send your Laravel mail with Sevoda Relay, and hear what happened to it. |
| 2026-12-25 14:30:43 | [amjadiqbal/filament-document-signing](https://www.nuget.org/packages/amjadiqbal%2Ffilament-document-signing) | v1.0.0 | Amjad Iqbal | Document signing workflow for Filament 4/5: send a Record PDF or any PDF to sig… |
| 2026-12-25 14:34:43 | [amjadiqbal/filament-timekeeper](https://www.nuget.org/packages/amjadiqbal%2Ffilament-timekeeper) | v1.0.0 | Amjad Iqbal | Time tracking and timesheets for Filament 4 and 5: a topbar timer linked to any… |
| 2026-12-25 14:37:12 | [hertel/json-schema-to-php](https://www.nuget.org/packages/hertel%2Fjson-schema-to-php) | 0.2.0 | Christopher Hertel | Generate immutable PHP classes and enums from JSON Schema, a PHP port of json-s… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
