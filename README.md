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

## Latest list — 2026-12-08 16:22 UTC

New packages created between 2026-12-08 15:20 UTC and 2026-12-08 16:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-08T16-22-07-122925Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-08 15:56:05 | [farjadtahir/milepost](https://www.nuget.org/packages/farjadtahir%2Fmilepost) | v1.0.0 | Farjad Tahir | Track the progress of long running work in Laravel: imports, exports, syncs, ba… |
| 2026-12-08 16:07:33 | [foziluff/smsrason](https://www.nuget.org/packages/foziluff%2Fsmsrason) | v1.1.1 |  | Simple SMS sending through SmsRason (Sendline) gateway for Laravel |
| 2026-12-08 16:21:56 | [pharaonic/laravel-filterable](https://www.nuget.org/packages/pharaonic%2Flaravel-filterable) | 10.0.0 | Moamen Eltouny (Raggi) | Model-bound, source-aware Eloquent filtering for Laravel. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
