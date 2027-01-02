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

## Latest list — 2027-01-02 13:18 UTC

New packages created between 2027-01-02 12:20 UTC and 2027-01-02 13:18 UTC.

[Full CSV](data/new-packagist-packages-2027-01-02T13-18-41-26792Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2027-01-02 12:20:37 | [ssaezba/datamodel-rdf](https://www.nuget.org/packages/ssaezba%2Fdatamodel-rdf) | 0.1.0 | Sergio Sáez | RDF serialization (RDF/XML, Turtle) compatible with OSLC and HTTP resolver of r… |
| 2027-01-02 12:29:11 | [baidouabdellah/laravel-relay-sync](https://www.nuget.org/packages/baidouabdellah%2Flaravel-relay-sync) | v1.0.0 |  | Bidirectional encrypted Laravel callbacks with durable retries, topic handlers… |
| 2027-01-02 12:46:17 | [karabella/laravel-multifactor](https://www.nuget.org/packages/karabella%2Flaravel-multifactor) | v1.0.0 | Karabella | Двухфакторная авторизация через Multifactor (multifactor.ru) для Laravel + Iner… |
| 2027-01-02 12:50:18 | [pdmfc/nova-ai-filters](https://www.nuget.org/packages/pdmfc%2Fnova-ai-filters) | v1.0.0 | João Mendonça | Filter Laravel Nova resources by describing what you are looking for. AI fills… |
| 2027-01-02 13:03:34 | [msstc4phpext/html-sanitizer](https://www.nuget.org/packages/msstc4phpext%2Fhtml-sanitizer) | 0.1.0 | Maxim Shamaev | Cleans untrusted HTML; written in Rust, configured like HTMLPurifier |
| 2027-01-02 13:04:17 | [kikpin/pinterest-presets](https://www.nuget.org/packages/kikpin%2Fpinterest-presets) | v1.0.0 | Faraz Xavier | Zero-dependency PHP library for Pinterest and Open Graph image dimension preset… |
| 2027-01-02 13:06:14 | [linna/psr7](https://www.nuget.org/packages/linna%2Fpsr7) | v0.1.0 | Sebastian Rapetti | Linna PSR-7 implementation |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
