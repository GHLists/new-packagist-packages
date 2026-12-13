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

## Latest list — 2026-12-13 01:19 UTC

New packages created between 2026-12-13 00:22 UTC and 2026-12-13 01:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-13T01-19-52-723924Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-13 00:54:34 | [smallpdf-us/pdf-tools](https://www.nuget.org/packages/smallpdf-us%2Fpdf-tools) | v0.1.0 | SmallPDF.us | Rotate PDF pages and add AES-256 opening passwords locally from PHP with QPDF. |
| 2026-12-13 00:56:47 | [kariricode/error-handling](https://www.nuget.org/packages/kariricode%2Ferror-handling) | v1.0.0 | Walmir Silva | The process-level net of KaririCode: uncaught exceptions, PHP errors turned int… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
