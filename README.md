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

## Latest list — 2026-12-13 00:22 UTC

New packages created between 2026-12-12 23:19 UTC and 2026-12-13 00:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-13T00-22-13-073Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-12 23:22:52 | [gnomedster/pyembroidery-php](https://www.nuget.org/packages/gnomedster%2Fpyembroidery-php) | v1.0.0 | Ayush | Read and write DST, PES, JEF, VP3 and other embroidery files in PHP |
| 2026-12-12 23:33:35 | [spiralweb/spiralweb-laravel](https://www.nuget.org/packages/spiralweb%2Fspiralweb-laravel) | v1.1.0 |  | Reusable generic Laravel 12 CRUD template based on the Laravel and Breeze-style… |
| 2026-12-12 23:39:37 | [freddymx/laravel-tackle-remote](https://www.nuget.org/packages/freddymx%2Flaravel-tackle-remote) | v0.2.0 | Alfredo Pineda; Jordan Dalton | A browser UI for Laravel Tackle — drive your in-app AI coding agent from any de… |
| 2026-12-12 23:39:39 | [freddymx/tackle-codex](https://www.nuget.org/packages/freddymx%2Ftackle-codex) | v0.2.0 | Alfredo Pineda; Jordan Dalton | OpenAI Codex provider for Laravel Tackle — run your in-app AI coding agent on C… |
| 2026-12-12 23:39:41 | [freddymx/tackle-grok](https://www.nuget.org/packages/freddymx%2Ftackle-grok) | v0.2.0 | Alfredo Pineda; Jordan Dalton | Grok provider for Laravel Tackle — run your in-app AI coding agent on your grok… |
| 2026-12-12 23:39:42 | [freddymx/tackle-grokbot](https://www.nuget.org/packages/freddymx%2Ftackle-grokbot) | v0.2.0 | Alfredo Pineda; Jordan Dalton | Named webhook automations and delivery history for Laravel Tackle. |
| 2026-12-12 23:41:39 | [freddymx/laravel-tackle](https://www.nuget.org/packages/freddymx%2Flaravel-tackle) | v2.0.0 | Alfredo Pineda; Jordan Dalton | An AI agent harness for Laravel — the runtime layer that lets agents read code,… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
