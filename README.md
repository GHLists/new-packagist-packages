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

## Latest list — 2026-12-26 07:21 UTC

New packages created between 2026-12-26 06:19 UTC and 2026-12-26 07:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-26T07-21-28-042022Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-26 06:22:46 | [al-falaq/locale](https://www.nuget.org/packages/al-falaq%2Flocale) | v0.1.0 | Al-Falaq maintainers | Optional localization package for al-falaq: deterministic label formatter and o… |
| 2026-12-26 06:22:48 | [al-falaq/hijri-data-saudi](https://www.nuget.org/packages/al-falaq%2Fhijri-data-saudi) | v0.1.0 | Al-Falaq maintainers | Official KACST Umm al-Qura Hijri month starts (1446-1450 AH) for al-falaq. |
| 2026-12-26 06:22:51 | [al-falaq/ics-export](https://www.nuget.org/packages/al-falaq%2Fics-export) | v0.1.0 | Al-Falaq maintainers | Deterministic ICS prayer-event export for al-falaq timetables. |
| 2026-12-26 06:22:53 | [al-falaq/timetable-export](https://www.nuget.org/packages/al-falaq%2Ftimetable-export) | v0.1.0 | Al-Falaq maintainers | Deterministic CSV/JSON timetable export over al-falaq P1.6 schemas. |
| 2026-12-26 06:22:55 | [al-falaq/cli](https://www.nuget.org/packages/al-falaq%2Fcli) | v0.1.0 | Al-Falaq maintainers | Deterministic al-falaq CLI with a reproducibility bundle. |
| 2026-12-26 06:22:58 | [al-falaq/magnetic-declination](https://www.nuget.org/packages/al-falaq%2Fmagnetic-declination) | v0.1.0 | Al-Falaq maintainers | Optional caller-supplied magnetic declination adapter for al-falaq Qibla compas… |
| 2026-12-26 06:33:39 | [sevensilikon/sdk](https://www.nuget.org/packages/sevensilikon%2Fsdk) | 1.0.0 | 7Silikon | Official REST & streaming API for 7Silikon **Kuhu TTS**, **Swarna STT**, **+91… |
| 2026-12-26 06:34:57 | [arabybot/yii2-whatsapp](https://www.nuget.org/packages/arabybot%2Fyii2-whatsapp) | 1.0.0 | ArabyBot | WhatsApp for Yii 2: approved templates, one-time codes, a log target that repor… |
| 2026-12-26 06:35:17 | [genie/laravel-event-stream](https://www.nuget.org/packages/genie%2Flaravel-event-stream) | 1.0.0 |  | Laravel package providing lightweight Server-Sent Events (SSE) delivery with a… |
| 2026-12-26 06:47:25 | [arabybot/laravel-whatsapp](https://www.nuget.org/packages/arabybot%2Flaravel-whatsapp) | 1.0.1 | ArabyBot | WhatsApp notifications for Laravel with approved templates, a validation rule f… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
