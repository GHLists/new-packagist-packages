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

## Latest list — 2026-12-24 23:20 UTC

New packages created between 2026-12-24 22:22 UTC and 2026-12-24 23:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-24T23-20-45-493779Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-24 22:32:59 | [philsquare/dev-login](https://www.nuget.org/packages/philsquare%2Fdev-login) | v1.0.0 | Phil Mareu | A one-click developer login button for Laravel apps running locally, on any hos… |
| 2026-12-24 22:36:45 | [matheu46/moodle-mod_dialoguebuilder](https://www.nuget.org/packages/matheu46%2Fmoodle-mod_dialoguebuilder) | v0.1.3 | Matheus Mathias | Moodle activity module where students create, play back, and export interactive… |
| 2026-12-24 22:41:35 | [urgesta/craft-hotspots](https://www.nuget.org/packages/urgesta%2Fcraft-hotspots) | 1.0.0 | Urgesta AS | An image hotspots field for Craft CMS: pick an image, click to place labelled p… |
| 2026-12-24 22:42:04 | [iqson/iqson](https://www.nuget.org/packages/iqson%2Fiqson) | v0.1.0 | IQ Son | PHP client for the IQ Son API: ask AI models, stream answers, list models and r… |
| 2026-12-24 22:51:35 | [urgesta/craft-page-lock](https://www.nuget.org/packages/urgesta%2Fcraft-page-lock) | 1.0.0 | Urgesta AS | Password-protect front-end pages in Craft CMS by entry, section or URL pattern,… |
| 2026-12-24 22:51:43 | [urgesta/craft-default-text](https://www.nuget.org/packages/urgesta%2Fcraft-default-text) | 1.0.0 | Urgesta AS | A plain text field for Craft CMS 5 that falls back to a default the author sets… |
| 2026-12-24 22:51:51 | [urgesta/craft-dummy-content](https://www.nuget.org/packages/urgesta%2Fcraft-dummy-content) | 1.0.0 | Urgesta AS | Fills chosen sections with made-up entries for every field type, and removes on… |
| 2026-12-24 23:11:37 | [urgesta/craft-stars](https://www.nuget.org/packages/urgesta%2Fcraft-stars) | 1.0.0 | Urgesta AS | Star or thumbs ratings for Craft entries, one vote per browser, no IP address s… |
| 2026-12-24 23:11:44 | [urgesta/craft-activity-log](https://www.nuget.org/packages/urgesta%2Fcraft-activity-log) | 1.0.0 | Urgesta AS | An activity log for Craft CMS 5: who saved, deleted, restored or moved content,… |
| 2026-12-24 23:11:52 | [urgesta/craft-srcset](https://www.nuget.org/packages/urgesta%2Fcraft-srcset) | 1.0.0 | Urgesta AS | A Twig function that builds responsive img and picture markup from Craft's own… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
