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

## Latest list — 2026-12-26 11:20 UTC

New packages created between 2026-12-26 10:19 UTC and 2026-12-26 11:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-26T11-20-03-003768Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-26 10:23:26 | [bytes-commerce/easy-blog](https://www.nuget.org/packages/bytes-commerce%2Feasy-blog) | v1.0.1 | Maximilian Graf Schimmelmann | A drop-in blog bundle for Symfony with EasyAdmin support. Used for an easy kick… |
| 2026-12-26 10:41:56 | [archunit/archunit](https://www.nuget.org/packages/archunit%2Farchunit) | v0.1.0-beta.1 |  | Test PHP architecture with Composer-aware dependency rules, cycle detection, gr… |
| 2026-12-26 10:53:08 | [digbly/core](https://www.nuget.org/packages/digbly%2Fcore) | v1.0.0 |  | Core of Digbly CMS: module loader, registries, facades and shared models. |
| 2026-12-26 11:04:33 | [gouveatech/generators](https://www.nuget.org/packages/gouveatech%2Fgenerators) | v0.1.0 | Angelo Gouvea | Deterministic, safe code scaffolding commands for the GouveaTech Framework. |
| 2026-12-26 11:12:00 | [kaycue/kaycue](https://www.nuget.org/packages/kaycue%2Fkaycue) | 0.1.0 |  | Lets an application's users query its database in Kusto Query Language (KQL) |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
