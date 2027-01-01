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

## Latest list — 2027-01-01 21:20 UTC

New packages created between 2027-01-01 20:20 UTC and 2027-01-01 21:20 UTC.

[Full CSV](data/new-packagist-packages-2027-01-01T21-20-36-260764Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2027-01-01 20:21:01 | [autum/chatbot-tool-google-people](https://www.nuget.org/packages/autum%2Fchatbot-tool-google-people) | v0.1.0 |  | Google People (Google Contacts) OAuth2 tool package for Autum Chatbot (search c… |
| 2027-01-01 20:24:55 | [mplx/academicai](https://www.nuget.org/packages/mplx%2Facademicai) | 0.1.0 | mplx | A client for the Academic AI API: chat with RAG, knowledge bases, tailored AIs,… |
| 2027-01-01 20:25:59 | [noxx/eve-esi](https://www.nuget.org/packages/noxx%2Feve-esi) | v0.1.0 | Dejan Horakovic | A lightweight, dependency-free PHP client for the EVE Online ESI API. |
| 2027-01-01 20:27:36 | [michaelbmuller/iapws-95](https://www.nuget.org/packages/michaelbmuller%2Fiapws-95) | v0.1.0 | Michael B Muller | IAPWS-95 water and steam properties for PHP: the scientific reference equation… |
| 2027-01-01 20:29:34 | [klxm/a11y](https://www.nuget.org/packages/klxm%2Fa11y) | 1.0.0-beta.2 | Thomas Skerbis; KLXM Crossmed… | Accessibility checker for REDAXO 6: PHP rules on the rendered HTML (extensible… |
| 2027-01-01 20:38:15 | [autum/chatbot-tool-whatsapp](https://www.nuget.org/packages/autum%2Fchatbot-tool-whatsapp) | v0.1.0 |  | Official WhatsApp Business (Meta Cloud API) channel tool package for Autum Chat… |
| 2027-01-01 20:53:44 | [autum/chatbot-tool-helpdesk](https://www.nuget.org/packages/autum%2Fchatbot-tool-helpdesk) | v0.1.0 |  | Official Autum Helpdesk tool package for Autum Chatbot (open support tickets an… |
| 2027-01-01 20:54:48 | [michaelbmuller/humid-air](https://www.nuget.org/packages/michaelbmuller%2Fhumid-air) | v0.1.0 | Michael B Muller | Humid air (moist air) properties for PHP from the IAPWS G8-10 equation of state… |
| 2027-01-01 21:04:10 | [autum/chatbot-tool-agenda](https://www.nuget.org/packages/autum%2Fchatbot-tool-agenda) | v0.1.0 |  | Official Autum Agenda tool package for Autum Chatbot (look up, search, create,… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
