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

## Latest list — 2026-12-11 01:21 UTC

New packages created between 2026-12-11 00:20 UTC and 2026-12-11 01:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-11T01-21-50-094934Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-11 00:24:48 | [xaamin/mail-bounce](https://www.nuget.org/packages/xaamin%2Fmail-bounce) | v1.0.0 | Benjamín Martínez Mateos | Bounce, feedback loop (ARF) and auto-reply email parser |
| 2026-12-11 00:37:48 | [phpcodemonkey/composer-mirror](https://www.nuget.org/packages/phpcodemonkey%2Fcomposer-mirror) | 1.1.0 | Jeremy Coates | Globally route every Composer project through a self-hosted Packagist mirror/pr… |
| 2026-12-11 01:09:41 | [0x15f/rawdog](https://www.nuget.org/packages/0x15f%2Frawdog) | v0.1.0 | Jake Casto | Native Laravel raw expressions without facade dispatch or database connection r… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
