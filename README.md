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

## Latest list — 2026-12-19 09:23 UTC

New packages created between 2026-12-19 08:20 UTC and 2026-12-19 09:23 UTC.

[Full CSV](data/new-packagist-packages-2026-12-19T09-23-03-480424Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-19 08:39:19 | [adachsoft/agent-sessions-sdk](https://www.nuget.org/packages/adachsoft%2Fagent-sessions-sdk) | v0.1.0 | Arkadiusz Adach | Read-only PHP SDK for Agent Sessions |
| 2026-12-19 08:39:20 | [adachsoft/agent-sessions-tool](https://www.nuget.org/packages/adachsoft%2Fagent-sessions-tool) | v0.1.0 | Arkadiusz Adach | Read-only Agent Sessions tool for adachsoft/ai-tool-call |
| 2026-12-19 08:54:39 | [noor-infotech/php-upi-payload](https://www.nuget.org/packages/noor-infotech%2Fphp-upi-payload) | v0.1.0 | Noor Infotech & Software Solu… | A small, framework-free PHP library for building and parsing validated UPI paym… |
| 2026-12-19 08:59:48 | [adachsoft/workflow-step-action](https://www.nuget.org/packages/adachsoft%2Fworkflow-step-action) | v0.1.0 | Arkadiusz Adach | Workflow step for executing actions in AdachSoft workflows |
| 2026-12-19 09:01:42 | [adachsoft/event-trigger-mqtt](https://www.nuget.org/packages/adachsoft%2Fevent-trigger-mqtt) | v0.1.0 | Arkadiusz Adach | Convert incoming MQTT messages into application events. |
| 2026-12-19 09:04:34 | [adachsoft/workflow-step-mqtt](https://www.nuget.org/packages/adachsoft%2Fworkflow-step-mqtt) | v0.1.0 | Arkadiusz Adach | MQTT publishing and message-reading workflow steps for AdachSoft Workflow. |
| 2026-12-19 09:11:10 | [xmen/zarinpal](https://www.nuget.org/packages/xmen%2Fzarinpal) | v4.3.0 | Farid Aghili; A1gard | Zarinpal library for Laravel. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
