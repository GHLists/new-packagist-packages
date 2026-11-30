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

## Latest list — 2026-11-30 04:21 UTC

New packages created between 2026-11-30 03:21 UTC and 2026-11-30 04:21 UTC.

[Full CSV](data/new-packagist-packages-2026-11-30T04-21-37-697753Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-30 03:35:32 | [waitaamon/larafresco](https://www.nuget.org/packages/waitaamon%2Flarafresco) | v0.1.0 | Amon Gathoka | A Laravel filesystem disk that stores files in an Alfresco EDMS through an id-a… |
| 2026-11-30 03:51:34 | [sunnysideup/password-saver](https://www.nuget.org/packages/sunnysideup%2Fpassword-saver) | 1.0.1 | Nicolaas Francken | Silverstripe module that allows you to save passwords offline. |
| 2026-11-30 04:07:57 | [sunnysideup/migrate-from-fqcn-to-short-tablename](https://www.nuget.org/packages/sunnysideup%2Fmigrate-from-fqcn-to-short-tablename) | 1.0.0 | Nicolaas Thiemen Francken | If you have bad table names (using FQCN) then this method will fix up your tabl… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
