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

## Latest list — 2026-11-29 06:21 UTC

New packages created between 2026-11-29 05:20 UTC and 2026-11-29 06:21 UTC.

[Full CSV](data/new-packagist-packages-2026-11-29T06-21-32-509292Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-29 06:10:20 | [uams-web/aether-knowledge-base](https://www.nuget.org/packages/uams-web%2Faether-knowledge-base) | v0.1.0 | UAMS Web Services; Josh Daugh… | Knowledge bases and knowledge base tags for UAMS Statamic sites. |
| 2026-11-29 06:11:12 | [jaizendra-netizen/invoice-aging-report](https://www.nuget.org/packages/jaizendra-netizen%2Finvoice-aging-report) | 1.0.0 | OneGTMLab | PHP CLI and library: bucket the open invoices in a CSV by days past due as of a… |
| 2026-11-29 06:11:12 | [jaizendra-netizen/meeting-weekday-mix](https://www.nuget.org/packages/jaizendra-netizen%2Fmeeting-weekday-mix) | 1.0.0 | OneGTMLab | PHP CLI and library: count the meetings in a CSV per weekday, from the calendar… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
