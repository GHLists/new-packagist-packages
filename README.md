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

## Latest list — 2026-12-21 20:19 UTC

New packages created between 2026-12-21 19:19 UTC and 2026-12-21 20:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-21T20-19-02-728007Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-21 19:28:19 | [rewardcloud/rc-client-v2](https://www.nuget.org/packages/rewardcloud%2Frc-client-v2) | 1.0.9 | Felippe Ladeira | Reward Cloud Api client V2 |
| 2026-12-21 19:28:39 | [allanmcarvalho/allancraft](https://www.nuget.org/packages/allanmcarvalho%2Fallancraft) | 1.0.0 |  | Uma coleção modular de skills e boas práticas para desenvolvimento web com agen… |
| 2026-12-21 19:30:01 | [jovian/topside-pixman](https://www.nuget.org/packages/jovian%2Ftopside-pixman) | 0.12.0 | Angel Gonzalez | Pixman pixel format conversion for Venusian Topside (A VenusianPHP Framework) |
| 2026-12-21 19:36:42 | [medienreaktor/neos-patches](https://www.nuget.org/packages/medienreaktor%2Fneos-patches) | 1.0.0 |  | Fixes for Neos and packages around it that are proposed upstream, applied throu… |
| 2026-12-21 19:39:26 | [matecat/jagua-psr-http](https://www.nuget.org/packages/matecat%2Fjagua-psr-http) | v1.0.0 | Domenico Lupinetti | PSR-15 request handler for the Jagua router: it dispatches PSR-7 requests to Re… |
| 2026-12-21 20:00:27 | [linkingtechnologies/grugletdb](https://www.nuget.org/packages/linkingtechnologies%2Fgrugletdb) | v0.1.0-alpha.35 |  | Serverless relational database built through software archaeology, for local st… |
| 2026-12-21 20:06:28 | [bherila/mailerr-laravel](https://www.nuget.org/packages/bherila%2Fmailerr-laravel) | v0.1.0 |  | Laravel mail transport for mailerr, a small self-hosted mail service. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
