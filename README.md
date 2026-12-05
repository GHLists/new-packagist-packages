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

## Latest list — 2026-12-05 21:21 UTC

New packages created between 2026-12-05 20:19 UTC and 2026-12-05 21:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-05T21-21-38-892082Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-05 20:35:54 | [vkm-apps/sotergrid](https://www.nuget.org/packages/vkm-apps%2Fsotergrid) | v1.0.1 | Vasilis Milopoulos | A Laravel package providing multilingual error pages. |
| 2026-12-05 20:41:59 | [sario/coin-pay](https://www.nuget.org/packages/sario%2Fcoin-pay) | v1.0.0 | Ehsaan Hridoy | Self-hosted, zero-fee, non-custodial direct blockchain payment gateway for Lara… |
| 2026-12-05 20:55:56 | [dynamikasolucoesweb/laravel-suporte-tecnico](https://www.nuget.org/packages/dynamikasolucoesweb%2Flaravel-suporte-tecnico) | v1.0.0 | Dynamika Soluções Web | Suporte Técnico da Dynamika para sistemas Laravel: chamados, avisos, manuais e… |
| 2026-12-05 21:01:12 | [studeo/identity-inertia-vue](https://www.nuget.org/packages/studeo%2Fidentity-inertia-vue) | v0.1.0 |  | The Inertia and Vue 3 frontend of studeo/identity. |
| 2026-12-05 21:01:13 | [studeo/blog](https://www.nuget.org/packages/studeo%2Fblog) | v0.1.0 |  | Headless blog categories, tags, posts, flat comments, reactions, reputation, an… |
| 2026-12-05 21:01:13 | [studeo/content](https://www.nuget.org/packages/studeo%2Fcontent) | v0.1.0 |  | Headless, presentation-agnostic structured content package for Laravel. |
| 2026-12-05 21:01:13 | [studeo/forum](https://www.nuget.org/packages/studeo%2Fforum) | v0.1.0 |  | Discussion channels, threads, root questions, answers, flat comments, best answ… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
