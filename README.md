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

## Latest list — 2026-12-14 11:23 UTC

New packages created between 2026-12-14 10:21 UTC and 2026-12-14 11:23 UTC.

[Full CSV](data/new-packagist-packages-2026-12-14T11-23-26-563411Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-14 10:22:47 | [se7enxweb/exp-file-mailer-bundle](https://www.nuget.org/packages/se7enxweb%2Fexp-file-mailer-bundle) | 1.0.0 | 7x | A file:// Symfony Mailer transport for Exponential Platform dev and staging sit… |
| 2026-12-14 10:24:41 | [violet88/silverstripe-cookiepolicy](https://www.nuget.org/packages/violet88%2Fsilverstripe-cookiepolicy) | v5.0.0 |  | A module to add a cookie policy to your SilverStripe website |
| 2026-12-14 10:30:41 | [se7enxweb/exp-image-variations-bundle](https://www.nuget.org/packages/se7enxweb%2Fexp-image-variations-bundle) | 1.0.0 | 7x | Responsive images for Exponential Platform: exact-size image variations (scale_… |
| 2026-12-14 10:34:45 | [se7enxweb/exp-solr-index-extras-bundle](https://www.nuget.org/packages/se7enxweb%2Fexp-solr-index-extras-bundle) | 1.0.0 | 7x | Extra Solr index fields for Exponential Platform (ancestor names, related and r… |
| 2026-12-14 10:40:34 | [vagabit/subset-bundle](https://www.nuget.org/packages/vagabit%2Fsubset-bundle) | 1.0.0 |  | Export a dependency-complete SQL fixture dump from selected Doctrine entities. |
| 2026-12-14 10:42:36 | [lapis/marketing](https://www.nuget.org/packages/lapis%2Fmarketing) | v1.0.0 |  | GA4, GTM, Google Ads, Meta/TikTok/LinkedIn/X/Pinterest pixels, Clarity, Hotjar,… |
| 2026-12-14 10:48:11 | [se7enxweb/exp-richtext-field-toolbar-bundle](https://www.nuget.org/packages/se7enxweb%2Fexp-richtext-field-toolbar-bundle) | 1.0.0 | 7x | Per-field RichText limits for Exponential Platform: give each RichText field de… |
| 2026-12-14 11:05:47 | [polymorfa/sdk](https://www.nuget.org/packages/polymorfa%2Fsdk) | v0.1.0 |  | Polymorfa server SDK for PHP |
| 2026-12-14 11:22:38 | [adachsoft/mailbox-internal](https://www.nuget.org/packages/adachsoft%2Fmailbox-internal) | v0.1.0 | Arkadiusz Adach | Local-only internal mail delivery for AdachSoft mailboxes. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
