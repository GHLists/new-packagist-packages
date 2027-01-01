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

## Latest list — 2027-01-01 19:22 UTC

New packages created between 2027-01-01 18:20 UTC and 2027-01-01 19:22 UTC.

[Full CSV](data/new-packagist-packages-2027-01-01T19-22-41-9967Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2027-01-01 18:25:03 | [steadyprint/steadyprint](https://www.nuget.org/packages/steadyprint%2Fsteadyprint) | v0.1.1 | Bredholt Steadyprint | Client for Steadyprint, the HTML to PDF API: PDF/A, PDF/UA, Factur-X, ZUGFeRD a… |
| 2027-01-01 18:25:08 | [ravenriptide/default-user-bio](https://www.nuget.org/packages/ravenriptide%2Fdefault-user-bio) | v1.0.0 |  | Tiny private extension for the Second Chance Pub RP forum that populates user b… |
| 2027-01-01 18:31:53 | [shipmantis/mantis](https://www.nuget.org/packages/shipmantis%2Fmantis) | v0.5.0 |  | Mantis for PHP and Laravel: the branch database as plain Postgres, files, queri… |
| 2027-01-01 18:43:37 | [autum/chatbot-tool-gemini](https://www.nuget.org/packages/autum%2Fchatbot-tool-gemini) | v0.1.0 |  | Google Gemini LLM, Embeddings, and Toolkit package for Autum Chatbot (Google AI… |
| 2027-01-01 18:59:13 | [autum/chatbot-tool-google-places](https://www.nuget.org/packages/autum%2Fchatbot-tool-google-places) | v0.1.0 |  | Google Places API (New) tool package for Autum Chatbot (place search, details,… |
| 2027-01-01 19:12:01 | [autum/chatbot-tool-google-natural-language](https://www.nuget.org/packages/autum%2Fchatbot-tool-google-natural-language) | v0.1.0 |  | Google Cloud Natural Language API tool package for Autum Chatbot (sentiment, en… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
