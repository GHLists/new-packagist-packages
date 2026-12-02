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

## Latest list — 2026-12-02 11:19 UTC

New packages created between 2026-12-02 10:20 UTC and 2026-12-02 11:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-02T11-19-39-274155Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-02 10:22:57 | [samaun/laravel-notify](https://www.nuget.org/packages/samaun%2Flaravel-notify) | v0.1.0 |  | Beautiful, customizable toast notifications for Laravel. |
| 2026-12-02 10:35:31 | [robschmitt/motogp-analysis-parser](https://www.nuget.org/packages/robschmitt%2Fmotogp-analysis-parser) | v1.0.0 | Rob Schmitt | Parses the lap-by-lap Analysis PDFs published for MotoGP sessions into structur… |
| 2026-12-02 10:39:16 | [softcomtecnologia/sped-nfe](https://www.nuget.org/packages/softcomtecnologia%2Fsped-nfe) | v5.0.127.2 | Roberto L. Machado; Comunidad… | API para geração e comunicação da NFe e NFCe com as SEFAZ autorizadoras. |
| 2026-12-02 10:43:30 | [concept7/statamic-data-layer-connector](https://www.nuget.org/packages/concept7%2Fstatamic-data-layer-connector) | v1.0.1 |  | Push Google Tag Manager dataLayer events after Statamic form submissions, confi… |
| 2026-12-02 10:51:13 | [cartrade/anpr](https://www.nuget.org/packages/cartrade%2Fanpr) | v1.0.0 |  | Indian number plate reader (ANPR) for PHP: detects and reads vehicle plates in… |
| 2026-12-02 10:56:39 | [platon-net/openapi-php-simple](https://www.nuget.org/packages/platon-net%2Fopenapi-php-simple) | v1.0.0 |  | Lightweight PHP client for OpenAPI and REST APIs. |
| 2026-12-02 11:00:25 | [apimediaru/laravel-thumbnails](https://www.nuget.org/packages/apimediaru%2Flaravel-thumbnails) | v0.1.0 |  | Laravel thumbnail requests for Blade and PHP. |
| 2026-12-02 11:17:00 | [x-dep/chat-bundle](https://www.nuget.org/packages/x-dep%2Fchat-bundle) | v1.0.0 | x-dep contributors | Local storage for x-dep/ai-bundle chats: conversations, messages and photos wit… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
