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

## Latest list — 2026-12-17 12:21 UTC

New packages created between 2026-12-17 11:20 UTC and 2026-12-17 12:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-17T12-21-08-913757Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-17 11:21:50 | [aisenseapi/aamio-files](https://www.nuget.org/packages/aisenseapi%2Faamio-files) | v0.4.5 | AI SENSE AS | Files for aamio: offer a file of up to 16 KiB to a confirmed partner, and take… |
| 2026-12-17 11:37:19 | [astronode/api-client](https://www.nuget.org/packages/astronode%2Fapi-client) | v1.4.0 | AstroNode | Official PHP client for the AstroNode astrology API - Vedic, KP, Western, numer… |
| 2026-12-17 11:44:55 | [blitz-php/spec](https://www.nuget.org/packages/blitz-php%2Fspec) | 1.0.0 | Dimitri Sitchet Tomkeu | Package officiel de tests unitaires et fonctionnels (BDD, HTTP, Base de données… |
| 2026-12-17 11:48:41 | [organiseyou/llm-gateway-laravel](https://www.nuget.org/packages/organiseyou%2Fllm-gateway-laravel) | v0.1.0 |  | The Laravel bridge to organiseyou/llm-gateway: the provider catalogue, a gatewa… |
| 2026-12-17 12:00:31 | [survos/tei](https://www.nuget.org/packages/survos%2Ftei) | 2.47.29 |  | Read Text Encoding Initiative (TEI) XML into typed PHP objects with ordered mix… |
| 2026-12-17 12:00:43 | [survos/xml-mapper](https://www.nuget.org/packages/survos%2Fxml-mapper) | 2.47.29 |  | Map XML to typed PHP objects with attributes, ordered mixed content and generat… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
