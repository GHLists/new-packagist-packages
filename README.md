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

## Latest list — 2026-11-30 17:20 UTC

New packages created between 2026-11-30 16:22 UTC and 2026-11-30 17:20 UTC.

[Full CSV](data/new-packagist-packages-2026-11-30T17-20-34-330672Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-30 16:36:20 | [survos/lecto-php](https://www.nuget.org/packages/survos%2Flecto-php) | 2.46.10 |  | PHP client for the Lecto Translation API (v2 LLM translation, batching, glossar… |
| 2026-11-30 16:49:43 | [owner888/php-async](https://www.nuget.org/packages/owner888%2Fphp-async) | v1.0.0 |  | Zero-dependency pure-PHP Fiber runtime with pluggable scheduling, native I/O po… |
| 2026-11-30 16:57:52 | [owlwire/filament-ai-prompter](https://www.nuget.org/packages/owlwire%2Ffilament-ai-prompter) | v1.0.0 | Owlwire | An AI assistant prompt for Filament panels: ask questions about your data, ment… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
