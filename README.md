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

## Latest list — 2026-12-26 06:19 UTC

New packages created between 2026-12-26 05:21 UTC and 2026-12-26 06:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-26T06-19-42-732903Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-26 05:22:33 | [ngesend/ngesend-laravel](https://www.nuget.org/packages/ngesend%2Fngesend-laravel) | v0.1.0 | ngesend | Official Laravel Mailer integration and Facade for the ngesend transactional em… |
| 2026-12-26 05:24:15 | [clarynaa/seat-hr-tools](https://www.nuget.org/packages/clarynaa%2Fseat-hr-tools) | v0.1.1 |  | Diplomacy, blacklist and recruitment workflows for SeAT 5 |
| 2026-12-26 06:02:22 | [iquesters/social-engagement](https://www.nuget.org/packages/iquesters%2Fsocial-engagement) | v1.0.0 | Pritam Bag | Instagram galleries for organisations and their events: people post with the ev… |
| 2026-12-26 06:05:35 | [tryhackx/flarum-advanced-pages](https://www.nuget.org/packages/tryhackx%2Fflarum-advanced-pages) | 2.6.0 | TryHackX | Pages of your own: Markdown, BBCode, plain text, HTML, PHP and redirects, in a… |
| 2026-12-26 06:13:16 | [angeo/module-ai-model-check](https://www.nuget.org/packages/angeo%2Fmodule-ai-model-check) | 1.0.0 |  | Shows which AI models a Magento 2 store uses, when each one stops, and what to… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
