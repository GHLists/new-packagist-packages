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

## Latest list — 2026-12-12 09:19 UTC

New packages created between 2026-12-12 08:21 UTC and 2026-12-12 09:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-12T09-19-26-751151Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-12 08:41:29 | [tillo/reporting-api-client](https://www.nuget.org/packages/tillo%2Freporting-api-client) | 99.0.0 |  | Tillo Reporting API client for programmatic access to transaction and reconcili… |
| 2026-12-12 08:41:29 | [tillo/search-api-client](https://www.nuget.org/packages/tillo%2Fsearch-api-client) | 99.0.0 |  | Tillo Search API client for querying catalogue and product search endpoints. |
| 2026-12-12 08:56:27 | [pdfgate/craft-pdfgate](https://www.nuget.org/packages/pdfgate%2Fcraft-pdfgate) | v1.0.0 | PDFGate | Export entries as PDF and compress, watermark or protect PDF assets from the Cr… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
