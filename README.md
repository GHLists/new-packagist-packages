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

## Latest list — 2026-12-07 16:20 UTC

New packages created between 2026-12-07 15:20 UTC and 2026-12-07 16:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-07T16-20-12-027531Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-07 15:29:36 | [kariricode/queue](https://www.nuget.org/packages/kariricode%2Fqueue) | v4.0.0 | Walmir Silva | Job queue for PHP 8.4: drivers for memory and Redis, a middleware pipeline, fib… |
| 2026-12-07 15:37:38 | [fixroom/sdk](https://www.nuget.org/packages/fixroom%2Fsdk) | 0.1.1 |  | Send a PHP app's logs and errors to a Fixroom project, with Monolog and Laravel… |
| 2026-12-07 15:47:44 | [infrangible/m2-import-catalog-category](https://www.nuget.org/packages/infrangible%2Fm2-import-catalog-category) | 1.0.0 | Andreas Knollmann | Technical groundwork for imports of categories: updates existing categories wit… |
| 2026-12-07 15:55:59 | [survos/ai-reducto-platform](https://www.nuget.org/packages/survos%2Fai-reducto-platform) | 2.47.5 | Tac Tacelosky; Symfony Commun… | Reducto document parsing (PDF and image OCR with layout) as a Symfony AI platfo… |
| 2026-12-07 15:57:25 | [usualtool/ut-video](https://www.nuget.org/packages/usualtool%2Fut-video) | v1.0 |  | UT Framework AI video engine: props in, Motion Canvas headless render out |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
