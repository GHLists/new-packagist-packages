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

## Latest list — 2026-12-12 08:21 UTC

New packages created between 2026-12-12 07:21 UTC and 2026-12-12 08:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-12T08-21-22-638214Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-12 07:37:50 | [catlyn/sso-bundle](https://www.nuget.org/packages/catlyn%2Fsso-bundle) | v1.0.1 | Vezo Labs | Single sign-on for Catlyn: Microsoft Entra ID and OpenID Connect login, role ma… |
| 2026-12-12 07:37:54 | [catlyn/cloud-storage-bundle](https://www.nuget.org/packages/catlyn%2Fcloud-storage-bundle) | v1.0.0 | Vezo Labs | Cloud asset storage for Catlyn: keep assets, thumbnails and versions on Amazon… |
| 2026-12-12 07:37:57 | [catlyn/ai-assistant-bundle](https://www.nuget.org/packages/catlyn%2Fai-assistant-bundle) | v1.0.0 | Vezo Labs | AI assistant for Catlyn: find, create, update and export product data by asking… |
| 2026-12-12 07:38:01 | [catlyn/data-quality-bundle](https://www.nuget.org/packages/catlyn%2Fdata-quality-bundle) | v1.0.0 | Vezo Labs | Weighted data quality rules and scores for Catlyn data objects. |
| 2026-12-12 08:01:22 | [latchberry/latchberry](https://www.nuget.org/packages/latchberry%2Flatchberry) | v1.0.0 |  | Official PHP SDK for Latchberry software licensing: activate and validate licen… |
| 2026-12-12 08:13:26 | [php-concept/extension-filesystem-flysystem](https://www.nuget.org/packages/php-concept%2Fextension-filesystem-flysystem) | v3.1.5 |  | Concept Filesystem extension — Flysystem operators via named registry and defau… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
