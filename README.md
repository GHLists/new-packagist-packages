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

## Latest list — 2026-11-28 18:19 UTC

New packages created between 2026-11-28 17:20 UTC and 2026-11-28 18:19 UTC.

[Full CSV](data/new-packagist-packages-2026-11-28T18-19-43-962184Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-28 17:34:15 | [ernestdefoe/stepwise](https://www.nuget.org/packages/ernestdefoe%2Fstepwise) | 1.0.0 | Ernest Defoe | Step-by-step guides in Flarum posts: tools and materials, steps in groups with… |
| 2026-11-28 17:58:07 | [crom/crom](https://www.nuget.org/packages/crom%2Fcrom) | 1.0.1 | Cedric Chetty | Crom: a flat-file-first CMS for Laravel. |
| 2026-11-28 17:58:13 | [crom/starter](https://www.nuget.org/packages/crom%2Fstarter) | v1.0.0 | Cedric Chetty | Crom starter project: Laravel + Crom CMS ready for composer create-project. |
| 2026-11-28 18:03:42 | [ernestdefoe/rosette](https://www.nuget.org/packages/ernestdefoe%2Frosette) | 1.0.0 | Ernest Defoe | Rosette: contests and game jams for Flarum. Members enter a discussion, a link,… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
