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

## Latest list — 2026-12-07 21:21 UTC

New packages created between 2026-12-07 20:21 UTC and 2026-12-07 21:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-07T21-21-31-026334Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-07 20:22:49 | [nandordudas/plumber-php](https://www.nuget.org/packages/nandordudas%2Fplumber-php) | v0.1.0 | Nandor Dudas | A small, strictly typed PHP 8.5 micro-framework: attribute routing, middleware,… |
| 2026-12-07 20:30:06 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.86.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |
| 2026-12-07 20:44:03 | [bulko/bulko-mailer](https://www.nuget.org/packages/bulko%2Fbulko-mailer) | v0.1.0 | Bulko | Symfony Mailer transport and Laravel mail driver for the Bulko SMTP relay (smtp… |
| 2026-12-07 21:01:11 | [almt-labs/pulsar-messenger-bundle](https://www.nuget.org/packages/almt-labs%2Fpulsar-messenger-bundle) | v1.0.0 | Daniel Backes | Symfony Messenger transport for Apache Pulsar |
| 2026-12-07 21:03:50 | [neotrendy/neotrendy-wp-smtp](https://www.nuget.org/packages/neotrendy%2Fneotrendy-wp-smtp) | v0.4.0 | Neotrendy s. r. o. | Sends WordPress email through SMTP configured with constants in wp-config.php.… |
| 2026-12-07 21:05:24 | [gesnovasalud/filament-theme](https://www.nuget.org/packages/gesnovasalud%2Ffilament-theme) | v1.0.0 | Alvaro Torres | Filament theme for GesNova Salud: blue sidebar and compact desktop density. |
| 2026-12-07 21:06:09 | [tylercaptcha/tyler-captcha](https://www.nuget.org/packages/tylercaptcha%2Ftyler-captcha) | v0.1.0 |  | Server-side verification for Tyler Captcha, the invisible captcha. |
| 2026-12-07 21:07:33 | [fkrzski/laravel-mcp-ops](https://www.nuget.org/packages/fkrzski%2Flaravel-mcp-ops) | 0.1.0 | Filip Krzyżanowski | Read-only MCP tools that let an AI agent diagnose a Laravel app — log entries,… |
| 2026-12-07 21:13:38 | [jasperweyne/unwasm](https://www.nuget.org/packages/jasperweyne%2Funwasm) | v0.1.0 | Jasper Weyne | Transpile WebAssembly to PHP and run it |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
