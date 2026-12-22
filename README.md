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

## Latest list — 2026-12-22 14:19 UTC

New packages created between 2026-12-22 13:22 UTC and 2026-12-22 14:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-22T14-19-52-518693Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-22 13:29:21 | [dept-of-scrapyard-robotics/apds9930](https://www.nuget.org/packages/dept-of-scrapyard-robotics%2Fapds9930) | 0.12.0 | Angel Gonzalez | Read the APDS-9930 ambient light and proximity sensor over I2C with scrapyard-i… |
| 2026-12-22 13:35:56 | [pierreminiggio/tiktok-reposter](https://www.nuget.org/packages/pierreminiggio%2Ftiktok-reposter) | 1.0.0 | Pierre MINIGGIO | What the projects that repost TikTok videos elsewhere share: linked channels, n… |
| 2026-12-22 13:39:01 | [pierreminiggio/threads-poster](https://www.nuget.org/packages/pierreminiggio%2Fthreads-poster) | 1.0.0 | Pierre MINIGGIO | Publishes text, image, video, carousel, reply and quote posts on Threads, and l… |
| 2026-12-22 14:11:13 | [icemanfx/seocheckup](https://www.nuget.org/packages/icemanfx%2Fseocheckup) | 2.0.0-beta.1 | Falko Müller | SEO-CheckUp: Analyse wichtiger SEO-Kriterien der Livedaten eines Artikels, in d… |
| 2026-12-22 14:14:37 | [adachsoft/agent-machine-setup](https://www.nuget.org/packages/adachsoft%2Fagent-machine-setup) | v0.1.0 | Arkadiusz Adach | Declarative Linux workstation setup using extensible module profiles and idempo… |
| 2026-12-22 14:15:44 | [adachsoft/usage-cost-contracts](https://www.nuget.org/packages/adachsoft%2Fusage-cost-contracts) | v0.1.0 | Arkadiusz Adach | Framework-independent contracts and value objects for recording usage and cost… |
| 2026-12-22 14:18:43 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.109.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
