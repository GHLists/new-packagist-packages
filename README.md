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

## Latest list — 2026-12-02 23:20 UTC

New packages created between 2026-12-02 22:19 UTC and 2026-12-02 23:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-02T23-20-08-691287Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-02 22:25:46 | [wp-fail2ban/addon-cf7](https://www.nuget.org/packages/wp-fail2ban%2Faddon-cf7) | v3.0.0 | Charles Lecklider | Extends WP fail2ban to support firewall-level protection against spam detected… |
| 2026-12-02 22:26:51 | [lakamark/image-dock-core](https://www.nuget.org/packages/lakamark%2Fimage-dock-core) | v1.0.0-alpha.1 |  | Framework-independent PHP library for storing original images, generating varia… |
| 2026-12-02 22:47:27 | [andyhatestheworld/romanian-cnp-validator](https://www.nuget.org/packages/andyhatestheworld%2Fromanian-cnp-validator) | v1.0.0 | Andrei-Florin Opriș | Validate, parse and generate Romanian personal numeric codes (CNP). Zero depend… |
| 2026-12-02 23:01:55 | [raneomik/nette-rate-limiter](https://www.nuget.org/packages/raneomik%2Fnette-rate-limiter) | v0.1.0 |  | 🚦 Nette Rate Limiter Extension: nette wrapper around https://github.com/symfony… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
