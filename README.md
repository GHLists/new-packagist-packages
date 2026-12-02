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

## Latest list — 2026-12-02 04:19 UTC

New packages created between 2026-12-02 03:19 UTC and 2026-12-02 04:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-02T04-19-16-732328Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-02 03:19:52 | [iconify-set/wordpress](https://www.nuget.org/packages/iconify-set%2Fwordpress) | 2.2.565 |  | WordPress Icons from Iconify: a PHP enum of every icon name, plus the set's Ico… |
| 2026-12-02 03:20:02 | [iconify-set/wpf](https://www.nuget.org/packages/iconify-set%2Fwpf) | 2.2.565 |  | Icons8 Windows 8 Icons from Iconify: a PHP enum of every icon name, plus the se… |
| 2026-12-02 03:20:13 | [iconify-set/xero-emoji](https://www.nuget.org/packages/iconify-set%2Fxero-emoji) | 2.2.565 |  | Xero Emoji from Iconify: a PHP enum of every icon name, plus the set's Iconify… |
| 2026-12-02 03:20:20 | [omnisense/skeleton](https://www.nuget.org/packages/omnisense%2Fskeleton) | v1.0.1 | Marco Meyer | A minimal application on omnisense/omnibase: `composer create-project omnisense… |
| 2026-12-02 03:20:25 | [iconify-set/zmdi](https://www.nuget.org/packages/iconify-set%2Fzmdi) | 2.2.565 |  | Material Design Iconic Font from Iconify: a PHP enum of every icon name, plus t… |
| 2026-12-02 03:20:35 | [iconify-set/zondicons](https://www.nuget.org/packages/iconify-set%2Fzondicons) | 2.2.565 |  | Zondicons from Iconify: a PHP enum of every icon name, plus the set's Iconify J… |
| 2026-12-02 03:23:42 | [investbrainapp/investbrain-wag-nodes](https://www.nuget.org/packages/investbrainapp%2Finvestbrain-wag-nodes) | v0.1.0 |  | Investbrain nodes for wag.run: portfolios, holdings, transactions, quotes, and… |
| 2026-12-02 03:24:45 | [playerarm123/thai-slip-reader](https://www.nuget.org/packages/playerarm123%2Fthai-slip-reader) | v0.1.0 | playerarm123 | อ่านสลิปโอนเงินธนาคารไทยจาก QR Code ผ่านผู้ให้บริการตรวจสอบสลิป (EasySlip) รองร… |
| 2026-12-02 04:03:51 | [wag-run/managed-nodes](https://www.nuget.org/packages/wag-run%2Fmanaged-nodes) | v0.1.0 |  | GitHub and Google nodes for wag.run, maintained by the wag.run project. |
| 2026-12-02 04:14:56 | [erdmannfreunde/contao-mail-automation-bundle](https://www.nuget.org/packages/erdmannfreunde%2Fcontao-mail-automation-bundle) | 1.0.0 | Erdmann & Freunde | Mail Automation (Drip) Bundle for Contao 5 - Trigger-basierte E-Mail-Sequenzen… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
