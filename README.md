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

## Latest list — 2027-01-01 22:20 UTC

New packages created between 2027-01-01 21:20 UTC and 2027-01-01 22:20 UTC.

[Full CSV](data/new-packagist-packages-2027-01-01T22-20-37-745303Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2027-01-01 21:29:40 | [autum/chatbot-tool-wiki](https://www.nuget.org/packages/autum%2Fchatbot-tool-wiki) | v0.1.0 |  | Official Autum Wiki (BookStack) tool package for Autum Chatbot (search docs, li… |
| 2027-01-01 21:32:01 | [vpndetection/module-order-check](https://www.nuget.org/packages/vpndetection%2Fmodule-order-check) | v1.0.0 | VPNDetection | Notes, holds or refuses a Magento order when its buyer checks out through a VPN… |
| 2027-01-01 21:36:57 | [autum/chatbot-tool-webchat](https://www.nuget.org/packages/autum%2Fchatbot-tool-webchat) | v0.1.0 |  | Official Web Chat Widget channel tool package for Autum Chatbot (custom visual… |
| 2027-01-01 21:45:24 | [jovibarba/contao-kachelgrid](https://www.nuget.org/packages/jovibarba%2Fcontao-kachelgrid) | 1.0.0 | Jovibarba | Kachel-Grid für Contao: verschieden große, farbige Kacheln mit Bild, Text und L… |
| 2027-01-01 21:48:16 | [autum/chatbot-tool-language-detection](https://www.nuget.org/packages/autum%2Fchatbot-tool-language-detection) | v0.1.0 |  | Official offline Language Detection tool package for Autum Chatbot powered by p… |
| 2027-01-01 22:01:53 | [bryyce/ovh-bundle](https://www.nuget.org/packages/bryyce%2Fovh-bundle) | v0.1.0 | Brice Robin | Unofficial OVHcloud API v2 client and Symfony bundle (OAuth2, retries, paginati… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
