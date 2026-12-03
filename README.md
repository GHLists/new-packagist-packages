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

## Latest list — 2026-12-03 22:20 UTC

New packages created between 2026-12-03 21:20 UTC and 2026-12-03 22:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-03T22-20-28-60311Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-03 21:25:09 | [amjadiqbal/laravel-commission-plans](https://www.nuget.org/packages/amjadiqbal%2Flaravel-commission-plans) | v0.1.2 | Amjad Iqbal | Open, tested commission-plan engine for legitimate direct-selling companies on… |
| 2026-12-03 21:30:23 | [datawolves/cookieofficer](https://www.nuget.org/packages/datawolves%2Fcookieofficer) | 1.0.0 | CookieOfficer | CookieOfficer - Cookie banner adapted to GDPR, CCPA and other regulations. Goog… |
| 2026-12-03 21:39:31 | [somecoding/guzzle-tor](https://www.nuget.org/packages/somecoding%2Fguzzle-tor) | 2.0.2 | Alexey Prokhorov | This Guzzle middleware allows to use Tor client as a proxy |
| 2026-12-03 22:11:44 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.74.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
