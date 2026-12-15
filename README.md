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

## Latest list — 2026-12-15 19:21 UTC

New packages created between 2026-12-15 18:22 UTC and 2026-12-15 19:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-15T19-21-21-896642Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-15 18:28:28 | [kinetis/ext-eventloop](https://www.nuget.org/packages/kinetis%2Fext-eventloop) | v1.0.0-rc1 | Alon Noy | Kinetis event loop: a native PHP event loop (Kinetis\EventLoop) implemented in… |
| 2026-12-15 18:34:39 | [adachsoft/event-trigger-symfony-bundle](https://www.nuget.org/packages/adachsoft%2Fevent-trigger-symfony-bundle) | v0.1.0 | Arkadiusz Adach | Symfony bundle for integrating the durable event and trigger engine. |
| 2026-12-15 18:51:29 | [datalogix/laravel-guardian](https://www.nuget.org/packages/datalogix%2Flaravel-guardian) | v0.1.0 | Ricardo Gobbo de Souza | Authentication for Laravel: login, registration, password reset, and e-mail ver… |
| 2026-12-15 18:51:32 | [datalogix/laravel-guardian-devices](https://www.nuget.org/packages/datalogix%2Flaravel-guardian-devices) | v0.1.0 | Ricardo Gobbo de Souza | Known devices for Laravel Guardian: the browsers each user logged in from, and… |
| 2026-12-15 18:51:57 | [datalogix/laravel-guardian-account](https://www.nuget.org/packages/datalogix%2Flaravel-guardian-account) | v0.1.0 | Ricardo Gobbo de Souza | Account pages for Laravel Guardian: the account page, profile, password update… |
| 2026-12-15 18:51:59 | [datalogix/laravel-guardian-activity](https://www.nuget.org/packages/datalogix%2Flaravel-guardian-activity) | v0.1.0 | Ricardo Gobbo de Souza | Account activity for Laravel Guardian: what happens to each account, kept and l… |
| 2026-12-15 18:52:02 | [datalogix/laravel-guardian-br](https://www.nuget.org/packages/datalogix%2Flaravel-guardian-br) | v0.1.0 | Ricardo Gobbo de Souza | Brazilian identifiers for Laravel Guardian: log in with a CPF or a CNPJ, and th… |
| 2026-12-15 18:52:07 | [datalogix/laravel-guardian-invitations](https://www.nuget.org/packages/datalogix%2Flaravel-guardian-invitations) | v0.1.0 | Ricardo Gobbo de Souza | Invitations for Laravel Guardian: accounts made by the application, whose users… |
| 2026-12-15 18:52:10 | [datalogix/laravel-guardian-notifications](https://www.nuget.org/packages/datalogix%2Flaravel-guardian-notifications) | v0.1.0 | Ricardo Gobbo de Souza | Notifications for Laravel Guardian: the security events, sent by e-mail or anot… |
| 2026-12-15 18:52:12 | [datalogix/laravel-guardian-oauth](https://www.nuget.org/packages/datalogix%2Flaravel-guardian-oauth) | v0.1.0 | Ricardo Gobbo de Souza | Social login for Laravel Guardian: log in and register with any Laravel Sociali… |
| 2026-12-15 18:52:15 | [datalogix/laravel-guardian-passkeys](https://www.nuget.org/packages/datalogix%2Flaravel-guardian-passkeys) | v0.1.0 | Ricardo Gobbo de Souza | Passkeys for Laravel Guardian: users log in with the fingerprint, the face or t… |
| 2026-12-15 18:52:18 | [datalogix/laravel-guardian-password-policy](https://www.nuget.org/packages/datalogix%2Flaravel-guardian-password-policy) | v0.1.0 | Ricardo Gobbo de Souza | Password policy for Laravel Guardian: forced password changes, password history… |
| 2026-12-15 18:52:21 | [datalogix/laravel-guardian-privacy](https://www.nuget.org/packages/datalogix%2Flaravel-guardian-privacy) | v0.1.0 | Ricardo Gobbo de Souza | Privacy pages for Laravel Guardian: data export, account deletion, inactive acc… |
| 2026-12-15 18:52:23 | [datalogix/laravel-guardian-sessions](https://www.nuget.org/packages/datalogix%2Flaravel-guardian-sessions) | v0.1.0 | Ricardo Gobbo de Souza | Active sessions for Laravel Guardian: where users are logged in, and logging th… |
| 2026-12-15 18:52:26 | [datalogix/laravel-guardian-two-factor](https://www.nuget.org/packages/datalogix%2Flaravel-guardian-two-factor) | v0.1.0 | Ricardo Gobbo de Souza | Two-factor authentication for Laravel Guardian: authenticator apps, e-mail and… |
| 2026-12-15 19:04:07 | [datalogix/laravel-guardian-email-login](https://www.nuget.org/packages/datalogix%2Flaravel-guardian-email-login) | v0.1.0 | Ricardo Gobbo de Souza | Logging in by e-mail for Laravel Guardian: users log in with a link or a code s… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
