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

## Latest list — 2026-11-29 08:21 UTC

New packages created between 2026-11-29 07:21 UTC and 2026-11-29 08:21 UTC.

[Full CSV](data/new-packagist-packages-2026-11-29T08-21-12-258222Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-29 07:23:42 | [jaizendra-netizen/linkedin-url-normalizer](https://www.nuget.org/packages/jaizendra-netizen%2Flinkedin-url-normalizer) | 1.0.0 | OneGTMLab | PHP CLI and library: reshape LinkedIn profile URLs in a CSV into one canonical… |
| 2026-11-29 07:23:43 | [jaizendra-netizen/email-readability-score](https://www.nuget.org/packages/jaizendra-netizen%2Femail-readability-score) | 1.0.0 | OneGTMLab | PHP CLI and library: give each email body in a CSV a rough Flesch reading ease… |
| 2026-11-29 07:28:23 | [klsoft/auth-session](https://www.nuget.org/packages/klsoft%2Fauth-session) | 1.0.0 |  | Session based authentication |
| 2026-11-29 08:09:49 | [programster/webauthn-wrapper](https://www.nuget.org/packages/programster%2Fwebauthn-wrapper) | 0.1.0 | Stuart Page | Passkey (WebAuthn) registration and sign-in, as a small, type-safe wrapper arou… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
