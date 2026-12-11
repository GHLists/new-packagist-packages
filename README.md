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

## Latest list — 2026-12-11 08:20 UTC

New packages created between 2026-12-11 07:22 UTC and 2026-12-11 08:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-11T08-20-46-707558Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-11 07:24:43 | [uxcode-fr/sender-bounce](https://www.nuget.org/packages/uxcode-fr%2Fsender-bounce) | 0.2.0 | Arnaud Lemercier | Stop sending to addresses that bounce: signed Return-Path, delivery status noti… |
| 2026-12-11 07:55:25 | [igamingtools/igaming-tools](https://www.nuget.org/packages/igamingtools%2Figaming-tools) | v0.1.0 | iGaming Tools | PHP client for the iGaming Tools REST API: online slot specs, game studios, reg… |
| 2026-12-11 08:02:18 | [semitexa/assistant](https://www.nuget.org/packages/semitexa%2Fassistant) | 2026.12.11.0646 | Semitexa | Semitexa Assistant - the agent layer on top of semitexa/llm: planner, skills, p… |
| 2026-12-11 08:13:35 | [airobushotpot/stencil-print-calibration](https://www.nuget.org/packages/airobushotpot%2Fstencil-print-calibration) | v0.1.0 |  | Calculate a corrected stencil print size from a measured calibration ruler. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
