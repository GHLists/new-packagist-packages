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

## Latest list — 2026-12-17 23:21 UTC

New packages created between 2026-12-17 22:22 UTC and 2026-12-17 23:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-17T23-21-25-644236Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-17 22:39:04 | [nerditbetter/craft-nerditbetter](https://www.nuget.org/packages/nerditbetter%2Fcraft-nerditbetter) | v1.0.0 | Markus Antoni | Official nerditbetter® integration for Craft CMS |
| 2026-12-17 23:02:30 | [approvals/approval-tests](https://www.nuget.org/packages/approvals%2Fapproval-tests) | v0.2.1 | Llewellyn Falco | Approval Testing for your legacy projects. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
