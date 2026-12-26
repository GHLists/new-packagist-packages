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

## Latest list — 2026-12-26 08:19 UTC

New packages created between 2026-12-26 07:21 UTC and 2026-12-26 08:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-26T08-19-04-944267Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-26 07:22:56 | [typefoundry/letterpress-filament](https://www.nuget.org/packages/typefoundry%2Fletterpress-filament) | v1.0.0 |  | The account emails of a Filament panel (password reset, email verification, sig… |
| 2026-12-26 07:27:47 | [parinfinity/sdk](https://www.nuget.org/packages/parinfinity%2Fsdk) | v0.1.0 |  | PHP SDK for the PAR Infinity CPaaS API |
| 2026-12-26 07:28:29 | [dotscalculator/strength-standards](https://www.nuget.org/packages/dotscalculator%2Fstrength-standards) | v1.0.1 | DOTS Calculator | Powerlifting strength standards lookup library for Squat, Bench Press, Deadlift… |
| 2026-12-26 08:06:45 | [tryhackx/flarum-homepage-blocks](https://www.nuget.org/packages/tryhackx%2Fflarum-homepage-blocks) | 2.14.1 | TryHackX | Tracker addresses and statistics above the topic list, and a filter bar that fi… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
