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

## Latest list — 2026-12-09 00:22 UTC

New packages created between 2026-12-08 23:20 UTC and 2026-12-09 00:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-09T00-22-16-60932Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-08 23:32:26 | [su-sws/colorbox](https://www.nuget.org/packages/su-sws%2Fcolorbox) | 1.7.0 | Jack Moore; Paul McKibben | jQuery lightbox and modal window plugin. Packaged as a Drupal library for the d… |
| 2026-12-08 23:40:03 | [idei/usim-project](https://www.nuget.org/packages/idei%2Fusim-project) | v0.6.4 |  | USIM Laravel Base Project. |
| 2026-12-09 00:01:49 | [ernestdefoe/encore](https://www.nuget.org/packages/ernestdefoe%2Fencore) | 1.0.0 | Ernest Defoe | Discussions that post themselves on a schedule: weekly threads, daily check-ins… |
| 2026-12-09 00:05:22 | [ernestdefoe/pacer](https://www.nuget.org/packages/ernestdefoe%2Fpacer) | 1.0.0 | Ernest Defoe | Limit how many new discussions each member can start in a tag: N every X days,… |
| 2026-12-09 00:07:19 | [adamblansett/laravel-ai-egress-guard](https://www.nuget.org/packages/adamblansett%2Flaravel-ai-egress-guard) | v0.1.0 | Adam Blansett | Outbound AI/LLM egress guard for Laravel: secret & PII redaction, Luhn card scr… |
| 2026-12-09 00:17:36 | [verbb/forest](https://www.nuget.org/packages/verbb%2Fforest) | 1.0.0 | Verbb | A Craft CMS plugin that adds Twig functions, filters and tests for text, HTML,… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
