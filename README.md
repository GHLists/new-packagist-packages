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

## Latest list — 2026-11-29 22:20 UTC

New packages created between 2026-11-29 21:19 UTC and 2026-11-29 22:20 UTC.

[Full CSV](data/new-packagist-packages-2026-11-29T22-20-10-0164Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-29 21:44:20 | [spline/tus](https://www.nuget.org/packages/spline%2Ftus) | v0.1.0 | Maarten Thiebou | PSR-7 native server for the TUS resumable upload protocol |
| 2026-11-29 22:01:51 | [nowo-tech/invoice-kit-bundle](https://www.nuget.org/packages/nowo-tech%2Finvoice-kit-bundle) | v0.1.0 | Héctor Franco Aceituno; Nowo.… | Tenant-aware invoicing for Symfony: issuer and numbering series per tenant, dra… |
| 2026-11-29 22:17:43 | [grit/forms](https://www.nuget.org/packages/grit%2Fforms) | v1.0.1 | Gregor Grešak | Small form backend for static sites: CSRF, spam checks, MySQL storage, SMTP not… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
