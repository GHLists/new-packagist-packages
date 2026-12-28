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

## Latest list — 2026-12-28 04:22 UTC

New packages created between 2026-12-28 03:21 UTC and 2026-12-28 04:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-28T04-22-29-759952Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-28 03:45:34 | [daworks/laravel-hackle-message-api](https://www.nuget.org/packages/daworks%2Flaravel-hackle-message-api) | v0.2.0 | Deokhyoung Lee | 핵클 메시지 API로 문자(SMS/LMS/MMS)와 카카오 알림톡을 보내는 비공식 라라벨 알림 채널 (Unofficial Hackle Mess… |
| 2026-12-28 04:07:06 | [tincomply/tincomply](https://www.nuget.org/packages/tincomply%2Ftincomply) | v0.1.1 | TIN Comply | IRS TIN matching and TIN verification, EIN lookup, OFAC sanctions screening and… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
