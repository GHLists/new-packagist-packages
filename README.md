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

## Latest list — 2026-12-29 13:23 UTC

New packages created between 2026-12-29 12:19 UTC and 2026-12-29 13:23 UTC.

[Full CSV](data/new-packagist-packages-2026-12-29T13-23-29-954909Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-29 12:21:41 | [catlyn/data-import-bundle](https://www.nuget.org/packages/catlyn%2Fdata-import-bundle) | v1.0.1 | Vezo Labs | Data import for Catlyn: import Excel, CSV and JSON files into data objects thro… |
| 2026-12-29 12:21:47 | [catlyn/opensearch-client-bundle](https://www.nuget.org/packages/catlyn%2Fopensearch-client-bundle) | v1.0.0 | Vezo Labs | OpenSearch clients for Catlyn: configure one or more clusters in YAML and use t… |
| 2026-12-29 12:22:51 | [tiny-blocks/id-number](https://www.nuget.org/packages/tiny-blocks%2Fid-number) | 1.0.1 | Gustavo Freze de Araujo Santos | Immutable value objects for PHP that validate, format, and mask the identificat… |
| 2026-12-29 12:27:10 | [ui-awesome/html-purifier](https://www.nuget.org/packages/ui-awesome%2Fhtml-purifier) | 0.1.0 | Wilmer Arambula | Purify untrusted HTML5 with an allowlist policy that rebuilds markup from a sta… |
| 2026-12-29 12:36:58 | [solvebeam/wp-coding-standards](https://www.nuget.org/packages/solvebeam%2Fwp-coding-standards) | v2.0.1 | SolveBeam; Remco Tolsma | SolveBeam WordPress Coding Standards for PHP_CodeSniffer. |
| 2026-12-29 12:47:03 | [sritterkh/contao-oidcauthentication](https://www.nuget.org/packages/sritterkh%2Fcontao-oidcauthentication) | v1.2.0 | Steffen Ritter | OpenID Connect login for Contao: members and backend users, secure by default,… |
| 2026-12-29 12:47:03 | [sritterkh/laravel-openid](https://www.nuget.org/packages/sritterkh%2Flaravel-openid) | v1.2.0 | Steffen Ritter | OpenID Connect login for Laravel: secure by default, with pushed authorization… |
| 2026-12-29 12:47:03 | [sritterkh/symfony-bundle](https://www.nuget.org/packages/sritterkh%2Fsymfony-bundle) | v1.2.0 | Steffen Ritter | OpenID Connect login for Symfony: a security authenticator, secure by default,… |
| 2026-12-29 12:54:07 | [suprsonic/youtube-transcript](https://www.nuget.org/packages/suprsonic%2Fyoutube-transcript) | v0.1.0 | Suprsonic | YouTube transcripts in PHP and Laravel, also from servers YouTube refuses ("Sig… |
| 2026-12-29 13:20:41 | [dynamikasolucoesweb/yii2-suporte-tecnico](https://www.nuget.org/packages/dynamikasolucoesweb%2Fyii2-suporte-tecnico) | v1.0.0 | Dynamika Soluções Web | Suporte Técnico da Dynamika para painéis Yii2: chamados, avisos, manuais, vídeo… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
