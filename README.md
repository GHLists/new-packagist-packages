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

## Latest list — 2026-12-11 06:21 UTC

New packages created between 2026-12-11 05:19 UTC and 2026-12-11 06:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-11T06-21-28-779818Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-11 05:30:35 | [adachsoft/workflow-step-text-validation](https://www.nuget.org/packages/adachsoft%2Fworkflow-step-text-validation) | v0.1.0 | Arkadiusz Adach | Deterministic rule-based text validation step for AdachSoft Workflow. |
| 2026-12-11 05:31:52 | [edgvi10/database](https://www.nuget.org/packages/edgvi10%2Fdatabase) | v0.1.1 | Eduardo Vieira | Biblioteca PHP para conexões de banco de dados (MySQL, MariaDB e SQLite) e cach… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
