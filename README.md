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

## Latest list — 2026-12-10 00:19 UTC

New packages created between 2026-12-09 23:19 UTC and 2026-12-10 00:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-10T00-19-02-895345Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-09 23:27:17 | [infrangible/m2-import-customer-csv](https://www.nuget.org/packages/infrangible%2Fm2-import-customer-csv) | 1.0.0 | Andreas Knollmann | Imports customers and their addresses from CSV files: upload in the admin or fi… |
| 2026-12-09 23:51:54 | [leafs/shop](https://www.nuget.org/packages/leafs%2Fshop) | v0.1.1 |  | Shoply: an ecommerce admin and API that installs into a Leaf MVC app |
| 2026-12-10 00:05:41 | [xdevplatform/chat-xdk](https://www.nuget.org/packages/xdevplatform%2Fchat-xdk) | v0.8.2 |  | Encryption SDK for X Chat (encrypted Direct Messages) — PHP ext-ffi bindings ov… |
| 2026-12-10 00:08:29 | [toutye/toutye-php](https://www.nuget.org/packages/toutye%2Ftoutye-php) | v1.0.0 | Toutye | The official Toutye API library for PHP: send and receive WhatsApp messages for… |
| 2026-12-10 00:09:44 | [savage-days/batch-pipeline](https://www.nuget.org/packages/savage-days%2Fbatch-pipeline) | v1.0.0 | Oleg Usik | Lightweight batch pipeline: per-stage batch size, fallback, completion and clea… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
