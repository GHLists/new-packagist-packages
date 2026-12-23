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

## Latest list — 2026-12-23 16:20 UTC

New packages created between 2026-12-23 15:19 UTC and 2026-12-23 16:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-23T16-20-14-86814Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-23 15:32:04 | [crudkit/crudkit-bundle](https://www.nuget.org/packages/crudkit%2Fcrudkit-bundle) | v0.1.0 |  | Secure, overridable CRUD foundation for Symfony applications. |
| 2026-12-23 15:33:27 | [stijnhau/mentoring-bundle](https://www.nuget.org/packages/stijnhau%2Fmentoring-bundle) | v0.1.0 |  | Mentoring for Symfony games: veterans guide newcomers, milestones pay both, and… |
| 2026-12-23 15:34:05 | [knppy/ubl](https://www.nuget.org/packages/knppy%2Fubl) | 0.1.0 | Michael Beers | Framework-agnostic data objects, code lists and totals calculation for Peppol B… |
| 2026-12-23 15:34:43 | [anish/nested-navigation](https://www.nuget.org/packages/anish%2Fnested-navigation) | v1.0.0 | Anish Regmi | Navigation items nested to any depth for Filament v5 panels, in the sidebar and… |
| 2026-12-23 15:53:21 | [crudkit/crudkit-skeleton](https://www.nuget.org/packages/crudkit%2Fcrudkit-skeleton) | v0.1.2 |  | A blank Symfony application with crudkit/crudkit-bundle installed: start a back… |
| 2026-12-23 15:58:29 | [ortho-code/wordpress-coding-standards](https://www.nuget.org/packages/ortho-code%2Fwordpress-coding-standards) | v0.1.0 |  | OrthoCode's coding standards for WordPress plugins, themes and libraries, distr… |
| 2026-12-23 16:01:16 | [neapoli/gephyra](https://www.nuget.org/packages/neapoli%2Fgephyra) | 1.0.0 | Crescenzo Velleca | Gephýra, dal greco ponte, collega il sito della scuola ai gestionali e registri… |
| 2026-12-23 16:01:52 | [accessibletoagents/laravel](https://www.nuget.org/packages/accessibletoagents%2Flaravel) | v0.1.0 | Danny The Dev | Make a Laravel site easy and safe for AI agents to read: Markdown versions of e… |
| 2026-12-23 16:04:42 | [accessibletoagents/core](https://www.nuget.org/packages/accessibletoagents%2Fcore) | v0.1.0 | Danny The Dev | Make any PHP website easy and safe for AI agents to read: Markdown versions of… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
