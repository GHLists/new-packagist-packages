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

## Latest list — 2026-12-03 03:21 UTC

New packages created between 2026-12-03 02:22 UTC and 2026-12-03 03:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-03T03-21-20-046561Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-03 02:42:18 | [progalaxyelabs/stonescriptphp-accounting](https://www.nuget.org/packages/progalaxyelabs%2Fstonescriptphp-accounting) | 0.1.0 | StoneScriptPHP Team | Double-entry accounting and a fixed-asset register for StoneScriptPHP apps: cha… |
| 2026-12-03 02:53:38 | [presentkim/pmmp-test-utils](https://www.nuget.org/packages/presentkim%2Fpmmp-test-utils) | 1.0.0 |  | PHPUnit helpers for axolotl-pm/PocketMine-MP plugins and libraries: native exte… |
| 2026-12-03 03:08:14 | [viget/viget-google-maps-block](https://www.nuget.org/packages/viget%2Fviget-google-maps-block) | v1.0.0 | Viget | Google Maps blocks for any post type: background geocoding, clustering, search,… |
| 2026-12-03 03:15:18 | [wuguofeng/satoken-webman](https://www.nuget.org/packages/wuguofeng%2Fsatoken-webman) | v1.0.0 | wuguofeng | A generic PHP port of Java Sa-Token with first-class webman 2.x support (reside… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
