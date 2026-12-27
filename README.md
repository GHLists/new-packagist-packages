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

## Latest list — 2026-12-27 19:20 UTC

New packages created between 2026-12-27 18:21 UTC and 2026-12-27 19:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-27T19-20-37-742876Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-27 18:40:46 | [midnite81/anglian-water](https://www.nuget.org/packages/midnite81%2Fanglian-water) | v1.0.0 | Simon Rogers | Unofficial Anglian Water MyAccount client for PHP and Laravel, with hourly smar… |
| 2026-12-27 18:59:55 | [zaber-dev/phpllm](https://www.nuget.org/packages/zaber-dev%2Fphpllm) | v0.6.0 | Mahedi Zaman Zaber | Run open AI models inside PHP: chat, streaming, tools, structured output and em… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
