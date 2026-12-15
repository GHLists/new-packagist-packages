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

## Latest list — 2026-12-15 17:19 UTC

New packages created between 2026-12-15 16:20 UTC and 2026-12-15 17:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-15T17-19-18-649792Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-15 16:27:32 | [jul6art/crud-bundle](https://www.nuget.org/packages/jul6art%2Fcrud-bundle) | v1.0.1 | Jul6Art | Generates the CRUD of a Doctrine entity for each mode of the in-house Symfony s… |
| 2026-12-15 16:37:38 | [koolreport/mcp](https://www.nuget.org/packages/koolreport%2Fmcp) | v0.1.0 | KoolPHP Inc | MCP server and code checker that help AI coding assistants write correct KoolRe… |
| 2026-12-15 16:37:38 | [koolreport/spec](https://www.nuget.org/packages/koolreport%2Fspec) | v0.1.0 | KoolPHP Inc | Declarative KoolReport reports: describe data, pipeline and widgets in JSON; va… |
| 2026-12-15 17:09:36 | [fringebyte/laravel-bangla](https://www.nuget.org/packages/fringebyte%2Flaravel-bangla) | v1.0.2 | Md. Azizul Haque Sohel | Bangla for PHP & Laravel: Taka in lakh/crore (৳ ১৯,৬৪,০০০), amount in words (আট… |
| 2026-12-15 17:11:38 | [alibabacloud/accessanalyzer-20240201](https://www.nuget.org/packages/alibabacloud%2Faccessanalyzer-20240201) | 1.0.0 | Alibaba Cloud SDK | Alibaba Cloud AccessAnalyzer (20240201) SDK Library for PHP |
| 2026-12-15 17:13:47 | [alibabacloud/workorder-20181012](https://www.nuget.org/packages/alibabacloud%2Fworkorder-20181012) | 1.0.0 | Alibaba Cloud SDK | Alibaba Cloud Workorder (20181012) SDK Library for PHP |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
