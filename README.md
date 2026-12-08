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

## Latest list — 2026-12-08 00:22 UTC

New packages created between 2026-12-07 23:22 UTC and 2026-12-08 00:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-08T00-22-26-759585Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-07 23:41:12 | [urgesta/outline](https://www.nuget.org/packages/urgesta%2Foutline) | 1.0.0 |  | A table of contents for Bard and Markdown fields, with stable heading ids so th… |
| 2026-12-07 23:41:12 | [urgesta/waypost](https://www.nuget.org/packages/urgesta%2Fwaypost) | 1.0.0 |  | Redirects for Statamic: exact paths, wildcards and regular expressions, kept in… |
| 2026-12-07 23:48:04 | [google/cloud-agentregistryendpoint](https://www.nuget.org/packages/google%2Fcloud-agentregistryendpoint) | v0.1.0 |  | Google Cloud Agent Registry Endpoint Client for PHP |
| 2026-12-07 23:48:04 | [google/cloud-universalledger](https://www.nuget.org/packages/google%2Fcloud-universalledger) | v0.1.0 |  | Google Cloud Universal Ledger Client for PHP |
| 2026-12-08 00:00:24 | [neotrendy/neotrendy-wp-mu-loader](https://www.nuget.org/packages/neotrendy%2Fneotrendy-wp-mu-loader) | v0.1.0 | Neotrendy s. r. o. | Loads Neotrendy WordPress must-use plugins installed by Composer into subfolder… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
