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

## Latest list — 2026-12-02 14:23 UTC

New packages created between 2026-12-02 13:19 UTC and 2026-12-02 14:23 UTC.

[Full CSV](data/new-packagist-packages-2026-12-02T14-23-08-86521Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-02 13:34:53 | [cubear/cwd_deploy_email](https://www.nuget.org/packages/cubear%2Fcwd_deploy_email) | v1.0.0 | Bill Juda | Drupal Custom module to send deploy emails. |
| 2026-12-02 13:53:03 | [sp4cecat/kodex-laravel-editor](https://www.nuget.org/packages/sp4cecat%2Fkodex-laravel-editor) | v0.1.0 |  | Laravel integration for Kodex Editor, a rich text editor: HTML sanitiser, uploa… |
| 2026-12-02 13:56:23 | [aseqbase/captcha](https://www.nuget.org/packages/aseqbase%2Fcaptcha) | v0.1 | Mohammad Fathi | CAPTCHA Plugin for aseqbase - Image generator CAPTCHA acceptor with admin panel |
| 2026-12-02 14:03:35 | [stougeiro/event](https://www.nuget.org/packages/stougeiro%2Fevent) | v0.1.0 | stougeiro | Lightweight event dispatcher with wildcard pattern matching and automatic dedup… |
| 2026-12-02 14:03:43 | [infrangible/m2-ai-traffic](https://www.nuget.org/packages/infrangible%2Fm2-ai-traffic) | 1.0.0 | Andreas Knollmann | Shows what AI brings to the shop: visitors and orders from ChatGPT, Perplexity,… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
