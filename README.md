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

## Latest list — 2027-01-02 16:21 UTC

New packages created between 2027-01-02 15:21 UTC and 2027-01-02 16:21 UTC.

[Full CSV](data/new-packagist-packages-2027-01-02T16-21-21-918638Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2027-01-02 15:44:34 | [possy/api-sdk](https://www.nuget.org/packages/possy%2Fapi-sdk) | v1.0.0 | Possy.ru | Официальный PHP SDK для API Possy.ru: товары, цены, штрихкоды, поиск, выгрузки… |
| 2027-01-02 15:50:06 | [vpndetection/typo3](https://www.nuget.org/packages/vpndetection%2Ftypo3) | v1.0.0 | VPNDetection | Flags or refuses a TYPO3 form that somebody sends through a VPN, Tor or a proxy. |
| 2027-01-02 15:51:59 | [pierreminiggio/telegram-bot-client](https://www.nuget.org/packages/pierreminiggio%2Ftelegram-bot-client) | 1.0.0 |  | A small Telegram Bot API client: messages, audio, inline buttons, message clean… |
| 2027-01-02 15:56:54 | [tiny-blocks/phone](https://www.nuget.org/packages/tiny-blocks%2Fphone) | 1.0.0 | Gustavo Freze de Araujo Santos | Provides an immutable phone number value object for PHP that reads, validates,… |
| 2027-01-02 16:08:06 | [drupal/clipboardjs_js](https://www.nuget.org/packages/drupal%2Fclipboardjs_js) | 2.0.11 |  | Installs the clipboard.js JavaScript library from npm for Drupal modules and th… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
