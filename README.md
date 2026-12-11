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

## Latest list — 2026-12-11 16:19 UTC

New packages created between 2026-12-11 15:20 UTC and 2026-12-11 16:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-11T16-19-17-650908Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-11 15:21:14 | [adachsoft/image-processing](https://www.nuget.org/packages/adachsoft%2Fimage-processing) | v0.1.0 |  | GD-based image processing: background removal, trimming, resizing and sprite sh… |
| 2026-12-11 15:23:17 | [adachsoft/workflow-step-event-trigger](https://www.nuget.org/packages/adachsoft%2Fworkflow-step-event-trigger) | v0.1.0 | Arkadiusz Adach | A workflow step for publishing events through the AdachSoft event-trigger contr… |
| 2026-12-11 15:27:45 | [adachsoft/mailbox-api-client](https://www.nuget.org/packages/adachsoft%2Fmailbox-api-client) | v0.1.0 | Arkadiusz Adach | HTTP client for the mailbox-api service: sends e-mail through a mailbox via ada… |
| 2026-12-11 15:28:48 | [eugeneerg/telegram-bot-api-client-symfony](https://www.nuget.org/packages/eugeneerg%2Ftelegram-bot-api-client-symfony) | 0.1.0 | EugeneErg | Symfony bundle for eugeneerg/telegram-bot-api-client: services, a webhook contr… |
| 2026-12-11 15:35:45 | [fronx/laravel-one-time-codes](https://www.nuget.org/packages/fronx%2Flaravel-one-time-codes) | v1.0.0 | Fronx Team | One-time codes for Laravel: issue a short code to an address or to a model, sen… |
| 2026-12-11 15:41:19 | [tkotosz/cloudevents-outbox](https://www.nuget.org/packages/tkotosz%2Fcloudevents-outbox) | 0.1.0 |  | Record CloudEvents through a transactional outbox: framework-free core, Symfony… |
| 2026-12-11 15:42:15 | [tkotosz/graphql-federation](https://www.nuget.org/packages/tkotosz%2Fgraphql-federation) | 0.1.0 |  | Schema-first GraphQL Federation v2 subgraphs on webonyx/graphql-php: your SDL a… |
| 2026-12-11 15:46:02 | [adachsoft/workflow-step-image](https://www.nuget.org/packages/adachsoft%2Fworkflow-step-image) | v0.1.0 |  | Reusable workflow steps for image processing and image generation. |
| 2026-12-11 15:52:06 | [namirasoft/api-release](https://www.nuget.org/packages/namirasoft%2Fapi-release) | 1.5.0 | Amir Abolhasani | Namira Software Corporation API Release PHP Package |
| 2026-12-11 15:52:55 | [eugene-erg/regex-grammar](https://www.nuget.org/packages/eugene-erg%2Fregex-grammar) | 1.0.0 |  | Recursive PCRE patterns as parsers: (?(DEFINE)…), (?&name) and (?R) become a PE… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
