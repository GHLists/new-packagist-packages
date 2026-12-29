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

## Latest list — 2026-12-29 21:19 UTC

New packages created between 2026-12-29 20:20 UTC and 2026-12-29 21:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-29T21-19-07-350872Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-29 20:22:08 | [infrangible/m2-access-log](https://www.nuget.org/packages/infrangible%2Fm2-access-log) | 1.0.0 | Andreas Knollmann | Records which admin user viewed, changed, deleted or exported which customer or… |
| 2026-12-29 20:30:17 | [qurangallery/prayer-times](https://www.nuget.org/packages/qurangallery%2Fprayer-times) | v0.1.4 | Quran Gallery | Islamic prayer times (salah, namaz, adhan) for PHP: offline, no API, 37 calcula… |
| 2026-12-29 20:30:41 | [lakeview/filament](https://www.nuget.org/packages/lakeview%2Ffilament) | v0.1.2 |  | A video field and a table column for Filament, with uploads to Lakeview. |
| 2026-12-29 20:36:08 | [appserver-io/annotations](https://www.nuget.org/packages/appserver-io%2Fannotations) | 1.1.0 | Kevin Herrera | A tokenizer for Doctrine annotations. Continuation of herrera-io/annotations fo… |
| 2026-12-29 20:49:58 | [kenny1911/jsonc](https://www.nuget.org/packages/kenny1911%2Fjsonc) | 0.1.0 | Kenny1911 | Simple JSONC decoder and validator built on PHP's native JSON functions |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
