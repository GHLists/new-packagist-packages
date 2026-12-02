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

## Latest list — 2026-12-02 13:19 UTC

New packages created between 2026-12-02 12:20 UTC and 2026-12-02 13:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-02T13-19-23-841968Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-02 12:30:57 | [rossinipaolo/ti-ext-visualbuilder](https://www.nuget.org/packages/rossinipaolo%2Fti-ext-visualbuilder) | v1.0.0 | Paolo Rossini | Elementor-style live drag-and-drop Visual UI & Theme Builder for TastyIgniter v… |
| 2026-12-02 12:33:24 | [softproidea/php-helpers](https://www.nuget.org/packages/softproidea%2Fphp-helpers) | v1.1.0 |  | Framework-agnostic PHP helpers: IDs and OTPs, dates and time ranges, geo and ge… |
| 2026-12-02 12:37:20 | [mshkop/laravel-data-migrations](https://www.nuget.org/packages/mshkop%2Flaravel-data-migrations) | v3.0.0 | Mshkop; Jose Lorente | Data migrations for Laravel, kept apart from schema migrations (own table, fold… |
| 2026-12-02 12:41:02 | [kesabr/seo-kirby](https://www.nuget.org/packages/kesabr%2Fseo-kirby) | 1.1.2 | Kenan Brunner | SEO Plugin for Kirby |
| 2026-12-02 12:46:00 | [agilepixel/craft-alls-well](https://www.nuget.org/packages/agilepixel%2Fcraft-alls-well) | v1.0.0 | Agile Pixel | Connects a Craft CMS site to All's Well: reports its versions, plugins, adminis… |
| 2026-12-02 12:51:58 | [ozkanozcan/laravel-turkiye-kargo](https://www.nuget.org/packages/ozkanozcan%2Flaravel-turkiye-kargo) | v1.0.0 | Özkan Özcan | Laravel 11-13 Turkish carriers: carrier registry, tracking links, tracking numb… |
| 2026-12-02 12:52:34 | [agiledrop/moodle-block_faq_list](https://www.nuget.org/packages/agiledrop%2Fmoodle-block_faq_list) | v2.0.0 | Agiledrop ltd. | FAQ list block for Moodle |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
