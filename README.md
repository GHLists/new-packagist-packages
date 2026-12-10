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

## Latest list — 2026-12-10 21:18 UTC

New packages created between 2026-12-10 20:21 UTC and 2026-12-10 21:18 UTC.

[Full CSV](data/new-packagist-packages-2026-12-10T21-18-53-840572Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-10 20:24:19 | [workos/workos-php-workload-identity-github-actions](https://www.nuget.org/packages/workos%2Fworkos-php-workload-identity-github-actions) | v0.1.0 | WorkOS | GitHub Actions identity token provider for WorkOS workload identity federation |
| 2026-12-10 20:25:15 | [workos/workos-php-workload-identity-gcp](https://www.nuget.org/packages/workos%2Fworkos-php-workload-identity-gcp) | v0.1.0 | WorkOS | GCP metadata server identity token provider for WorkOS workload identity federa… |
| 2026-12-10 20:43:25 | [adachsoft/secrets-keeper-tool](https://www.nuget.org/packages/adachsoft%2Fsecrets-keeper-tool) | v0.1.0 | Arkadiusz Adach | Expose Secrets Keeper access requests and grant-backed operations as an AI tool. |
| 2026-12-10 20:46:13 | [gcgov/ollama-php](https://www.nuget.org/packages/gcgov%2Follama-php) | v1.0.0 | Garrett County Government | This is a PHP library for Ollama. Ollama is an open-source project that serves… |
| 2026-12-10 20:59:37 | [pixelbrackets/microsite-skeleton](https://www.nuget.org/packages/pixelbrackets%2Fmicrosite-skeleton) | 1.0.0 |  | Minimal PHP starter for microsites and tiny web apps: a few example routes and… |
| 2026-12-10 21:07:33 | [tencentcloud/nexa](https://www.nuget.org/packages/tencentcloud%2Fnexa) | 3.0.1719 | tencentcloudapi | TencentCloudApi php sdk nexa |
| 2026-12-10 21:16:14 | [hoseininjast/laravel-security-scan](https://www.nuget.org/packages/hoseininjast%2Flaravel-security-scan) | v1.0.0 | Hosein Normohamadi | A read-only security configuration scanner for Laravel applications: php artisa… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
