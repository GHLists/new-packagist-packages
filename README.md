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

## Latest list — 2026-12-26 15:20 UTC

New packages created between 2026-12-26 14:19 UTC and 2026-12-26 15:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-26T15-20-30-567071Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-26 14:22:12 | [fwdpdev/bouncer](https://www.nuget.org/packages/fwdpdev%2Fbouncer) | v1.0.0 |  | Short-lived signed tokens between Laravel apps |
| 2026-12-26 14:24:26 | [clauxel/mirofish-stance-flows](https://www.nuget.org/packages/clauxel%2Fmirofish-stance-flows) | v1.0.0 |  | Compare agent stances across simulation rounds and separate changes of opinion… |
| 2026-12-26 14:35:57 | [modernerp/mtconnect](https://www.nuget.org/packages/modernerp%2Fmtconnect) | v0.3.0 |  | A framework-independent PHP client for MTConnect agents, supporting device disc… |
| 2026-12-26 14:38:41 | [daryl-peterson/librenms-maint](https://www.nuget.org/packages/daryl-peterson%2Flibrenms-maint) | v0.0.3 | Daryl Peterson | LibreNMS plugin for processing and posting maintenance notices and tracking unf… |
| 2026-12-26 14:40:01 | [clauxel/aiprediction-forecast-score](https://www.nuget.org/packages/clauxel%2Faiprediction-forecast-score) | v1.0.0 |  | Score resolved binary forecasts with Brier score, log loss and calibration bins… |
| 2026-12-26 14:44:45 | [boreal-hub/sdk](https://www.nuget.org/packages/boreal-hub%2Fsdk) | v0.1.0 |  | SDK PHP das APIs da Boreal Sistemas: Hub, Dispara, Gostei e Vazei. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
