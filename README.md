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

## Latest list — 2026-12-02 21:20 UTC

New packages created between 2026-12-02 20:19 UTC and 2026-12-02 21:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-02T21-20-54-912147Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-02 20:21:51 | [mohamedfayez/laravel-ai-assistant](https://www.nuget.org/packages/mohamedfayez%2Flaravel-ai-assistant) | v0.1.0 | Mohamed Fayez | Business Operation Discovery & Evidence Engine for Laravel: statically analyze… |
| 2026-12-02 20:27:26 | [enfiladeguide/web-bot-auth](https://www.nuget.org/packages/enfiladeguide%2Fweb-bot-auth) | v0.1.0 |  | Sign HTTP requests as a Web Bot Auth agent (RFC 9421, Ed25519) and publish the… |
| 2026-12-02 20:35:40 | [mgamadeus/ddd-clouddrive-server](https://www.nuget.org/packages/mgamadeus%2Fddd-clouddrive-server) | 0.1.1 | Marius-Eugen Gerdan | The cloud drive service of mgamadeus/ddd: the drive's metadata in its own Postg… |
| 2026-12-02 20:37:32 | [rasuvaeff/concurrency-limits](https://www.nuget.org/packages/rasuvaeff%2Fconcurrency-limits) | v0.1.0 | Victor Razuvaev | Adaptive concurrency limiter (AIMD) for PHP: a drop-in bulkhead whose limit fol… |
| 2026-12-02 20:52:41 | [mmkh/dynamic-routing-pages-fix](https://www.nuget.org/packages/mmkh%2Fdynamic-routing-pages-fix) | 0.1.0 |  | Lets new site configurations be written while smic/dynamic-routing-pages is ins… |
| 2026-12-02 20:52:48 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.69.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
