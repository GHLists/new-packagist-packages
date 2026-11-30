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

## Latest list — 2026-11-30 10:20 UTC

New packages created between 2026-11-30 09:21 UTC and 2026-11-30 10:20 UTC.

[Full CSV](data/new-packagist-packages-2026-11-30T10-20-50-723977Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-30 09:25:59 | [incenar/sdk](https://www.nuget.org/packages/incenar%2Fsdk) | v0.2.0 |  | Official PHP client for the InceNar API. |
| 2026-11-30 09:31:35 | [callismart/mail](https://www.nuget.org/packages/callismart%2Fmail) | v1.0.0 | Callistus Nwachukwu | Lightweight PHP 8.1+ email client: SMTP with STARTTLS/implicit TLS and PLAIN/LO… |
| 2026-11-30 09:46:10 | [denetorus/galaxy-db](https://www.nuget.org/packages/denetorus%2Fgalaxy-db) | v0.1.0 |  | Independent tabular data access with a structured array query API. |
| 2026-11-30 09:56:30 | [smbgen/genvx](https://www.nuget.org/packages/smbgen%2Fgenvx) | v0.15.0-beta.2 | smbGEN | smbGEN GenVX — universal AI platform for Laravel applications |
| 2026-11-30 10:05:06 | [eekes/sulu-deepl-bundle](https://www.nuget.org/packages/eekes%2Fsulu-deepl-bundle) | v0.1.0 | Ewald Vanderveken | DeepL for Sulu 3: translate a field or a whole page, article or snippet in the… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
