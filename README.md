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

## Latest list — 2026-12-14 00:20 UTC

New packages created between 2026-12-13 23:20 UTC and 2026-12-14 00:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-14T00-20-54-669532Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-13 23:22:51 | [tradinglookup/tradinglookup-php](https://www.nuget.org/packages/tradinglookup%2Ftradinglookup-php) | v0.1.0 | TradingLookup | Zero-dependency read-only PHP client for TradingLookup CC BY 4.0 open financial… |
| 2026-12-13 23:29:07 | [gemvc/mesh-auth-gemvc](https://www.nuget.org/packages/gemvc%2Fmesh-auth-gemvc) | 0.1.0 | Ali Khorsandfard | Optional adapter from GEMVC JWT authentication to Mesh VerifiedUserContext. Not… |
| 2026-12-14 00:07:17 | [se7enxweb/expformmail](https://www.nuget.org/packages/se7enxweb%2Fexpformmail) | v1.0.0 | 7x | Information collection mail routing for Exponential: send each form submission… |
| 2026-12-14 00:10:25 | [plumberphp/rabbitmq](https://www.nuget.org/packages/plumberphp%2Frabbitmq) | v0.8.1 | Nandor Dudas | RabbitMQ for Plumber PHP: background jobs with retries and a failed queue, and… |
| 2026-12-14 00:10:25 | [plumberphp/redis](https://www.nuget.org/packages/plumberphp%2Fredis) | v0.8.1 | Nandor Dudas | Redis for Plumber PHP: a PSR-16 cache, a reliable job queue and a key-value sto… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
