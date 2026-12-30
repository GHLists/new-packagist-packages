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

## Latest list — 2026-12-30 07:20 UTC

New packages created between 2026-12-30 06:20 UTC and 2026-12-30 07:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-30T07-20-35-860755Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-30 06:42:33 | [waland/laravel](https://www.nuget.org/packages/waland%2Flaravel) | v0.1.0 | Waland | Send WhatsApp notifications from Laravel and receive replies, with Waland |
| 2026-12-30 06:47:11 | [launchyay/laravel-launch-check](https://www.nuget.org/packages/launchyay%2Flaravel-launch-check) | v1.0.0 | LaunchYay | php artisan launch:check names what is easy to forget before a Laravel app goes… |
| 2026-12-30 06:57:48 | [infrangible/m2-customer-group-home-page](https://www.nuget.org/packages/infrangible%2Fm2-customer-group-home-page) | 1.0.0 | Andreas Knollmann | Shows a different home page to each customer group, for example to wholesale cu… |
| 2026-12-30 07:12:08 | [bfsgradar/typo3-barrierefreiheitserklaerung](https://www.nuget.org/packages/bfsgradar%2Ftypo3-barrierefreiheitserklaerung) | v1.0.0 | BFSG-Radar | Barrierefreiheitserklärung nach § 14 BFSG für TYPO3: Inhaltselement mit den Ang… |
| 2026-12-30 07:12:49 | [asika/prompt-builder](https://www.nuget.org/packages/asika%2Fprompt-builder) | 0.1.0 | Simon Asika | PHP Prompt Builder - Build AI prompts in PHP with safe handling of untrusted in… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
