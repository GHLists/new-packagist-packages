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

## Latest list — 2026-11-29 18:20 UTC

New packages created between 2026-11-29 17:21 UTC and 2026-11-29 18:20 UTC.

[Full CSV](data/new-packagist-packages-2026-11-29T18-20-59-467137Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-29 17:43:48 | [laravel-tipi/schema](https://www.nuget.org/packages/laravel-tipi%2Fschema) | v0.1.0 | Irakli | Declarative database schemas and safe migration generation for Laravel. |
| 2026-11-29 17:52:09 | [rbaezc/hexagen-app](https://www.nuget.org/packages/rbaezc%2Fhexagen-app) | v1.0.0 |  | Application skeleton for the HexaGen PHP framework. |
| 2026-11-29 17:54:00 | [sunnysideup/ai-llm-connector](https://www.nuget.org/packages/sunnysideup%2Fai-llm-connector) | 1.0.0 | Nicolaas Thiemen Francken | Sets up a unified way to connect to google, anthropic, and the not so nice chat… |
| 2026-11-29 17:59:49 | [abolaradev/laravel-dockerize](https://www.nuget.org/packages/abolaradev%2Flaravel-dockerize) | v1.1.0 |  | Docker tools for Laravel applications |
| 2026-11-29 18:03:16 | [sunnysideup/slideshowblock](https://www.nuget.org/packages/sunnysideup%2Fslideshowblock) | 1.0.0 | Nicolaas Thiemen Francken | Adds an elemental block to your Silverstripe website that looks like a slidesho… |
| 2026-11-29 18:09:41 | [klxm/consent_kit_base](https://www.nuget.org/packages/klxm%2Fconsent_kit_base) | 2.0.0-beta.1 | KLXM Crossmedia GmbH and cont… | Consent management core shared by KLXM Studio and REDAXO (consent_kit): checked… |
| 2026-11-29 18:09:44 | [klxm/consent_kit](https://www.nuget.org/packages/klxm%2Fconsent_kit) | 2.0.0-beta.1 | Thomas Skerbis; KLXM Crossmed… | Consent management (cookie banner) for REDAXO 6 on the shared core klxm/consent… |
| 2026-11-29 18:14:13 | [sad_spirit/quickform2-json-renderer](https://www.nuget.org/packages/sad_spirit%2Fquickform2-json-renderer) | v0.1.0 | Alexey Borzov | A renderer for pear/HTML_QuickForm2 serializing the form so that it can be rebu… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
