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

## Latest list — 2026-12-23 03:21 UTC

New packages created between 2026-12-23 02:19 UTC and 2026-12-23 03:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-23T03-21-12-3183Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-23 02:38:14 | [drunkencure/pdf2html](https://www.nuget.org/packages/drunkencure%2Fpdf2html) | v0.2.0 |  | 글자 좌표를 이용해 PDF를 문단·표·그림·각주가 살아 있는 본문 HTML로 바꾼다. 한국어 문서에 맞춘 규칙을 포함한다. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
