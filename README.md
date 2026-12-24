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

## Latest list — 2026-12-24 22:22 UTC

New packages created between 2026-12-24 21:20 UTC and 2026-12-24 22:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-24T22-22-41-634221Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-24 21:27:04 | [sagitta/router](https://www.nuget.org/packages/sagitta%2Frouter) | v1.0.0 | Mohammadmahdi Taheri | A fast HTTP router for PHP that compiles your routes to plain PHP code |
| 2026-12-24 21:50:11 | [gouveatech/charts](https://www.nuget.org/packages/gouveatech%2Fcharts) | v0.1.0 | Angelo Gouvea | Accessible server-rendered SVG sparklines and simple bar charts for PHP. |
| 2026-12-24 22:09:43 | [urgesta/craft-option-source](https://www.nuget.org/packages/urgesta%2Fcraft-option-source) | 1.0.0 | Urgesta AS | Dropdown, radio button, checkbox and multi-select fields whose options come fro… |
| 2026-12-24 22:09:52 | [urgesta/craft-language-door](https://www.nuget.org/packages/urgesta%2Fcraft-language-door) | 1.0.0 | Urgesta AS | Sends a first-time visitor to the site in their browser's language, once, with… |
| 2026-12-24 22:10:01 | [urgesta/craft-polls](https://www.nuget.org/packages/urgesta%2Fcraft-polls) | 1.0.0 | Urgesta AS | Polls for Craft CMS 5: one question, 2 to 10 answers, repeat votes stopped with… |
| 2026-12-24 22:10:09 | [urgesta/craft-minify](https://www.nuget.org/packages/urgesta%2Fcraft-minify) | 1.0.0 | Urgesta AS | Shrinks the HTML of your Craft CMS pages with a {% minify %} Twig tag or one sw… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
