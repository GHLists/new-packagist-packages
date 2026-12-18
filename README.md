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

## Latest list — 2026-12-18 16:22 UTC

New packages created between 2026-12-18 15:20 UTC and 2026-12-18 16:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-18T16-22-05-702943Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-18 15:35:04 | [fflch/moodle-theme_fflch](https://www.nuget.org/packages/fflch%2Fmoodle-theme_fflch) | 1.0.2 | Thiago Gomes Verissimo; FFLCH… | Tema Moodle com a identidade visual da FFLCH-USP, filho do Boost, no visual do… |
| 2026-12-18 15:40:41 | [se7enxweb/psr-http-message-bridge](https://www.nuget.org/packages/se7enxweb%2Fpsr-http-message-bridge) | v2.3.2 | Fabien Potencier; Symfony Com… | PSR HTTP message bridge: the 2.3 line of symfony/psr-http-message-bridge with s… |
| 2026-12-18 15:42:54 | [cmi-solutions/cmi-laravel](https://www.nuget.org/packages/cmi-solutions%2Fcmi-laravel) | v1.0.0 | CMI technical team | Laravel package for the CMI payment gateway (Centre Monétique Interbancaire, Mo… |
| 2026-12-18 15:47:38 | [dmlab/module-cloudflare-purge](https://www.nuget.org/packages/dmlab%2Fmodule-cloudflare-purge) | 0.0.1 |  | Cloudflare as a Magento cache type: purge the Cloudflare cache from Cache Manag… |
| 2026-12-18 15:50:32 | [mage2expert/hyva-compat-guest-orders](https://www.nuget.org/packages/mage2expert%2Fhyva-compat-guest-orders) | 1.0.0 | Magento Expert | Hyvä Theme compatibility module for Mage2Expert Guest Orders (mage2expert/modul… |
| 2026-12-18 16:11:12 | [mage2expert/hyva-compat-group-min-order](https://www.nuget.org/packages/mage2expert%2Fhyva-compat-group-min-order) | 1.0.0 | Magento Expert | Hyvä Theme compatibility module for Mage2Expert Customer Group Minimum Order (m… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
