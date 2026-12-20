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

## Latest list — 2026-12-20 20:50 UTC

New packages created between 2026-12-20 19:48 UTC and 2026-12-20 20:50 UTC.

[Full CSV](data/new-packagist-packages-2026-12-20T20-50-39-102803Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-20 19:51:15 | [paymos/fusio-adapter-paymos](https://www.nuget.org/packages/paymos%2Ffusio-adapter-paymos) | v1.0.0 | Paymos Labs | Official Paymos crypto payment gateway adapter for Fusio API Management with Me… |
| 2026-12-20 19:52:50 | [transcriptfetch/neuron-ai](https://www.nuget.org/packages/transcriptfetch%2Fneuron-ai) | v1.0.1 | TranscriptFetch | TranscriptFetch toolkit for Neuron AI: YouTube, TikTok and Instagram transcript… |
| 2026-12-20 20:07:44 | [vojtechvanek/laravel-ai-idempotent-tools](https://www.nuget.org/packages/vojtechvanek%2Flaravel-ai-idempotent-tools) | v0.1.0 | Vojtěch Vaněk | At-most-once execution for side-effecting laravel/ai agent tools, across queue… |
| 2026-12-20 20:12:20 | [core45/filament-spatie-media-alt](https://www.nuget.org/packages/core45%2Ffilament-spatie-media-alt) | v1.0.0 | core45 | Alt text editing for images uploaded with Filament's Spatie Media Library plugi… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
