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

## Latest list — 2026-12-17 16:19 UTC

New packages created between 2026-12-17 15:19 UTC and 2026-12-17 16:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-17T16-19-49-919281Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-17 15:23:35 | [mage2expert/hyva-compat-maintenance](https://www.nuget.org/packages/mage2expert%2Fhyva-compat-maintenance) | 1.0.0 | Magento Expert | Hyvä Theme compatibility module for Mage2Expert Maintenance Page (mage2expert/m… |
| 2026-12-17 15:24:07 | [althaus/php-listmonk](https://www.nuget.org/packages/althaus%2Fphp-listmonk) | v0.1.0 | Matthias Althaus; Juan Nicolás | PHP client for the listmonk API |
| 2026-12-17 15:31:53 | [anil/inertia-datatable](https://www.nuget.org/packages/anil%2Finertia-datatable) | v0.1.0 |  | Server-side Laravel data tables for Inertia.js with Vue 3 and React adapters. |
| 2026-12-17 15:41:33 | [mentorsync/date-firme](https://www.nuget.org/packages/mentorsync%2Fdate-firme) | v1.0.0 | MentorSync | Date firmă după CUI din ANAF (denumire, Reg. Com., sediu, TVA, e-Factura, inact… |
| 2026-12-17 15:42:52 | [michaelbmuller/iapws-if97-units](https://www.nuget.org/packages/michaelbmuller%2Fiapws-if97-units) | v0.1.1 | Michael B Muller | IAPWS-IF97 water and steam properties for PHP with inputs and results in any su… |
| 2026-12-17 15:53:53 | [ernestdefoe/quote-to-message](https://www.nuget.org/packages/ernestdefoe%2Fquote-to-message) | 1.0.0 | Ernest Defoe | Quote a forum post in a private message to one or more members (flarum/messages… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
