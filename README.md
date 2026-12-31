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

## Latest list — 2026-12-31 20:20 UTC

New packages created between 2026-12-31 19:22 UTC and 2026-12-31 20:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-31T20-20-47-296141Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-31 19:34:12 | [forumwright/ai-connect](https://www.nuget.org/packages/forumwright%2Fai-connect) | 0.1.0 | Forumwright | Members ask their own AI app about your community. It sees what they see. |
| 2026-12-31 19:35:52 | [diepxuan/laravel-catalog](https://www.nuget.org/packages/diepxuan%2Flaravel-catalog) | 5.3.4 | Tran Ngoc Duc | Catalog package for DXPanel |
| 2026-12-31 19:50:58 | [rojson/extension](https://www.nuget.org/packages/rojson%2Fextension) | v0.5.0 | Renato Oliva | PHP extension that reads and writes .rojson files in native code |
| 2026-12-31 19:50:58 | [rojson/rojson](https://www.nuget.org/packages/rojson%2Frojson) | v0.5.0 | Renato Oliva | Stores and transports data in .rojson files. Each field name is written once, a… |
| 2026-12-31 19:59:13 | [ulinzilogs/ulinzilogs](https://www.nuget.org/packages/ulinzilogs%2Fulinzilogs) | v0.3.0 | PashyGeek | Security logging for Laravel and plain PHP. Blocks attacks and explains errors. |
| 2026-12-31 20:11:15 | [infrangible/m2-customer-group-purchase](https://www.nuget.org/packages/infrangible%2Fm2-customer-group-purchase) | 1.0.0 | Andreas Knollmann | Moves customers into another customer group when they buy and pay certain produ… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
