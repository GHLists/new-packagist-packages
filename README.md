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

## Latest list — 2026-12-17 14:19 UTC

New packages created between 2026-12-17 13:21 UTC and 2026-12-17 14:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-17T14-19-05-714731Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-17 13:47:09 | [legaci/framework](https://www.nuget.org/packages/legaci%2Fframework) | v0.1.0 |  | The Legaci framework: an API-first PHP framework built on Symfony components. |
| 2026-12-17 13:47:26 | [legaci/legaci](https://www.nuget.org/packages/legaci%2Flegaci) | v0.1.0 |  | The starter application for the Legaci framework. |
| 2026-12-17 13:47:34 | [art4/phpstan-json-schema-validator](https://www.nuget.org/packages/art4%2Fphpstan-json-schema-validator) | v0.1.0 | Artur Weigandt | Validate json_decode() results against a JSON Schema and let PHPStan know the r… |
| 2026-12-17 14:00:42 | [icemanfx/be_tools](https://www.nuget.org/packages/icemanfx%2Fbe_tools) | 2.0.0-beta.2 |  | Backend-Tools für REDAXO 6: Strukturbaum mit Suche, Zeitsteuerung für Blöcke, A… |
| 2026-12-17 14:07:48 | [aodihis/craft-ai-observability](https://www.nuget.org/packages/aodihis%2Fcraft-ai-observability) | v1.0.0-beta.1 |  | AI observability for Craft CMS. |
| 2026-12-17 14:08:03 | [kariricode/calendar](https://www.nuget.org/packages/kariricode%2Fcalendar) | v1.0.0 | Walmir Silva | iCalendar (RFC 5545) for KaririCode: events, recurrence rules expanded across t… |
| 2026-12-17 14:12:33 | [renekreupl/phoenix-openinghours](https://www.nuget.org/packages/renekreupl%2Fphoenix-openinghours) | v1.0.0 | Rene Kreupl | Opening hours for TYPO3: weekly hours, exceptions, public holidays, live status… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
