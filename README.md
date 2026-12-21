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

## Latest list — 2026-12-21 07:20 UTC

New packages created between 2026-12-21 06:19 UTC and 2026-12-21 07:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-21T07-20-12-561557Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-21 06:50:45 | [besnovatyj/yii2-cms-repertoire-creator](https://www.nuget.org/packages/besnovatyj%2Fyii2-cms-repertoire-creator) | v0.0.1 |  | Редактор печатного репертуара в админке Yii2 CMS |
| 2026-12-21 06:54:15 | [newego/ne-ai-label](https://www.nuget.org/packages/newego%2Fne-ai-label) | 1.0.0 | NEW.EGO GmbH | AI Act transparency labelling for TYPO3. Editors mark images, videos, pages and… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
