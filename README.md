# Fireside Folio for CrossPoint

A [CrossPoint](https://github.com/crosspoint-reader/crosspoint-reader) plugin for the Xteink X4 and X3: browse and download free public-domain books, comics and magazines from [Fireside Folio](https://firesidefolio.com) on the reader itself.

- Lists: Books, Children's picture books, Comics, Magazines, and search.
- Every download is an EPUB sized for the 480 × 800 screen (pictures at most 800 px, greyscale, baseline JPEG).
- No account, no sign-in. Books are saved in `/Fireside Folio` on the SD card.

## Install

**From Plugin Hub:** on CrossPoint 2.0 (RC or nightly) with **Settings › Connectivity › Plugins** turned on, open **Home › Plugins › Plugin Hub**, find **Fireside Folio** under Community Plugins and install it.

**By hand:** download the latest release, and copy the `fireside-folio.crosspoint-plugin` folder to the SD card as `/.crosspoint/plugins/fireside-folio/` (or `/plugins/fireside-folio/`).

## Without the plugin

Any CrossPoint version can browse the same catalog as an OPDS server: add `https://firesidefolio.com/opds/catalog/xteink` under **Settings › Connectivity › OPDS Servers**. See the [Xteink guide](https://firesidefolio.com/guides/free-books-for-xteink).

## How it works

The plugin is only `device.json`: a catalog manifest that reads `https://firesidefolio.com/opds/catalog/xteink/plugin` (paged JSON: `type`, `source`, `language`, `q`, `page`, `limit`) and downloads each item's `url`. The same lists are available as OPDS at `/opds/catalog/xteink`.

## Licence

MIT. Fireside Folio is free and independent; it isn't affiliated with Xteink or the CrossPoint project. Questions: contact@firesidefolio.com.
