# classics-reader-packs

The offline packs (zstd SQLite) that the [Classics Reader app](https://reader.solforged.io/) downloads, served at
<https://solforged.github.io/classics-reader-packs/>. They are built and published from
[solforged/classics-reader](https://github.com/solforged/classics-reader) by `bun run deploy:vercel`, which uploads
them as `packs.tar` to this repository's `packs` release and starts `.github/workflows/pages.yml`. Nothing else
lives here.
