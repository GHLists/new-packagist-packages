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

## Latest list — 2026-12-05 12:20 UTC

New packages created between 2026-12-05 11:20 UTC and 2026-12-05 12:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-05T12-20-44-763116Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-05 11:20:57 | [drzeitraum/cakestart](https://www.nuget.org/packages/drzeitraum%2Fcakestart) | v1.0.0-RC1 | Vyacheslav Kotlyarov | Lightweight CMS plugin for CakePHP |
| 2026-12-05 11:29:57 | [libtmux/libtmux-php](https://www.nuget.org/packages/libtmux%2Flibtmux-php) | v0.0.1-alpha.1 |  | Typed snapshots, pane selections and commands for tmux. |
| 2026-12-05 11:32:15 | [routable/routable-php](https://www.nuget.org/packages/routable%2Froutable-php) | v0.1.3 |  | PHP client for the Routable payment orchestration and card vault API. |
| 2026-12-05 11:51:52 | [pra-j/laravel-nepal-pay](https://www.nuget.org/packages/pra-j%2Flaravel-nepal-pay) | v0.1.0 | Prajwal Khatri | Secure eSewa and Khalti payments for Laravel: server-side verification, amount… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
