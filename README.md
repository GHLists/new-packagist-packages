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

## Latest list — 2026-12-04 18:18 UTC

New packages created between 2026-12-04 17:18 UTC and 2026-12-04 18:18 UTC.

[Full CSV](data/new-packagist-packages-2026-12-04T18-18-54-604421Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-04 17:20:47 | [rasuvaeff/prompt-payload](https://www.nuget.org/packages/rasuvaeff%2Fprompt-payload) | v0.1.0 | Victor Razuvaev | Token-efficient serialization of structured data for LLM prompts: TOON, CSV, Ma… |
| 2026-12-04 17:48:25 | [adachsoft/codegen-openapi-sdk](https://www.nuget.org/packages/adachsoft%2Fcodegen-openapi-sdk) | v0.1.1 | Arkadiusz Adach | Generates a PHP SDK (PublicApi/Internal split, PSR-18) from an OpenAPI 3 specif… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
