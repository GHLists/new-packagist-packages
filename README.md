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

## Latest list — 2026-12-09 08:20 UTC

New packages created between 2026-12-09 07:19 UTC and 2026-12-09 08:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-09T08-20-05-894364Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-09 07:41:22 | [magna-cms/launch](https://www.nuget.org/packages/magna-cms%2Flaunch) | v0.1.1 | Magna Team | A clean, editorial starter theme for Magna Pages. Light and dark palettes, syst… |
| 2026-12-09 07:41:23 | [magna-cms/theme-studio](https://www.nuget.org/packages/magna-cms%2Ftheme-studio) | v0.1.0 | Magna Team | A dark portfolio theme for Magna Pages: serif display headings, an amber accent… |
| 2026-12-09 07:41:24 | [magna-cms/studio-pages-kit](https://www.nuget.org/packages/magna-cms%2Fstudio-pages-kit) | v0.1.0 | Magna Team | A theme addon for Studio: restyles the Magna Pages Loop block as a card grid wi… |
| 2026-12-09 07:44:56 | [spyck/easyadmin-extension](https://www.nuget.org/packages/spyck%2Feasyadmin-extension) | 1.0.0 | Willem Verspyck | EasyAdmin Extension for Symfony |
| 2026-12-09 07:57:23 | [mzm/uxpmygdx](https://www.nuget.org/packages/mzm%2Fuxpmygdx) | v1.0.0 |  | Klien SOAP X-Road/UXP untuk MyGDX — hantar request ke pelbagai subsystemCode &… |
| 2026-12-09 08:03:25 | [nzqadri/laravel-pqc](https://www.nuget.org/packages/nzqadri%2Flaravel-pqc) | v0.1.0 |  | Post-quantum cryptography for Laravel: ML-KEM / hybrid X25519+ML-KEM-768 encryp… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
