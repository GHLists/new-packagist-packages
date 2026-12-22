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

## Latest list — 2026-12-22 23:20 UTC

New packages created between 2026-12-22 22:20 UTC and 2026-12-22 23:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-22T23-20-02-108181Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-22 22:21:36 | [mehmetbeyhz/easy-json-mapper](https://www.nuget.org/packages/mehmetbeyhz%2Feasy-json-mapper) | v1.0.1 | mehmetbeyhz | PHP Easy Json Mapper |
| 2026-12-22 22:21:36 | [mt-ks/easy-json-mapper](https://www.nuget.org/packages/mt-ks%2Feasy-json-mapper) | v1.0.1 | mehmetbeyhz | PHP Easy Json Mapper |
| 2026-12-22 22:26:29 | [deskline/deskline-php](https://www.nuget.org/packages/deskline%2Fdeskline-php) | v0.1.0 | Deskline LLC | PHP SDK for Deskline unified API: connectors, Vault, REST dispatch, MCP, custom… |
| 2026-12-22 22:50:40 | [tales-from-a-dev/geocoder-php-geoapify-provider](https://www.nuget.org/packages/tales-from-a-dev%2Fgeocoder-php-geoapify-provider) | v1.0.0 | Romain Monteil | Geocoder Geoapify provider |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
