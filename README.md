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

## Latest list — 2027-01-01 23:19 UTC

New packages created between 2027-01-01 22:20 UTC and 2027-01-01 23:19 UTC.

[Full CSV](data/new-packagist-packages-2027-01-01T23-19-21-113105Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2027-01-01 22:24:12 | [launchyay/yii2-launch-check](https://www.nuget.org/packages/launchyay%2Fyii2-launch-check) | 1.0.0 | LaunchYay | yii launch-check names what is easy to forget before a Yii 2 app goes live: deb… |
| 2027-01-01 22:33:47 | [skip-the-rest/yii2-software-cost](https://www.nuget.org/packages/skip-the-rest%2Fyii2-software-cost) | 1.0.0 | Skip The Rest | What online software costs for your number of people, in a Yii 2 app: a compone… |
| 2027-01-01 22:34:07 | [kiltau/child-limit](https://www.nuget.org/packages/kiltau%2Fchild-limit) | 1.0.0 | Dmitrij Kiltau | Limits how many child nodes a node type takes |
| 2027-01-01 22:46:39 | [autum/chatbot-tool-http-request](https://www.nuget.org/packages/autum%2Fchatbot-tool-http-request) | v0.1.0 |  | Official universal REST/HTTP Request tool package for Autum Chatbot with built-… |
| 2027-01-01 22:54:07 | [autum/chatbot-tool-mcp-client](https://www.nuget.org/packages/autum%2Fchatbot-tool-mcp-client) | v0.1.0 |  | Official Model Context Protocol (MCP) universal client tool package for Autum C… |
| 2027-01-01 23:02:06 | [autum/chatbot-tool-brazil-lookup](https://www.nuget.org/packages/autum%2Fchatbot-tool-brazil-lookup) | v0.1.0 |  | Official Brazil Lookup (CEP via ViaCEP/BrasilAPI, CNPJ & Bank Codes via BrasilA… |
| 2027-01-01 23:10:45 | [michaelbmuller/iapws-ice](https://www.nuget.org/packages/michaelbmuller%2Fiapws-ice) | v0.1.0 | Michael B Muller | Properties of ice for PHP: the IAPWS equation of state of ordinary ice, ice Ih… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
