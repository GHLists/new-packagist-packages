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

## Latest list — 2026-11-30 19:21 UTC

New packages created between 2026-11-30 18:22 UTC and 2026-11-30 19:21 UTC.

[Full CSV](data/new-packagist-packages-2026-11-30T19-21-14-947222Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-30 18:24:32 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.62.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |
| 2026-11-30 18:50:00 | [abdur-rahaman/laravel-ai-review](https://www.nuget.org/packages/abdur-rahaman%2Flaravel-ai-review) | v1.0.0 | Abdur Rahaman | AI-powered Laravel code review package — detect bugs, security vulnerabilities,… |
| 2026-11-30 18:53:57 | [wikigods/laravel-kit](https://www.nuget.org/packages/wikigods%2Flaravel-kit) | v1.0.1 | wikigods | Estandariza la configuración de proyectos Laravel: ajustes base, features y paq… |
| 2026-11-30 19:12:22 | [owner888/php-redis](https://www.nuget.org/packages/owner888%2Fphp-redis) | v1.0.0 | owner888 | Pure-PHP asynchronous Redis client (RESP2, Fiber connection pool, pipelines, tr… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
