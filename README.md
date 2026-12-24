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

## Latest list — 2026-12-24 21:20 UTC

New packages created between 2026-12-24 20:20 UTC and 2026-12-24 21:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-24T21-20-29-805051Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-24 20:25:50 | [pushinbr/pam-codeigniter](https://www.nuget.org/packages/pushinbr%2Fpam-codeigniter) | v0.1.0 |  | CodeIgniter 4 worker mode on the PAM runtime. |
| 2026-12-24 20:25:57 | [pushinbr/pam-symfony-runtime](https://www.nuget.org/packages/pushinbr%2Fpam-symfony-runtime) | v0.1.0 |  | Symfony Runtime for PAM: serve Symfony applications from PAM's native HTTP work… |
| 2026-12-24 21:03:11 | [1tomany/file-bundle](https://www.nuget.org/packages/1tomany%2Ffile-bundle) | v0.0.2 | Vic Cherubini | Symfony bundle for managing files |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
