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

## Latest list — 2026-12-19 22:22 UTC

New packages created between 2026-12-19 21:22 UTC and 2026-12-19 22:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-19T22-22-00-382958Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-19 21:25:26 | [stream-preprocess/pipeline](https://www.nuget.org/packages/stream-preprocess%2Fpipeline) | v0.0.1 |  | A composable stream preprocessing pipeline for PHP |
| 2026-12-19 21:28:01 | [stream-preprocess/php-parser-bridge](https://www.nuget.org/packages/stream-preprocess%2Fphp-parser-bridge) | v0.0.1 |  |  |
| 2026-12-19 21:30:41 | [stream-preprocess/unfinal](https://www.nuget.org/packages/stream-preprocess%2Funfinal) | v0.0.1 |  |  |
| 2026-12-19 22:00:58 | [blackcube/lockbot](https://www.nuget.org/packages/blackcube%2Flockbot) | 1.0.0 | Philippe Gaultier | Proof of work captcha for Yii3: challenge generation, solution verification and… |
| 2026-12-19 22:10:18 | [steinhaug/email_routes_hq](https://www.nuget.org/packages/steinhaug%2Femail_routes_hq) | v1.0.0 | Kim Steinhaug | Transactional email dispatch with MySQL-backed volume limits and delivery histo… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
