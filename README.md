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

## Latest list — 2026-12-17 19:22 UTC

New packages created between 2026-12-17 18:20 UTC and 2026-12-17 19:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-17T19-22-27-434398Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-17 18:24:29 | [small/swoole-workflow-manager](https://www.nuget.org/packages/small%2Fswoole-workflow-manager) | 0.1.0-RC1 | Sébastien Kus | Persistent, versioned and multi-format BPMN document management for Small Swool… |
| 2026-12-17 18:25:23 | [mage2expert/hyva-compat-cancel-order](https://www.nuget.org/packages/mage2expert%2Fhyva-compat-cancel-order) | 1.0.0 | Magento Expert | Hyvä Theme compatibility module for Mage2Expert Cancel Order (mage2expert/modul… |
| 2026-12-17 18:25:33 | [small/swoole-workflow-bundle](https://www.nuget.org/packages/small%2Fswoole-workflow-bundle) | 0.1.0-RC1 | Sébastien Kus | Symfony integration for Small Swoole Workflow and its database-backed BPMN mana… |
| 2026-12-17 18:55:05 | [gouveatech/http](https://www.nuget.org/packages/gouveatech%2Fhttp) | v0.1.0 | Angelo Gouvea | A PSR-based HTTP layer for the GouveaTech PHP Framework, including SAPI integra… |
| 2026-12-17 19:02:21 | [mage2expert/hyva-compat-shopby-brand](https://www.nuget.org/packages/mage2expert%2Fhyva-compat-shopby-brand) | 1.0.0 | Magento Expert | Hyvä Theme compatibility module for Mage2Expert Shop By Brand (mage2expert/modu… |
| 2026-12-17 19:07:43 | [se7enxweb/exp_app_connect](https://www.nuget.org/packages/se7enxweb%2Fexp_app_connect) | 0.1.0 | 7x | Exponential App Connect: connects a site to the Exponential App. Registers the… |
| 2026-12-17 19:08:55 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.98.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |
| 2026-12-17 19:19:40 | [mage2expert/hyva-compat-limit-cart](https://www.nuget.org/packages/mage2expert%2Fhyva-compat-limit-cart) | 1.0.0 | Magento Expert | Hyvä Theme compatibility module for Mage2Expert Limit Cart Quantity (mage2exper… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
