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

## Latest list — 2027-01-01 09:21 UTC

New packages created between 2027-01-01 08:22 UTC and 2027-01-01 09:21 UTC.

[Full CSV](data/new-packagist-packages-2027-01-01T09-21-37-396569Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2027-01-01 08:29:49 | [phineup/mail](https://www.nuget.org/packages/phineup%2Fmail) | v0.1.0 |  | Send and receive email with Phine UP Mail. |
| 2027-01-01 08:32:13 | [sendlib/sendlib-sdk](https://www.nuget.org/packages/sendlib%2Fsendlib-sdk) | v0.1.0 |  | Send email and manage contacts, campaigns and journeys with SendLib |
| 2027-01-01 08:32:40 | [suyar/php-xid](https://www.nuget.org/packages/suyar%2Fphp-xid) | v0.4.2 |  | Native 64-bit PHP extension for generating and parsing IDs compatible with rs/x… |
| 2027-01-01 08:42:52 | [serpbase/serpbase](https://www.nuget.org/packages/serpbase%2Fserpbase) | v0.1.0 | SerpBase | Official PHP SDK for SerpBase — Real-Time Google Search, AI Mode, Amazon, YouTu… |
| 2027-01-01 09:02:13 | [urgesta/craft-page-keeper](https://www.nuget.org/packages/urgesta%2Fcraft-page-keeper) | 1.0.0 | Urgesta AS | Saves the finished HTML of front-end pages for visitors who are not logged in a… |
| 2027-01-01 09:02:13 | [urgesta/craft-phrasebook](https://www.nuget.org/packages/urgesta%2Fcraft-phrasebook) | 1.0.0 | Urgesta AS | Edit your Craft site's static translations in the control panel, in a table wit… |
| 2027-01-01 09:02:13 | [urgesta/craft-pocket-links](https://www.nuget.org/packages/urgesta%2Fcraft-pocket-links) | 1.0.0 | Urgesta AS | Short links on your own site, such as /go/spring, that send visitors to an entr… |
| 2027-01-01 09:07:47 | [urgesta/craft-entry-type-limits](https://www.nuget.org/packages/urgesta%2Fcraft-entry-type-limits) | 1.0.0 | Urgesta AS | Set how many entries of each entry type a section may hold, and which user grou… |
| 2027-01-01 09:07:47 | [urgesta/craft-term-tips](https://www.nuget.org/packages/urgesta%2Fcraft-term-tips) | 1.0.0 | Urgesta AS | A glossary for Craft CMS. A Twig filter marks the first use of each term in you… |
| 2027-01-01 09:08:06 | [dgateway/laravel](https://www.nuget.org/packages/dgateway%2Flaravel) | v0.1.0 |  | DGateway for Laravel — collect and disburse mobile money and card payments acro… |
| 2027-01-01 09:11:59 | [par/types](https://www.nuget.org/packages/par%2Ftypes) | v0.1.0 |  | Generic value types for PHP, starting with Optional. |
| 2027-01-01 09:12:14 | [juliaaan1/array-median](https://www.nuget.org/packages/juliaaan1%2Farray-median) | 1.0.0 | Ivan Abashin | Provides the array_median() function |
| 2027-01-01 09:17:01 | [zajelo/zajelo](https://www.nuget.org/packages/zajelo%2Fzajelo) | v0.1.0 |  | Send email with Zajelo: single emails, templates, contacts, events and webhooks. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
