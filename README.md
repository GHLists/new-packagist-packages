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

## Latest list — 2026-12-23 17:19 UTC

New packages created between 2026-12-23 16:20 UTC and 2026-12-23 17:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-23T17-19-07-825346Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-23 16:42:28 | [biallo/copyrighter](https://www.nuget.org/packages/biallo%2Fcopyrighter) | 1.0.1 |  | Neos plugin drawing the copyright notice of an image into the image |
| 2026-12-23 16:47:39 | [tryhackx/flarum-advanced-pages](https://www.nuget.org/packages/tryhackx%2Fflarum-advanced-pages) | 2.4.4 | TryHackX | Create advanced custom pages with HTML, BBCode, Markdown, PHP, or plain text, f… |
| 2026-12-23 17:12:24 | [idempotencykit/core](https://www.nuget.org/packages/idempotencykit%2Fcore) | v0.1.0-beta.1 |  | Framework-independent IdempotencyKit identity and provider contracts |
| 2026-12-23 17:12:45 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.115.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |
| 2026-12-23 17:16:19 | [idempotencykit/http](https://www.nuget.org/packages/idempotencykit%2Fhttp) | v0.1.0-beta.1 |  | Framework-independent Standard and Transactional HTTP integration for PHP |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
