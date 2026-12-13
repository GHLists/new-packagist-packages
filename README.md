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

## Latest list — 2026-12-13 06:19 UTC

New packages created between 2026-12-13 05:21 UTC and 2026-12-13 06:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-13T06-19-07-332261Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-13 05:28:57 | [ispa-tech/element-blade](https://www.nuget.org/packages/ispa-tech%2Felement-blade) | v2.0.0-alpha.2 |  | iSPA Element for Laravel Blade: the element components as anonymous Blade compo… |
| 2026-12-13 05:54:15 | [adachsoft/workflow-layout-contracts](https://www.nuget.org/packages/adachsoft%2Fworkflow-layout-contracts) | v0.1.0 | Arkadiusz Adach | Presentation contracts and validated documents for workflow graphs |
| 2026-12-13 05:57:59 | [adachsoft/workflow-layout](https://www.nuget.org/packages/adachsoft%2Fworkflow-layout) | v0.1.0 | Arkadiusz Adach | Reconcile shared and personal graph layouts with current workflow definitions |
| 2026-12-13 06:00:22 | [adachsoft/workflow-layout-json](https://www.nuget.org/packages/adachsoft%2Fworkflow-layout-json) | v0.1.0 | Arkadiusz Adach | Atomic JSON storage for workflow graph layouts |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
