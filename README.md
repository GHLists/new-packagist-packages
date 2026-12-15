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

## Latest list — 2026-12-15 21:22 UTC

New packages created between 2026-12-15 20:19 UTC and 2026-12-15 21:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-15T21-22-59-958808Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-15 20:24:57 | [foamycastle/uuid](https://www.nuget.org/packages/foamycastle%2Fuuid) | 0.1.1 |  | A UUID generator |
| 2026-12-15 20:43:00 | [l2ernestoo/nitgt-client](https://www.nuget.org/packages/l2ernestoo%2Fnitgt-client) | v1.0.0 |  | Cliente Laravel de LC-NitGT para validar NIT de Guatemala y consultar el nombre… |
| 2026-12-15 20:43:24 | [toweringmedia/module-order-grid-multi-id-search](https://www.nuget.org/packages/toweringmedia%2Fmodule-order-grid-multi-id-search) | 1.0.0 | Towering Media | Restore comma- and space-separated multi-order ID search in the Mage-OS and Mag… |
| 2026-12-15 21:02:16 | [kinetis/eventloop-revolt-bridge](https://www.nuget.org/packages/kinetis%2Feventloop-revolt-bridge) | v1.0.0 | Alon Noy | Runs Revolt on the Kinetis event loop extension as a drop-in replacement, so ex… |
| 2026-12-15 21:08:11 | [keruyphp/keruy-ui](https://www.nuget.org/packages/keruyphp%2Fkeruy-ui) | v1.0.0 |  | A fluent PHP wrapper for Caelrik UI. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
