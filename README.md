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

## Latest list — 2026-12-01 16:21 UTC

New packages created between 2026-12-01 15:21 UTC and 2026-12-01 16:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-01T16-21-27-669941Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-01 15:25:06 | [eugene-erg/po-formatter-icu-i18n-translator](https://www.nuget.org/packages/eugene-erg%2Fpo-formatter-icu-i18n-translator) | 1.0.0 |  | gettext PO files for eugene-erg/icu-i18n-translator: plural forms by the file's… |
| 2026-12-01 15:26:33 | [flexext/craft-cookie-consent](https://www.nuget.org/packages/flexext%2Fcraft-cookie-consent) | 1.0.2 | FlexExt | Native GDPR Cookie Banner, Google Consent Mode v2, Prior Script Blocker, and SH… |
| 2026-12-01 15:26:45 | [flexext/craft-faq-knowledge-base](https://www.nuget.org/packages/flexext%2Fcraft-faq-knowledge-base) | 1.0.2 | FlexExt | WCAG 2.2 AA FAQ Accordion, Automated Schema.org FAQPage JSON-LD, Instant Keywor… |
| 2026-12-01 15:26:56 | [flexext/craft-article-reader-ux](https://www.nuget.org/packages/flexext%2Fcraft-article-reader-ux) | 1.0.2 | FlexExt | Automatic Table of Contents (H2-H4 anchor injector), Reading Time Estimator, St… |
| 2026-12-01 15:54:51 | [mirror-and-mountain/aeris-foundations](https://www.nuget.org/packages/mirror-and-mountain%2Faeris-foundations) | v1.0.0 |  | Extensible Laravel foundations for the Aeris site management portal. |
| 2026-12-01 16:06:39 | [mindtwo/base-flipbook](https://www.nuget.org/packages/mindtwo%2Fbase-flipbook) | v1.0.0 | mindtwo GmbH | Framework-agnostic core of the mindtwo flipbook packages: turns a PDF into page… |
| 2026-12-01 16:09:19 | [xima/xima-typo3-matomo-deferred-tracking](https://www.nuget.org/packages/xima%2Fxima-typo3-matomo-deferred-tracking) | 1.0.0 | Maik Schneider | Sends the server-side Matomo tracking requests of pagemachine/matomo-tracking a… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
