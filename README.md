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

## Latest list — 2026-12-21 17:23 UTC

New packages created between 2026-12-21 16:22 UTC and 2026-12-21 17:23 UTC.

[Full CSV](data/new-packagist-packages-2026-12-21T17-23-27-803701Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-21 16:25:28 | [vegas/laravel-schedule-spread](https://www.nuget.org/packages/vegas%2Flaravel-schedule-spread) | v1.0.2 | Vegas | Spread Laravel scheduled tasks across stable, per-site time slots without a que… |
| 2026-12-21 16:25:49 | [adachsoft/uhc-tool](https://www.nuget.org/packages/adachsoft%2Fuhc-tool) | v0.1.0 | Arkadiusz Adach | AI tool (ai-tool-call) for the UHC (Universal Host Controller) API, generated f… |
| 2026-12-21 16:27:08 | [jaggx/docplan](https://www.nuget.org/packages/jaggx%2Fdocplan) | v1.0.0 |  | Record PHPWord TemplateProcessor operations as JSON and replay them later. |
| 2026-12-21 16:29:05 | [jovian/venusian-evdev](https://www.nuget.org/packages/jovian%2Fvenusian-evdev) | 0.12.0 | Angel Gonzalez | Linux evdev for Venusian Topside's Input (A VenusianPHP Framework): the machine… |
| 2026-12-21 16:38:51 | [mishabachkur/laravel-dto](https://www.nuget.org/packages/mishabachkur%2Flaravel-dto) | v1.0.0 | Misha Bachkur | Data transfer objects with generated getters, setters and has-checks for a fixe… |
| 2026-12-21 16:53:51 | [cloudprint/sdk](https://www.nuget.org/packages/cloudprint%2Fsdk) | v0.1.0 |  | PHP client for CloudPrint remote printing, Developer Platform and Managed Accou… |
| 2026-12-21 16:58:03 | [rare-earth-digital/laravel-red-alert](https://www.nuget.org/packages/rare-earth-digital%2Flaravel-red-alert) | v0.1.0 | Rare Earth Digital; Ian Evera… | Alerts for Laravel applications and servers. |
| 2026-12-21 17:08:59 | [adt/codeception-playwright](https://www.nuget.org/packages/adt%2Fcodeception-playwright) | v1.0.0 | Apps Dev Team | Codeception module for browser tests through a Playwright server (codeceptjs Pl… |
| 2026-12-21 17:09:46 | [mishabachkur/php-cs-fixer-config](https://www.nuget.org/packages/mishabachkur%2Fphp-cs-fixer-config) | v1.0.0 | Misha Bachkur | php-cs-fixer config: tab indentation, aligned arrays, strict and multibyte-safe… |
| 2026-12-21 17:12:25 | [dashifen/cache](https://www.nuget.org/packages/dashifen%2Fcache) | 1.0.0 | David Dashifen Kees | A very simple cache storing values so that they only need to be calculated once… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
