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

## Latest list — 2026-12-06 15:21 UTC

New packages created between 2026-12-06 14:20 UTC and 2026-12-06 15:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-06T15-21-37-921207Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-06 14:31:15 | [controleonline/healthcheck-sdk](https://www.nuget.org/packages/controleonline%2Fhealthcheck-sdk) | v1.0.0 | Controle Online | Controle Online healthcheck: standard JSON contract, endpoint (plain PHP and Sy… |
| 2026-12-06 14:48:10 | [pinga-api/pinga-laravel](https://www.nuget.org/packages/pinga-api%2Fpinga-laravel) | v0.1.0 | Pinga | Integração Laravel oficial da Pinga — API de email transacional (pinga.api.br):… |
| 2026-12-06 14:49:16 | [sunmingyang/laravel-message-pusher](https://www.nuget.org/packages/sunmingyang%2Flaravel-message-pusher) | v0.1.0 |  | SSRF-safe Laravel notification channel and queued client for self-hosted messag… |
| 2026-12-06 15:06:55 | [compertme/laravel-password-policy](https://www.nuget.org/packages/compertme%2Flaravel-password-policy) | v1.0.0 | Hesham Ghoniem; CompertMe | Laravel bridge for compertme/password-policy: a NIST SP 800-63B validation rule… |
| 2026-12-06 15:19:01 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.78.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
