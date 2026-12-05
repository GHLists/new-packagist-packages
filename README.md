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

## Latest list — 2026-12-05 17:21 UTC

New packages created between 2026-12-05 16:19 UTC and 2026-12-05 17:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-05T17-21-31-695163Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-05 16:20:11 | [danilovl/scheduler-ui-bundle](https://www.nuget.org/packages/danilovl%2Fscheduler-ui-bundle) | v0.0.1 | Vladimir Danilov | A Symfony bundle that provides a dashboard and JSON API for Symfony Scheduler |
| 2026-12-05 16:26:03 | [spiral/rapira-bridge](https://www.nuget.org/packages/spiral%2Frapira-bridge) | 0.10.0 | Aleksei Gagarin | Rapira application server integration for Spiral Framework |
| 2026-12-05 17:16:29 | [adachsoft/codegen-openapi-astro](https://www.nuget.org/packages/adachsoft%2Fcodegen-openapi-astro) | v0.1.0 | Arkadiusz Adach | Generates a TypeScript API client and Astro SSR pages, packaged as an Astro int… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
