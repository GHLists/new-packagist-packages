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

## Latest list — 2027-01-02 18:19 UTC

New packages created between 2027-01-02 17:19 UTC and 2027-01-02 18:19 UTC.

[Full CSV](data/new-packagist-packages-2027-01-02T18-19-26-561683Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2027-01-02 17:24:24 | [gooyer/framework](https://www.nuget.org/packages/gooyer%2Fframework) | v0.2.0 | Łukasz Grajewski | Minimal PHP framework on Swoole |
| 2027-01-02 17:27:54 | [cloakwp/acf-presets](https://www.nuget.org/packages/cloakwp%2Facf-presets) | v0.2.0 |  | Reusable ACF fields and field sets for WordPress themes and plugins. |
| 2027-01-02 18:02:09 | [klxm/search](https://www.nuget.org/packages/klxm%2Fsearch) | 1.0.0-beta.1 | Thomas Skerbis; KLXM Crossmed… | Website search for REDAXO 6: full-text index of the published pages with typo t… |
| 2027-01-02 18:03:22 | [klxm/proxy](https://www.nuget.org/packages/klxm%2Fproxy) | 1.0.0-beta.1 | Thomas Skerbis; KLXM Crossmed… | Central proxy for external resources in REDAXO 6: addons register their sources… |
| 2027-01-02 18:03:25 | [klxm/data_picker](https://www.nuget.org/packages/klxm%2Fdata_picker) | 1.0.0-beta.1 | Thomas Skerbis; KLXM Crossmed… | Data picker for REDAXO 6: search, pick and sort records of any table in modules… |
| 2027-01-02 18:03:28 | [klxm/fluid_starter](https://www.nuget.org/packages/klxm%2Ffluid_starter) | 1.0.0-beta.1 | Thomas Skerbis; KLXM Crossmed… | fluid starter – the simple start with fluid plus (REDAXO 6): a small, ordinary… |
| 2027-01-02 18:06:22 | [cloakwp/block-styles](https://www.nuget.org/packages/cloakwp%2Fblock-styles) | v0.1.0 |  | Compile scoped responsive, interaction and visibility CSS for headless WordPres… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
