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

## Latest list — 2026-12-27 17:22 UTC

New packages created between 2026-12-27 16:22 UTC and 2026-12-27 17:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-27T17-22-31-653658Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-27 16:50:36 | [webmonks/filament-document-numbers](https://www.nuget.org/packages/webmonks%2Ffilament-document-numbers) | v1.0.0 | Darshan Baraiya | See and move forward the invoice and document number counters of your Laravel a… |
| 2026-12-27 16:54:19 | [adachsoft/agent-knowledge-prompt-function](https://www.nuget.org/packages/adachsoft%2Fagent-knowledge-prompt-function) | v0.1.0 | Arkadiusz Adach | Prompt template function that inserts accepted knowledge base cards with a give… |
| 2026-12-27 17:00:05 | [deliberatelygeneric/entityid](https://www.nuget.org/packages/deliberatelygeneric%2Fentityid) | v1.3.0 |  | Pragmatic, friendly and efficient unique identifiers: user_0JEZkG9znAe |
| 2026-12-27 17:06:20 | [ampedradio/track-metadata](https://www.nuget.org/packages/ampedradio%2Ftrack-metadata) | v0.1.0 | Bill Condo | Builds clean track details, service links and artwork from audio files or text,… |
| 2026-12-27 17:10:30 | [orbel/doctrine](https://www.nuget.org/packages/orbel%2Fdoctrine) | v1.0.0-rc.1 |  | Doctrine ORM in the database of an Orbel project: one connection, one transacti… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
