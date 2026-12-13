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

## Latest list — 2026-12-13 13:22 UTC

New packages created between 2026-12-13 12:21 UTC and 2026-12-13 13:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-13T13-22-16-860136Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-13 12:26:08 | [gemvc/mesh-identity](https://www.nuget.org/packages/gemvc%2Fmesh-identity) | 0.1.2 | Ali Khorsandfard | RS256 enrollment, membership, and workload authentication for GEMVC Mesh. No HT… |
| 2026-12-13 12:50:23 | [tetranyble/approval](https://www.nuget.org/packages/tetranyble%2Fapproval) | v1.0.0-rc.1 |  | Reusable approval workflow engine using Ports and Adapters architecture with La… |
| 2026-12-13 12:53:26 | [elmenofy/laravel-hijri-egypt](https://www.nuget.org/packages/elmenofy%2Flaravel-hijri-egypt) | v1.0.0 | Mahmoud Elmenofy | Umm al-Qura (Hijri) calendar conversion and Egyptian public holidays for Larave… |
| 2026-12-13 13:03:57 | [adachsoft/agent-knowledge-http-client](https://www.nuget.org/packages/adachsoft%2Fagent-knowledge-http-client) | v0.1.0 | Arkadiusz Adach | PSR-18 HTTP client for the AdachSoft agent knowledge service contract. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
