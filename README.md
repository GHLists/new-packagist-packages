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

## Latest list — 2026-12-28 17:23 UTC

New packages created between 2026-12-28 16:21 UTC and 2026-12-28 17:23 UTC.

[Full CSV](data/new-packagist-packages-2026-12-28T17-23-20-199262Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-28 16:21:23 | [mangati/abacatepay-sdk](https://www.nuget.org/packages/mangati%2Fabacatepay-sdk) | v0.1.0 | Rogério Lino | SDK PHP da AbacatePay: cobranças Pix e webhooks |
| 2026-12-28 16:21:23 | [mangati/bs2-sdk](https://www.nuget.org/packages/mangati%2Fbs2-sdk) | v0.1.0 | Rogério Lino | SDK PHP do BS2: boleto híbrido (boleto com Pix) |
| 2026-12-28 16:21:23 | [mangati/inter-sdk](https://www.nuget.org/packages/mangati%2Finter-sdk) | v0.1.0 | Rogério Lino | SDK PHP do Banco Inter: cobrança por boleto com Pix |
| 2026-12-28 16:21:23 | [mangati/woovi-sdk](https://www.nuget.org/packages/mangati%2Fwoovi-sdk) | v0.1.0 | Rogério Lino | SDK PHP da Woovi (OpenPix): cobranças Pix e webhooks |
| 2026-12-28 16:36:18 | [mangati/financial-core](https://www.nuget.org/packages/mangati%2Ffinancial-core) | v0.1.0 | Rogério Lino | Base comum dos SDKs financeiros da Mangati |
| 2026-12-28 16:39:37 | [sniperwolf/taggingjs](https://www.nuget.org/packages/sniperwolf%2Ftaggingjs) | v2.2.0 |  | A jQuery tag input with keyboard controls, validation and form fields. |
| 2026-12-28 16:52:03 | [tryhackx/flarum-topic-rating](https://www.nuget.org/packages/tryhackx%2Fflarum-topic-rating) | v2.7.7 | TryHackX | Star ratings for Flarum topics: half stars, a window with the spread of ratings… |
| 2026-12-28 16:52:07 | [tryhackx/flarum-magnet-link](https://www.nuget.org/packages/tryhackx%2Fflarum-magnet-link) | 2.12.2 | TryHackX | Magnet links for Flarum: a card with the name, size, seeders and clicks, and th… |
| 2026-12-28 16:52:12 | [tryhackx/flarum-cover-studio](https://www.nuget.org/packages/tryhackx%2Fflarum-cover-studio) | v2.4.5 | TryHackX | Profile covers with a position and zoom that anyone can set, kept in the FoF Up… |
| 2026-12-28 16:55:16 | [tryhackx/flarum-thumb-sliders](https://www.nuget.org/packages/tryhackx%2Fflarum-thumb-sliders) | v2.4.2 | TryHackX | Thumbnails of topics in the Flarum discussion list: a slider of the images from… |
| 2026-12-28 16:57:34 | [mmerlijn/laravel-file-store](https://www.nuget.org/packages/mmerlijn%2Flaravel-file-store) | v0.2 |  | A filesystem-only file manager for Laravel applications. |
| 2026-12-28 17:04:15 | [astral-php/astral-db-fake](https://www.nuget.org/packages/astral-php%2Fastral-db-fake) | 0.1.0 |  | Remplit la base vide d'une application Astral avec des données inventées |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
