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

## Latest list — 2026-12-19 19:21 UTC

New packages created between 2026-12-19 18:22 UTC and 2026-12-19 19:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-19T19-21-14-391692Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-19 18:27:22 | [wotnak/mago-drupal-extras](https://www.nuget.org/packages/wotnak%2Fmago-drupal-extras) | 1.0.0 |  | Opinionated Mago rules for Drupal based projects. |
| 2026-12-19 18:36:43 | [jurager/bridge](https://www.nuget.org/packages/jurager%2Fbridge) | 1.0 | Yuri Gerassimov | PHP extension for fast binary exchange of data between services |
| 2026-12-19 18:42:15 | [twig/clock-extra](https://www.nuget.org/packages/twig%2Fclock-extra) | v4.0.0-BETA2 | Fabien Potencier | A Twig extension for PSR-20 clocks |
| 2026-12-19 18:46:12 | [dilshad4/worx-currency-sdk](https://www.nuget.org/packages/dilshad4%2Fworx-currency-sdk) | v1.0.0 | WORX Team | PHP SDK for the WORX Currency Exchange API: exchange rates, gold and silver pri… |
| 2026-12-19 18:57:14 | [codeit/payment](https://www.nuget.org/packages/codeit%2Fpayment) | 2.0.0 | Alexander Gerasimov | CodeIT payments and subscriptions for Laminas MVC and Mezzio: PayPal, Authorize… |
| 2026-12-19 19:06:51 | [andersstaleker/simple-livewire-modals](https://www.nuget.org/packages/andersstaleker%2Fsimple-livewire-modals) | 1.0.0 | Awayn | Simple, accessible Tailwind modals for Livewire, built on the native dialog ele… |
| 2026-12-19 19:15:50 | [karelialabs/statamic-folder-permissions](https://www.nuget.org/packages/karelialabs%2Fstatamic-folder-permissions) | v1.0.0 | Karelia Labs | Folder permissions for Statamic assets. Give each role or user group its own as… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
