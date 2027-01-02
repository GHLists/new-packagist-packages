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

## Latest list — 2027-01-02 09:20 UTC

New packages created between 2027-01-02 08:21 UTC and 2027-01-02 09:20 UTC.

[Full CSV](data/new-packagist-packages-2027-01-02T09-20-33-461814Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2027-01-02 08:36:03 | [mailsarecheap/mailsarecheap](https://www.nuget.org/packages/mailsarecheap%2Fmailsarecheap) | v1.0.0 |  | The mailsarecheap API: transactional email, newsletters, domains and webhooks. |
| 2027-01-02 08:36:05 | [ultronstudio/open-code-provenance-sdk](https://www.nuget.org/packages/ultronstudio%2Fopen-code-provenance-sdk) | v0.9.0 |  | Read-only OCP public API client |
| 2027-01-02 08:41:15 | [phroneticlabs/payments](https://www.nuget.org/packages/phroneticlabs%2Fpayments) | v0.1.0 |  | Take payments with Khalti, eSewa, Fonepay and NepalPay through one API. |
| 2027-01-02 08:50:47 | [aipay/mpesa-hash-decode](https://www.nuget.org/packages/aipay%2Fmpesa-hash-decode) | v0.1.0 |  | Finds the phone number behind the SHA-256 that M-Pesa sends in its payment mess… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
