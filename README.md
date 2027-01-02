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

## Latest list — 2027-01-02 04:21 UTC

New packages created between 2027-01-02 03:20 UTC and 2027-01-02 04:21 UTC.

[Full CSV](data/new-packagist-packages-2027-01-02T04-21-42-668446Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2027-01-02 03:52:42 | [blockberg/one](https://www.nuget.org/packages/blockberg%2Fone) | v0.1.0 | Yang | One place to switch the Floes of Blockberg on and off. |
| 2027-01-02 03:52:43 | [blockberg/one-essential](https://www.nuget.org/packages/blockberg%2Fone-essential) | v0.1.0 | Yang | Essential, the Collection of Floes that comes with Blockberg One. |
| 2027-01-02 03:52:45 | [blockberg/one-laravel](https://www.nuget.org/packages/blockberg%2Fone-laravel) | v0.1.0 | Yang | Blockberg One for Laravel: the Floes of Essential in the editor and on the page… |
| 2027-01-02 03:52:46 | [blockberg/one-symfony](https://www.nuget.org/packages/blockberg%2Fone-symfony) | v0.1.0 | Yang | Blockberg One for Symfony: the Floes of Essential in the form field and on the… |
| 2027-01-02 03:52:48 | [blockberg/one-yii3](https://www.nuget.org/packages/blockberg%2Fone-yii3) | v0.1.0 | Yang | Blockberg One for Yii3: the Floes of Essential in the input widget and on the p… |
| 2027-01-02 03:58:18 | [autum/chatbot-tool-sql-database](https://www.nuget.org/packages/autum%2Fchatbot-tool-sql-database) | v0.1.1 |  | Official read-only SQL Database connector (MySQL, MariaDB, PostgreSQL DBaaS) fo… |
| 2027-01-02 04:04:16 | [autum/chatbot-tool-s3-storage](https://www.nuget.org/packages/autum%2Fchatbot-tool-s3-storage) | v0.1.1 |  | Official S3-compatible Object Storage tool (AWS S3, Cloudflare R2, MinIO, Digit… |
| 2027-01-02 04:05:04 | [hebertcisco/native-php-accelerometer](https://www.nuget.org/packages/hebertcisco%2Fnative-php-accelerometer) | v0.1.0 |  | Stream the device accelerometer into PHP with NativePHP Mobile, on iOS and Andr… |
| 2027-01-02 04:11:46 | [autum/chatbot-tool-supabase](https://www.nuget.org/packages/autum%2Fchatbot-tool-supabase) | v0.1.1 |  | Official Supabase tool package (PostgREST Database, RPC, and Storage Buckets ov… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
