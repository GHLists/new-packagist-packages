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

## Latest list — 2026-12-09 20:20 UTC

New packages created between 2026-12-09 19:20 UTC and 2026-12-09 20:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-09T20-20-13-457121Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-09 19:25:34 | [stallyons/pressbridge](https://www.nuget.org/packages/stallyons%2Fpressbridge) | v2.0.0-beta.1 | STALLYONS TECHNOLOGIES; Faiza… | Eloquent models for WordPress databases in Laravel and plain PHP: posts, meta,… |
| 2026-12-09 19:36:20 | [petrknap/exception-helpers](https://www.nuget.org/packages/petrknap%2Fexception-helpers) | 1.0.0-rc1 |  | Exception Helpers |
| 2026-12-09 19:44:41 | [gaufde/kirby-pandoc-wrapper](https://www.nuget.org/packages/gaufde%2Fkirby-pandoc-wrapper) | v0.1.1 |  | PHP wrapper for Pandoc for Kirby plugins |
| 2026-12-09 19:49:47 | [upsidenl/upside-mcp](https://www.nuget.org/packages/upsidenl%2Fupside-mcp) | v0.3.0 | Sander de Vries | Lets clients work on their Upside website from AI apps such as Claude and ChatG… |
| 2026-12-09 20:01:11 | [infrangible/m2-import-customer](https://www.nuget.org/packages/infrangible%2Fm2-import-customer) | 1.0.0 | Andreas Knollmann | Technical groundwork for imports of customers: creates and updates customers by… |
| 2026-12-09 20:07:29 | [shoplygg/shoply-php](https://www.nuget.org/packages/shoplygg%2Fshoply-php) | v0.13.0 |  | Shoply's API from your own server: every route as a method, safe retries, pages… |
| 2026-12-09 20:07:56 | [gebruederheitz/wp-test-support](https://www.nuget.org/packages/gebruederheitz%2Fwp-test-support) | 1.0.0 | /gebrüderheitz | Run PHPUnit integration tests against real WordPress, in-process, on SQLite. |
| 2026-12-09 20:09:27 | [e-commit/symfony-pack](https://www.nuget.org/packages/e-commit%2Fsymfony-pack) | v1.0.0 |  | Pack Symfony regroupant les bundles et bibliothèques E-commit |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
