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

## Latest list — 2026-12-03 02:22 UTC

New packages created between 2026-12-03 01:22 UTC and 2026-12-03 02:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-03T02-22-21-348572Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-03 01:24:18 | [artisanpack-ui/ecommerce-kanban-inertia](https://www.nuget.org/packages/artisanpack-ui%2Fecommerce-kanban-inertia) | v1.0.0 | Jacob Martella | Inertia order kanban board for the ArtisanPack UI ecommerce engine: routes, con… |
| 2026-12-03 01:29:31 | [se7enxweb/exp_app_market](https://www.nuget.org/packages/se7enxweb%2Fexp_app_market) | v1.0.0 | 7x | The App Market of Exponential: paid apps on the store sites. One-time, subscrip… |
| 2026-12-03 01:42:56 | [uptd-pelita/laravel-queue-monitoring](https://www.nuget.org/packages/uptd-pelita%2Flaravel-queue-monitoring) | v1.0.1 | Angga | Horizon-style queue dashboard for Laravel: monitor, inspect, retry, pause, resu… |
| 2026-12-03 01:51:17 | [ethanbrooks5827/muse-image-prompts](https://www.nuget.org/packages/ethanbrooks5827%2Fmuse-image-prompts) | v0.1.0 | Ethan Brooks | Structured prompt template builder, aspect-ratio validator, and domain preset c… |
| 2026-12-03 01:53:02 | [ethanbrooks5827/edittextinphoto-masks](https://www.nuget.org/packages/ethanbrooks5827%2Fedittextinphoto-masks) | v0.1.0 | Ethan Brooks | Normalized bounding-box and brush-region mask utilities for localized text repl… |
| 2026-12-03 01:53:33 | [ethanbrooks5827/textinimage-canvas](https://www.nuget.org/packages/ethanbrooks5827%2Ftextinimage-canvas) | v0.1.0 | Ethan Brooks | Client-side HTML5 Canvas typography math: 4K offscreen scaling, curved circle-t… |
| 2026-12-03 01:54:01 | [ethanbrooks5827/upscaylai-toolkit](https://www.nuget.org/packages/ethanbrooks5827%2Fupscaylai-toolkit) | v0.1.0 | Ethan Brooks | Model preset registry, scale factor planner, and REST/MCP helper metadata for b… |
| 2026-12-03 01:54:32 | [ethanbrooks5827/seedmotionai-presets](https://www.nuget.org/packages/ethanbrooks5827%2Fseedmotionai-presets) | v0.1.0 | Ethan Brooks | Aspect-ratio, duration, and model capability preset utilities for browser AI im… |
| 2026-12-03 01:55:45 | [relay-php/relay](https://www.nuget.org/packages/relay-php%2Frelay) | v1.7.3 |  | Framework-agnostic, production-ready LLM gateway client for PHP — Chinese provi… |
| 2026-12-03 01:59:32 | [yllumi/sayagi-svelte-boilerplate](https://www.nuget.org/packages/yllumi%2Fsayagi-svelte-boilerplate) | v0.3.0 | yllumi | Webman 2 + yllumi/sayagi + Svelte 5 starter project: PHP backend, sayagi admin… |
| 2026-12-03 02:20:31 | [se7enxweb/exp_package_registry](https://www.nuget.org/packages/se7enxweb%2Fexp_package_registry) | v1.0.0 | 7x | The Exponential package registry: a Packagist port with Composer v2 metadata, s… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
