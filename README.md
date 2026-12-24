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

## Latest list — 2026-12-24 19:22 UTC

New packages created between 2026-12-24 18:19 UTC and 2026-12-24 19:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-24T19-22-23-874026Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-24 18:26:47 | [diepxuan/laravel-catalog](https://www.nuget.org/packages/diepxuan%2Flaravel-catalog) | 3.8.8 | Tran Ngoc Duc | Catalog package for DXPanel |
| 2026-12-24 18:42:06 | [footballsoccerapi/client](https://www.nuget.org/packages/footballsoccerapi%2Fclient) | v1.0.0 | Football Soccer API | Official PHP client for the Football Soccer API: football results since 2012, l… |
| 2026-12-24 18:46:23 | [thiagogomesverissimo/moodle-mod_iassign](https://www.nuget.org/packages/thiagogomesverissimo%2Fmoodle-mod_iassign) | 1.0.1 |  | iAssign (Interactive Assignment) activity module for Moodle |
| 2026-12-24 18:46:37 | [kramkit/module-checkout-fields](https://www.nuget.org/packages/kramkit%2Fmodule-checkout-fields) | v2.0.0 |  | Conditional checkout fields and order attributes for Magento 2 |
| 2026-12-24 18:47:52 | [thiagogomesverissimo/moodle-block_iassign_block](https://www.nuget.org/packages/thiagogomesverissimo%2Fmoodle-block_iassign_block) | 1.0.2 |  | iAssign block for Moodle |
| 2026-12-24 18:48:07 | [thiagogomesverissimo/moodle-filter_iassign_filter](https://www.nuget.org/packages/thiagogomesverissimo%2Fmoodle-filter_iassign_filter) | 1.0.2 |  | iAssign filter for Moodle |
| 2026-12-24 19:13:13 | [odiseoteam/sylius-theme-editor-plugin](https://www.nuget.org/packages/odiseoteam%2Fsylius-theme-editor-plugin) | v0.1.0 |  | Visual theme editor for Sylius: sections, blocks and theme settings with live p… |
| 2026-12-24 19:15:46 | [sanzgrapher/swippable-notification](https://www.nuget.org/packages/sanzgrapher%2Fswippable-notification) | v1.0.0 | Narayan Dhakal | A Filament plugin for swipe-to-close notifications. By Narayan Dhakal (sanzgrap… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
