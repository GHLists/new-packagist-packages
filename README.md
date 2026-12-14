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

## Latest list — 2026-12-14 10:21 UTC

New packages created between 2026-12-14 09:21 UTC and 2026-12-14 10:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-14T10-21-28-916891Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-14 09:36:18 | [m02xime/laravel-mcp-list-changed](https://www.nuget.org/packages/m02xime%2Flaravel-mcp-list-changed) | v1.0.0 | Maxime | Stream MCP list changed notifications (tools, prompts, resources) from Laravel… |
| 2026-12-14 09:41:04 | [se7enxweb/exp_find_relevance](https://www.nuget.org/packages/se7enxweb%2Fexp_find_relevance) | 1.0.0 | 7x | Exponential Find Relevance: named relevance profiles for ezfind (Solr) searches… |
| 2026-12-14 09:45:47 | [se7enxweb/exp_find_index_extras](https://www.nuget.org/packages/se7enxweb%2Fexp_find_index_extras) | 1.0.0 | 7x | Exponential Find Index Extras: ready index-time plugins for ezfind (ancestor na… |
| 2026-12-14 09:48:26 | [se7enxweb/exp_image_filters](https://www.nuget.org/packages/se7enxweb%2Fexp_image_filters) | 1.0.0 | 7x | Exponential image alias filters for exact sizes: fill to an exact size around t… |
| 2026-12-14 09:55:54 | [smsbayim/smsbayim-php](https://www.nuget.org/packages/smsbayim%2Fsmsbayim-php) | v0.1.0 | SMSBayim | SMSBayim REST API v1 için resmi PHP istemcisi: SMS gönderimi, gönderim durumu,… |
| 2026-12-14 09:57:34 | [reflys/api-php](https://www.nuget.org/packages/reflys%2Fapi-php) | v0.4.0 | Reflys | Official PHP client for the Reflys API v1 (contacts, conversations, WhatsApp me… |
| 2026-12-14 10:03:43 | [enabel/feedback-bundle](https://www.nuget.org/packages/enabel%2Ffeedback-bundle) | v0.1.0 | Damien LAGAE | Feedback widget for Enabel Symfony applications: a same-origin controller relay… |
| 2026-12-14 10:09:39 | [se7enxweb/exp-response-headers-bundle](https://www.nuget.org/packages/se7enxweb%2Fexp-response-headers-bundle) | 1.0.0 | 7x | One place for the HTTP response headers of an Exponential Platform site: YAML h… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
