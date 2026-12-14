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

## Latest list — 2026-12-14 05:21 UTC

New packages created between 2026-12-14 04:21 UTC and 2026-12-14 05:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-14T05-21-35-202355Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-14 04:43:59 | [nowo-tech/join-link-kit-bundle](https://www.nuget.org/packages/nowo-tech%2Fjoin-link-kit-bundle) | v0.1.0 | Héctor Franco Aceituno; Nowo.… | Join links for Symfony: share a link, people join a host resource (a plan, a gr… |
| 2026-12-14 04:47:41 | [beebmx/kirby-storage](https://www.nuget.org/packages/beebmx%2Fkirby-storage) | 1.0.2 | Fernando Gutierrez | Store the content and files of your Kirby site in any filesystem: local, Amazon… |
| 2026-12-14 04:48:32 | [tojike/workerman-kcp-gateway](https://www.nuget.org/packages/tojike%2Fworkerman-kcp-gateway) | v1.0.0 | tojike | Distributed Register + KcpGateway + BusinessWorker framework built on tojike/wo… |
| 2026-12-14 05:15:11 | [cambrixapi/podcast-data](https://www.nuget.org/packages/cambrixapi%2Fpodcast-data) | v1.0.0 | CambrixAPI | Official PodcastDataAPI client for PHP: podcast and episode metadata, transcrip… |
| 2026-12-14 05:19:40 | [wordpress.premium/searchwp](https://www.nuget.org/packages/wordpress.premium%2Fsearchwp) | 9.9.9 |  | SearchWP |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
