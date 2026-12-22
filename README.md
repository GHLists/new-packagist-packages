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

## Latest list — 2026-12-22 07:22 UTC

New packages created between 2026-12-22 06:19 UTC and 2026-12-22 07:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-22T07-22-00-937193Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-22 06:20:25 | [edulazaro/lararex](https://www.nuget.org/packages/edulazaro%2Flararex) | 1.1.1 | Edu Lazaro | Run an AffiliateRex affiliate program from Laravel: signups, Stripe payments an… |
| 2026-12-22 06:21:52 | [aiub-computer-club/local-smtp-mailer](https://www.nuget.org/packages/aiub-computer-club%2Flocal-smtp-mailer) | v1.0.0 | Mazedul Islam Rion; AIUB Comp… | Zero-dependency PHP socket mailer and WordPress drop-in fix for servers where n… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
