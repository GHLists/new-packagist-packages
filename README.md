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

## Latest list — 2026-12-04 10:18 UTC

New packages created between 2026-12-04 09:21 UTC and 2026-12-04 10:18 UTC.

[Full CSV](data/new-packagist-packages-2026-12-04T10-18-56-435518Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-04 09:32:25 | [kellservers/kmail](https://www.nuget.org/packages/kellservers%2Fkmail) | v1.0.0 |  | A self-hostable webmail application built with Laravel. |
| 2026-12-04 09:33:45 | [se7enxweb/ezcurlgateway](https://www.nuget.org/packages/se7enxweb%2Fezcurlgateway) | v0.0.0.1 | brookinsconsulting; 7x | A cURL-based payment gateway base class for the Exponential web shop: transpare… |
| 2026-12-04 10:01:58 | [silveridc/api-doc](https://www.nuget.org/packages/silveridc%2Fapi-doc) | v1.0.0 |  | 基于注释的 ThinkPHP API 文档扩展，内置 React + Semi Design 调试界面，无需在项目里复制代码 |
| 2026-12-04 10:08:56 | [klausmedia/contao-footnotes-bundle](https://www.nuget.org/packages/klausmedia%2Fcontao-footnotes-bundle) | 1.0.0 | Benny Klaus | Footnotes for text elements: insert them in the rich text editor, number them a… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
