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

## Latest list — 2026-12-12 03:22 UTC

New packages created between 2026-12-12 02:22 UTC and 2026-12-12 03:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-12T03-22-14-174761Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-12 02:32:25 | [pushinbr/pam-native-credentials](https://www.nuget.org/packages/pushinbr%2Fpam-native-credentials) | v0.1.0 |  | Restore Credentials in PHP for PAM Native: zero-tap sign-in restoration when a… |
| 2026-12-12 02:52:11 | [rustpdf/laravel-rustpdf](https://www.nuget.org/packages/rustpdf%2Flaravel-rustpdf) | v0.1.0 |  | HTML to PDF for Laravel, rendered by a static Rust binary (htmlpdf, on the fulg… |
| 2026-12-12 03:15:56 | [yaps/post-yaps](https://www.nuget.org/packages/yaps%2Fpost-yaps) | v0.1.1 |  | Social media API for AI agents and developers: schedule and publish posts to Ti… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
