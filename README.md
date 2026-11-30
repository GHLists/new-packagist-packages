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

## Latest list — 2026-11-30 20:21 UTC

New packages created between 2026-11-30 19:21 UTC and 2026-11-30 20:21 UTC.

[Full CSV](data/new-packagist-packages-2026-11-30T20-21-25-344149Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-30 19:24:11 | [kaushalbro/quick-laravel-saas](https://www.nuget.org/packages/kaushalbro%2Fquick-laravel-saas) | 0.1.0 |  | All-in-one modular Laravel 5.5-16+ multi-tenant SaaS engine, billing, subscript… |
| 2026-11-30 20:03:15 | [pepperfm/sloyka-core](https://www.nuget.org/packages/pepperfm%2Fsloyka-core) | v0.1.0 |  | Declarative application composition |
| 2026-11-30 20:03:16 | [pepperfm/sloyka-http](https://www.nuget.org/packages/pepperfm%2Fsloyka-http) | v0.1.0 |  | HTTP entrypoint for the framework |
| 2026-11-30 20:03:17 | [pepperfm/sloyka-routing](https://www.nuget.org/packages/pepperfm%2Fsloyka-routing) | v0.1.0 |  | Explicit routing and native HTTP kernel integration |
| 2026-11-30 20:03:18 | [pepperfm/sloyka-frontend](https://www.nuget.org/packages/pepperfm%2Fsloyka-frontend) | v0.1.0 |  | Explicit Inertia page rendering and Vite assets |
| 2026-11-30 20:03:19 | [pepperfm/sloyka-session](https://www.nuget.org/packages/pepperfm%2Fsloyka-session) | v0.1.0 |  | Explicit native session lifecycle and stateful CSRF |
| 2026-11-30 20:03:20 | [pepperfm/sloyka-database](https://www.nuget.org/packages/pepperfm%2Fsloyka-database) | v0.1.0 |  | Optional native PostgreSQL DBAL connection and explicit lifecycle |
| 2026-11-30 20:03:21 | [pepperfm/sloyka-types](https://www.nuget.org/packages/pepperfm%2Fsloyka-types) | v0.1.0 |  | Opt-in development-time PHP to TypeScript contracts |
| 2026-11-30 20:03:24 | [pepperfm/sloyka-installer](https://www.nuget.org/packages/pepperfm%2Fsloyka-installer) | v0.1.0 |  | Sloyka project installer |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
