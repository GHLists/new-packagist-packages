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

## Latest list — 2027-01-02 00:19 UTC

New packages created between 2027-01-01 23:19 UTC and 2027-01-02 00:19 UTC.

[Full CSV](data/new-packagist-packages-2027-01-02T00-19-25-562039Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2027-01-01 23:20:39 | [galantis/mocksend](https://www.nuget.org/packages/galantis%2Fmocksend) | v0.1.0 | Galantis Engine | Wait in a PHPUnit, Pest, Laravel or Symfony test for the email or WhatsApp mess… |
| 2027-01-01 23:21:57 | [autum/chatbot-tool-anthropic](https://www.nuget.org/packages/autum%2Fchatbot-tool-anthropic) | v0.1.0 |  | Official Anthropic Claude LLM provider and tool package for Autum Chatbot (Neur… |
| 2027-01-01 23:28:52 | [autum/chatbot-tool-huggingface](https://www.nuget.org/packages/autum%2Fchatbot-tool-huggingface) | v0.1.0 |  | Official Hugging Face Inference Router LLM provider and tool package for Autum… |
| 2027-01-01 23:39:45 | [autum/chatbot-tool-google-sheets](https://www.nuget.org/packages/autum%2Fchatbot-tool-google-sheets) | v0.1.0 |  | Official Google Sheets tool package for Autum Chatbot (read ranges, search rows… |
| 2027-01-01 23:44:25 | [vikas5914/nativephp-ota](https://www.nuget.org/packages/vikas5914%2Fnativephp-ota) | v0.2.0 | Vikas Kapadiya | Self-hosted, signed over-the-air updates for NativePHP Mobile apps, from your o… |
| 2027-01-01 23:50:28 | [autum/chatbot-tool-telegram](https://www.nuget.org/packages/autum%2Fchatbot-tool-telegram) | v0.1.1 |  | Official Telegram Bot channel and messaging tool package for Autum Chatbot (get… |
| 2027-01-01 23:57:45 | [intellex/json](https://www.nuget.org/packages/intellex%2Fjson) | v1.0.0 | Ivan Sabo | Micro library to handle a few pain points around JSON encoding and parsing |
| 2027-01-02 00:12:52 | [autum/chatbot-tool-instagram](https://www.nuget.org/packages/autum%2Fchatbot-tool-instagram) | v0.1.0 |  | Official Instagram Direct (Meta Graph Messaging API) omnichannel tool package f… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
