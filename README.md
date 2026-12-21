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

## Latest list — 2026-12-21 06:19 UTC

New packages created between 2026-12-21 05:20 UTC and 2026-12-21 06:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-21T06-19-46-633932Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-21 05:28:54 | [loogaroo/parry-waf](https://www.nuget.org/packages/loogaroo%2Fparry-waf) | v0.1.1 | Loogaroo | Web application firewall (WAF) for Laravel: blocks SQL injection, XSS, path tra… |
| 2026-12-21 05:36:38 | [radwanalmsora/php-pii-log-redactor](https://www.nuget.org/packages/radwanalmsora%2Fphp-pii-log-redactor) | v1.0.0 | Radwan Almsora | Automatically redact sensitive data (e-mails, payment cards, phone numbers, IBA… |
| 2026-12-21 05:46:07 | [novasemantics/payngin](https://www.nuget.org/packages/novasemantics%2Fpayngin) | v0.1.0 |  | Stateless, Laravel payment gateway SDK with one clean API for eSewa, Khalti, Fo… |
| 2026-12-21 06:13:12 | [abdobostawe97/arabic-slug](https://www.nuget.org/packages/abdobostawe97%2Farabic-slug) | v1.0.0 | Abdalrhman Bostawe | Create clean URL slugs from Arabic text: transliteration, diacritic and tatweel… |
| 2026-12-21 06:13:16 | [abdobostawe97/laravel-tafqit](https://www.nuget.org/packages/abdobostawe97%2Flaravel-tafqit) | v1.0.0 | Abdalrhman Bostawe | Arabic number to words (tafqit) for invoices and contracts, with currency agree… |
| 2026-12-21 06:13:20 | [abdobostawe97/egypt-cities](https://www.nuget.org/packages/abdobostawe97%2Fegypt-cities) | v1.0.0 | Abdalrhman Bostawe | Egypt's governorates, markaz, cities and villages in Arabic and English with co… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
