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

## Latest list — 2026-12-16 22:22 UTC

New packages created between 2026-12-16 21:20 UTC and 2026-12-16 22:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-16T22-22-18-273958Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-16 21:20:40 | [se7enxweb/fork-exponential](https://www.nuget.org/packages/se7enxweb%2Ffork-exponential) | v0.1.0 | 7x | Fork the official Exponential repositories into a GitHub organization or user a… |
| 2026-12-16 21:33:45 | [artisanpack-ui/social-media](https://www.nuget.org/packages/artisanpack-ui%2Fsocial-media) | v1.0.0 | Jacob Martella | Social media publishing engine for Laravel: network clients, scheduled and thre… |
| 2026-12-16 21:35:37 | [lionsmantle/verifalia](https://www.nuget.org/packages/lionsmantle%2Fverifalia) | v0.1.1 |  | Saloon-based client for the Verifalia email verification API |
| 2026-12-16 21:48:40 | [maksimovic/ruckusing-migrations](https://www.nuget.org/packages/maksimovic%2Fruckusing-migrations) | 1.2.1 | Cody Caughlan | Framework for generating and managing database migrations |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
