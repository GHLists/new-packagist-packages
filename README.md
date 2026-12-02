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

## Latest list — 2026-12-02 00:20 UTC

New packages created between 2026-12-01 23:20 UTC and 2026-12-02 00:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-02T00-20-58-72041Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-01 23:34:56 | [atannex/terminal](https://www.nuget.org/packages/atannex%2Fterminal) | v1.0.1 | Atanga Leke Collins | A secure, real-time terminal for Laravel: live PTY sessions on this server, in… |
| 2026-12-01 23:35:33 | [artisanpack-ui/ecommerce-storefront-inertia](https://www.nuget.org/packages/artisanpack-ui%2Fecommerce-storefront-inertia) | v1.0.0 | Jacob Martella | Inertia storefront for the ArtisanPack UI ecommerce engine: routes, controllers… |
| 2026-12-01 23:44:27 | [laluciole/statamic-shortlinks](https://www.nuget.org/packages/laluciole%2Fstatamic-shortlinks) | 1.0.0 | La Luciole SAS | Generate short links & QR codes for Statamic entries. |
| 2026-12-02 00:01:55 | [sandermuller/laravel-rust-bridge](https://www.nuget.org/packages/sandermuller%2Flaravel-rust-bridge) | v0.1.0 | Sander Muller | Dispatch jobs from Laravel PHP to a Laravel Rust queue worker, and handle its c… |
| 2026-12-02 00:19:54 | [adachsoft/code-operations-mql5](https://www.nuget.org/packages/adachsoft%2Fcode-operations-mql5) | v0.1.0 | Arkadiusz Adach | MQL5 code validation and MetaEditor runtime discovery for the AdachSoft Code Op… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
