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

## Latest list — 2026-12-26 09:21 UTC

New packages created between 2026-12-26 08:19 UTC and 2026-12-26 09:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-26T09-21-18-61711Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-26 08:36:35 | [abdulmoueed6alvi/quill-delta](https://www.nuget.org/packages/abdulmoueed6alvi%2Fquill-delta) | v0.1.0 | Abdul Moueed Alvi | Quill's Delta format for PHP: compose, transform, diff and invert rich text cha… |
| 2026-12-26 08:40:23 | [lyknjharod-oss/everygenai-studio](https://www.nuget.org/packages/lyknjharod-oss%2Feverygenai-studio) | v0.1.1 | Lyknj Harod | Capability registry, aspect-ratio normalizer, and backoff helpers for multi-mod… |
| 2026-12-26 08:40:51 | [lyknjharod-oss/forgegfx-safezone](https://www.nuget.org/packages/lyknjharod-oss%2Fforgegfx-safezone) | v0.1.1 | Lyknj Harod | Safe-zone bounding validation and WCAG contrast helpers for 16:9 Roblox thumbna… |
| 2026-12-26 08:41:02 | [lyknjharod-oss/forgegui-presets](https://www.nuget.org/packages/lyknjharod-oss%2Fforgegui-presets) | v0.1.1 | Lyknj Harod | Genre visual style tokens and multi-resolution typography scaling for 1920x1080… |
| 2026-12-26 08:45:43 | [abdulmoueed6alvi/i18next](https://www.nuget.org/packages/abdulmoueed6alvi%2Fi18next) | v0.1.0 | Abdul Moueed Alvi | i18next for PHP: read the same i18next JSON translation files as your React, Vu… |
| 2026-12-26 08:49:02 | [michalbiarda/module-who-cleared-my-cache](https://www.nuget.org/packages/michalbiarda%2Fmodule-who-cleared-my-cache) | 0.4.2 |  | Shows who clears the Magento 2 page cache and whether the product save behind i… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
