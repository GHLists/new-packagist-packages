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

## Latest list — 2026-11-29 00:22 UTC

New packages created between 2026-11-28 23:19 UTC and 2026-11-29 00:22 UTC.

[Full CSV](data/new-packagist-packages-2026-11-29T00-22-07-274224Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-28 23:38:07 | [angelvilaplana/module-visual-search](https://www.nuget.org/packages/angelvilaplana%2Fmodule-visual-search) | 1.0.0 |  | Search the Magento 2 catalog with a photo: image embeddings and OpenSearch k-NN… |
| 2026-11-29 00:07:51 | [jaizendra-netizen/partner-sourced-pipeline-report](https://www.nuget.org/packages/jaizendra-netizen%2Fpartner-sourced-pipeline-report) | v1.0.0 | OneGTMLab | PHP CLI and library: split a deal list into partner-sourced and direct pipeline… |
| 2026-11-29 00:08:04 | [jaizendra-netizen/dkim-record-check](https://www.nuget.org/packages/jaizendra-netizen%2Fdkim-record-check) | v1.0.0 | OneGTMLab | PHP CLI and library: check DKIM TXT records for tag problems, revoked keys and… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
