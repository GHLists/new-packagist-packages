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

## Latest list — 2026-12-08 20:19 UTC

New packages created between 2026-12-08 19:22 UTC and 2026-12-08 20:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-08T20-19-11-083476Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-08 19:25:33 | [ghostchat-dev/craft-ghostchat](https://www.nuget.org/packages/ghostchat-dev%2Fcraft-ghostchat) | 0.1.0 | GhostChat | Adds GhostChat live chat to your Craft site: a lightweight, privacy-first chat… |
| 2026-12-08 19:44:49 | [yoha/afromessage-php](https://www.nuget.org/packages/yoha%2Fafromessage-php) | v1.0.1 |  | A PHP SDK for the AfroMessage SMS API |
| 2026-12-08 19:59:19 | [componenta/file-lock](https://www.nuget.org/packages/componenta%2Ffile-lock) | v1.0.0 |  | Local file synchronization with explicit lock ownership and monotonic deadlines |
| 2026-12-08 20:05:05 | [componenta/cqrs-queue](https://www.nuget.org/packages/componenta%2Fcqrs-queue) | v1.0.0 |  | Explicit, allowlisted CQRS command publication and synchronous queue consumptio… |
| 2026-12-08 20:05:05 | [componenta/filesystem-memory](https://www.nuget.org/packages/componenta%2Ffilesystem-memory) | v1.0.0 |  | Process-local reference filesystem adapter |
| 2026-12-08 20:05:05 | [componenta/middleware-legacy](https://www.nuget.org/packages/componenta%2Fmiddleware-legacy) | v1.0.0 |  | Explicit single-pass and double-pass adapters for PSR-15 middleware |
| 2026-12-08 20:08:15 | [componenta/filesystem-local](https://www.nuget.org/packages/componenta%2Ffilesystem-local) | v1.0.0 |  | Local filesystem adapter for trusted Linux storage roots |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
