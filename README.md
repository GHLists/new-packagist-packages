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

## Latest list — 2026-11-30 01:19 UTC

New packages created between 2026-11-30 00:19 UTC and 2026-11-30 01:19 UTC.

[Full CSV](data/new-packagist-packages-2026-11-30T01-19-12-402707Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-30 00:34:08 | [mailway/mailway-mailer](https://www.nuget.org/packages/mailway%2Fmailway-mailer) | v1.0.0 | Mailway Ltd. | Mailway transport for Symfony Mailer and Laravel: send through Mailway's HTTP A… |
| 2026-11-30 00:37:49 | [infrangible/m2-customer-address-countries](https://www.nuget.org/packages/infrangible%2Fm2-customer-address-countries) | 2.0.0 | Andreas Knollmann | Separate countries for shipping and billing addresses in the checkout and the c… |
| 2026-11-30 00:39:06 | [lost-and-fonds/ticker-tape](https://www.nuget.org/packages/lost-and-fonds%2Fticker-tape) | v0.1.0 |  | A standalone RSS reader that preserves publisher data and reports uncertainty. |
| 2026-11-30 00:46:07 | [klxm/nav](https://www.nuget.org/packages/klxm%2Fnav) | 1.0.0-beta.2 | Thomas Skerbis; KLXM Crossmed… | Navigation für REDAXO 6 als Baum typisierter Einträge mit Werkzeugen zum Auflös… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
