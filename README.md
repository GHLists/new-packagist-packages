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

## Latest list — 2026-12-13 17:21 UTC

New packages created between 2026-12-13 16:19 UTC and 2026-12-13 17:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-13T17-21-22-350246Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-13 16:24:15 | [larabase/money](https://www.nuget.org/packages/larabase%2Fmoney) | 0.1.0 |  | Gestion budgétaire personnelle : catégories, personnes, récurrents et transacti… |
| 2026-12-13 16:27:13 | [tkotosz/turnout](https://www.nuget.org/packages/tkotosz%2Fturnout) | 0.1.0 |  | A web framework on Turnout's typed two-track pipelines: an application as one p… |
| 2026-12-13 16:33:36 | [hitsteps/silverstripe-analytics](https://www.nuget.org/packages/hitsteps%2Fsilverstripe-analytics) | v1.0.0 | Hitsteps | Real-time visitor analytics and heatmaps for Silverstripe CMS. |
| 2026-12-13 16:36:51 | [tkotosz/turnout-skeleton](https://www.nuget.org/packages/tkotosz%2Fturnout-skeleton) | 0.1.0 |  | A new Turnout application: composer create-project tkotosz/turnout-skeleton my-… |
| 2026-12-13 16:39:02 | [tkotosz/turnout-demo](https://www.nuget.org/packages/tkotosz%2Fturnout-demo) | 0.1.0 |  | A small users API built with Turnout: use cases as pipelines, request input, si… |
| 2026-12-13 16:46:40 | [greyandgreentech/crowd-laravel](https://www.nuget.org/packages/greyandgreentech%2Fcrowd-laravel) | v0.0.1 | Grey and Green Tech | A Laravel integration for Crowd, a centralized user activity monitoring and ana… |
| 2026-12-13 16:48:31 | [gemvc/mesh-http](https://www.nuget.org/packages/gemvc%2Fmesh-http) | 0.1.0 | Ali Khorsandfard | Authenticated synchronous HTTP transport for GEMVC Mesh. |
| 2026-12-13 16:58:53 | [logicarray/pulse9](https://www.nuget.org/packages/logicarray%2Fpulse9) | v1.0.0 | LogicArray | Client for the Pulse9 Control API: calls, recordings, extensions, queues, chat,… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
