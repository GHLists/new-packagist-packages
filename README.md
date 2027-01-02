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

## Latest list — 2027-01-02 02:21 UTC

New packages created between 2027-01-02 01:21 UTC and 2027-01-02 02:21 UTC.

[Full CSV](data/new-packagist-packages-2027-01-02T02-21-12-062662Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2027-01-02 01:21:49 | [autum/chatbot-tool-elevenlabs](https://www.nuget.org/packages/autum%2Fchatbot-tool-elevenlabs) | v0.1.0 |  | Official ElevenLabs Text-to-Speech (TTS) and Speech-to-Text (Scribe STT) tool p… |
| 2027-01-02 01:28:05 | [autum/chatbot-tool-groq](https://www.nuget.org/packages/autum%2Fchatbot-tool-groq) | v0.1.0 |  | Official Groq ultra-fast LPU LLM and Whisper Speech-to-Text (STT) tool package… |
| 2027-01-02 01:37:16 | [autum/chatbot-tool-calcom](https://www.nuget.org/packages/autum%2Fchatbot-tool-calcom) | v0.1.0 |  | Official Cal.com scheduling tool package for Autum Chatbot (Cal.com API v2: lis… |
| 2027-01-02 01:44:08 | [autum/chatbot-tool-socialmonitor](https://www.nuget.org/packages/autum%2Fchatbot-tool-socialmonitor) | v0.1.0 |  | Official Autum Social Monitor tool package for Autum Chatbot (social accounts &… |
| 2027-01-02 02:00:57 | [soroi/laravel-apis](https://www.nuget.org/packages/soroi%2Flaravel-apis) | v0.1.0 |  | API docs inside your Laravel or Nova app, read from its own code. |
| 2027-01-02 02:13:42 | [flawlessnode/dompdf-utf8](https://www.nuget.org/packages/flawlessnode%2Fdompdf-utf8) | v3.1.6.1 | The Dompdf Community; Flawles… | HTML to PDF converter for PHP with UTF-8 compatibility |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
