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

## Latest list — 2026-12-12 07:21 UTC

New packages created between 2026-12-12 06:21 UTC and 2026-12-12 07:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-12T07-21-35-296872Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-12 06:33:07 | [serusrex/number-to-words](https://www.nuget.org/packages/serusrex%2Fnumber-to-words) | v0.1.0 | SerusRex12 | Spells out numbers and currency amounts in English words, with configurable cur… |
| 2026-12-12 07:00:14 | [lgz2688/mongo-builder](https://www.nuget.org/packages/lgz2688%2Fmongo-builder) | v1.0.0 | lgz2688 | A chainable MongoDB builder with a MySQL-like API, pluggable ID generation and… |
| 2026-12-12 07:04:51 | [adachsoft/openai-chatgpt-auth](https://www.nuget.org/packages/adachsoft%2Fopenai-chatgpt-auth) | v0.1.0 | Arkadiusz Adach | Sign in with ChatGPT (open-source token flow) for PHP: PKCE login with a pasted… |
| 2026-12-12 07:05:00 | [nuka9510/ffp](https://www.nuget.org/packages/nuka9510%2Fffp) | v2.0.1 |  | FrankenPHP 워커 모드 및 MVC 아키텍처를 지원하는 PHP 프레임워크 |
| 2026-12-12 07:10:56 | [serusrex/time-picker](https://www.nuget.org/packages/serusrex%2Ftime-picker) | v0.1.0 | SerusRex12 | Laravel Blade component for <time-picker> (@serusrex/time-picker): a clock-dial… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
