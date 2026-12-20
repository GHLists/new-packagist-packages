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

## Latest list — 2026-12-20 02:22 UTC

New packages created between 2026-12-20 01:19 UTC and 2026-12-20 02:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-20T02-22-06-68391Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-20 01:46:33 | [filmstills/filmstills-php](https://www.nuget.org/packages/filmstills%2Ffilmstills-php) | v0.1.0 | filmstills | Official PHP and Laravel client for the filmstills API: search real film stills… |
| 2026-12-20 02:02:10 | [uams-web/aether-wordpress-migration-redirects](https://www.nuget.org/packages/uams-web%2Faether-wordpress-migration-redirects) | v0.1.0 | UAMS Web Services; Josh Daugh… | Generate redirects from WordPress URLs while a site migrates to Statamic. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
