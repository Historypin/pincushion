# pincushion

[![Test](https://github.com/historypin/pincushion/actions/workflows/test.yml/badge.svg)](https://github.com/historypin/pincushion/actions/workflows/test.yml)

*pincushion* is a command line tool for creating archives of resources on [Historypin]. It reads data from the Historypin data export API and writes a static website to a given directory, which you can open in a browser without an Internet connection. The resulting file structure looks something like:

```
archive
├── collections
│   ├── 12
│   │   ├── image.jpg
│   │   └── index.html
│   └── 34
│       ├── image.jpg
│       └── index.html
├── data.json
├── index.html
├── index.jpg
├── map
│   ├── basemap.js
│   ├── index.html
│   ├── leaflet
│   └── pins.geojson
├── pins
│   ├── 123
│   │   ├── image.jpg
│   │   └── index.html
│   ├── 1001
│   │   ├── index.html
│   │   ├── media.mp3
│   │   └── poster.jpg
│   └── 2112
│       ├── index.html
│       ├── media.mp4
│       └── poster.jpg
└── tags
    ├── index.html
    └── san francisco.html
```

Each pin has its own directory, which contains its uploaded media (image, audio or video). Video and audio pins also get a `poster.jpg`, the thumbnail from the site the media came from. The `data.json` file holds the records fetched from the Historypin API, exactly as the API returned them, and is used to build the static site.

Here is an archive of the [Shift Collective Network](https://historypin.org/collections/27616) collection, whose pins were contributed by community archives and licensed [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). Its front page shows the collection's sub-collections:

![The front page of an archive, with a grid of sub-collections such as La Historia Museum, Tibetan Freedom Concert 1996 and Warrior Women Project](https://raw.githubusercontent.com/historypin/pincushion/main/docs/images/shift-collective-index.jpg)

Each pin's page shows its media, description and details:

![A pin's page, with a photograph of founding members of La Historia Museum in El Monte, its description, and details such as its date, location, creator, licence and tags](https://raw.githubusercontent.com/historypin/pincushion/main/docs/images/shift-collective-pin.jpg)

The pages use your browser's own fonts and colours, and follow its light or dark mode.

## Install

pincushion needs Python 3.11 or later.

```shell
pip install pincushion
```

pincushion uses [yt-dlp](https://github.com/yt-dlp/yt-dlp) to download video and audio, and yt-dlp needs [ffmpeg](https://ffmpeg.org/) to convert them to MP4 and MP3. Install ffmpeg with your package manager, for example `brew install ffmpeg` or `apt install ffmpeg`. Sites like YouTube change often, and an old yt-dlp soon stops working with them, so upgrade it before making an archive:

```shell
pip install --upgrade yt-dlp
```

Some media can't be downloaded at all, for example SoundCloud tracks the rights holder protects with DRM. The pin's page then says so and links to the original.

## Get an API key

pincushion needs a Historypin API key:

1. Log in to Historypin and go to <https://historypin.org/api-keys/>.
2. Click "Generate API Key" and copy the key. It's only shown once.

If you already have a key, "Generate New Key" replaces it, and the old key stops working straight away.

API access is a feature that a Historypin admin turns on for your account. Without it, the API refuses your key and pincushion tells you so.

pincushion reads the key from the `HISTORYPIN_KEY` environment variable, or from the `--api-key` option. If you keep it in a `.env` file, load it into your shell first:

```shell
set -a; . .env; set +a
```

By default pincushion talks to <https://historypin.org>. To use another Historypin site, such as a local copy, set `HISTORYPIN_SITE` or pass `--site`:

```shell
pincushion user --site http://localhost:8000
```

## Use

Create an archive of your own pins and collections:

```shell
pincushion user --archive-path my-archive
```

Open `my-archive/index.html` in your browser.

Create an archive of a collection and all its sub-collections, using the collection's ID (the number in its Historypin URL, as in `/collections/1234/`):

```shell
pincushion collection --collection-id 1234 --archive-path my-collection
```

### The map

The archive works offline, but the map shows more when the archive is on a web server:

- **Opened from a file** (a `file://` address, as when you double-click `index.html`), or offline, the map draws coastlines, lakes and country borders from [Natural Earth](https://www.naturalearthdata.com/) data stored in the archive. That's enough to see where the pins are, but there are no streets, so a pin's location link opens the map zoomed to its region.
- **Served from a web server** and online, which includes putting the archive on the web, the map adds street-level detail from [OpenStreetMap](https://www.openstreetmap.org/), and a pin's location link zooms in to its street. OpenStreetMap's servers refuse pages opened from a file, so the archive only uses them when it's served.

| Opened from a file | Served from a web server |
| --- | --- |
| ![The map opened from a file, showing the Southern California coastline and clusters of pins](https://raw.githubusercontent.com/historypin/pincushion/main/docs/images/shift-collective-map-file.jpg) | ![The map served from a web server, showing the streets of El Monte around a pin](https://raw.githubusercontent.com/historypin/pincushion/main/docs/images/shift-collective-map-served.jpg) |

To serve an archive on your own computer with Python:

```shell
cd my-archive
python3 -m http.server
```

Then open <http://localhost:8000/>.

### What your key can archive

- **A regular key** archives your own pins, and the collections you own or manage. A collection archive made with a regular key includes only your own pins in that collection. pincushion warns you, and says on the archive's front page, when it leaves out pins or collections the key can't see.
- **A staff key** can archive any member (`pincushion user --user-id N`) or a whole collection, including everyone's pins. An archive of another member includes the collections they own, but not ones they only manage.

`--user-id` is the member's user ID, which is **not** the number in their profile's URL (`/members/<n>/`). You can find it in the Historypin admin, or as the `creator_id` of one of their pins in the API. pincushion prints the name of the member it's archiving when it starts, so you can stop it if it's the wrong person.

The archive doesn't include comments or tours, because the export API doesn't provide them yet. The API returns at most 10,000 items in a list, and pincushion warns you if a list reaches that limit.

Requests are rate limited (100 an hour for a regular key, 1000 for a staff key). When pincushion hits the limit, it waits until it can continue, which can take up to an hour.

### Other commands

- `pincushion regenerate --archive-path DIR` rebuilds the website from an existing archive's `data.json`, without fetching the data again. It also downloads any media that's missing. Image links can expire, so pass your API key to let pincushion get fresh ones.
- `pincushion media --archive-path DIR` downloads any media that's missing from an archive.
- `pincushion user-data --output FILE` and `pincushion collection-data --collection-id N --output FILE` save the JSON without building a website.

The commands that download video and audio accept `--cookie-file`, which is passed to [yt-dlp](https://github.com/yt-dlp/yt-dlp/wiki/FAQ#how-do-i-pass-cookies-to-yt-dlp).

pincushion logs what it fetches and downloads, and any failures, to `pincushion.log` in the current directory.

## Upgrading from 0.5 or earlier

pincushion 0.6 works with the new Historypin site's API. Archives made with 0.5 or earlier used the old Historypin API, and `regenerate` can't read them, so fetch them again with 0.6.

[Historypin]: https://historypin.org
