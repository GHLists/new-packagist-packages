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

## Latest list — 2026-12-12 20:19 UTC

New packages created between 2026-12-12 19:18 UTC and 2026-12-12 20:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-12T20-19-45-306082Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-12 19:24:58 | [n2/github-feedback](https://www.nuget.org/packages/n2%2Fgithub-feedback) | v1.0.0 | Martijn Hooimeijer | Let users of your PHP application report feedback as GitHub issues, and see and… |
| 2026-12-12 19:44:23 | [uams-web/aether-proofreading](https://www.nuget.org/packages/uams-web%2Faether-proofreading) | v0.1.0 | UAMS Web Services; Josh Daugh… | Grammar and spell checking for Statamic Bard fields, run in the browser with Ha… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
