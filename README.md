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

## Latest list — 2026-12-13 21:20 UTC

New packages created between 2026-12-13 20:20 UTC and 2026-12-13 21:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-13T21-20-53-662005Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-13 20:21:13 | [codemode/interpreter](https://www.nuget.org/packages/codemode%2Finterpreter) | v0.1.0 |  | Interpreter runner of code mode, contract version 1: a JavaScript interpreter i… |
| 2026-12-13 20:21:13 | [codemode/laravel](https://www.nuget.org/packages/codemode%2Flaravel) | v0.1.0 |  | Code mode for Laravel: the config, runner manager, facade, events, answer envel… |
| 2026-12-13 20:21:13 | [codemode/laravel-mcp](https://www.nuget.org/packages/codemode%2Flaravel-mcp) | v0.1.0 |  | Code mode for laravel/mcp: the execute_code meta-tool beside search_tools and e… |
| 2026-12-13 20:21:13 | [codemode/runner-cloudflare](https://www.nuget.org/packages/codemode%2Frunner-cloudflare) | v0.1.0 |  | Cloudflare runner for code mode: runs each program in a new Cloudflare Dynamic… |
| 2026-12-13 20:26:43 | [codemode/runner-sandbox](https://www.nuget.org/packages/codemode%2Frunner-sandbox) | v0.1.0 |  | Sandbox runner for code mode: runs a program with the static engine of codemode… |
| 2026-12-13 20:35:59 | [milpa/state-machine](https://www.nuget.org/packages/milpa%2Fstate-machine) | v0.1.0 | Rodrigo Vicente - TeamX Agency | Zero-ORM declarative state machine and state-aware query runner for Milpa entit… |
| 2026-12-13 21:09:25 | [psr-discovery/clock-implementations](https://www.nuget.org/packages/psr-discovery%2Fclock-implementations) | 1.0.0 | Evan Sims | Lightweight library that discovers available PSR-20 Clock implementations by se… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
