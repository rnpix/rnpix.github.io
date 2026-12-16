### Photo Browser

Demo repo for [robnagler/rnpix](https://github.com/robnagler/rnpix), which
allows you to search images in browser via a db.

The pictures and captions in the 1968 and 1973 folders were taken from
[NASA on The Commons](https://www.flickr.com/photos/nasacommons/). The pictures
in the newer folders are from NASA, NOAA, the U.S. Fish and Wildlife Service,
and the U.S. National Archives, by way of
[Wikimedia Commons](https://commons.wikimedia.org/), and their captions were
written for this demo. All pictures are public domain.

#### Demo

The 1933 to 2023 folders hold public domain images which show both modes,
including a heic and a movie. SOURCES.md gives the author or agency, license,
and source of every image, including the 1968 and 1973 folders.

Local python server (recommended): install rnpix, clone this repo, and run the
server from the clone. The database `rnpix.sqlite` and the `meta.json` files
are committed, so nothing needs to be built:

    pip install git+https://github.com/robnagler/rnpix.git
    git clone https://github.com/rnpix/rnpix.github.io.git
    RNPIX_ROOT=$PWD/rnpix.github.io rnpix server

Open http://localhost:1625. Type a word such as `bird`, then press
space or enter to search for it. Until then the box only suggests
words which complete what you typed, such as `nebula` for `neb`. Other
searches to try: `pelican`, `2010`, and `exploding star`.

The server is better than the static HTML version because it:

- matches by meaning as well as by word, so `exploding star` finds the nebulae
  and a supernova remnant, which no caption says in those words
- matches whole words only, expands contractions, and ignores small words,
  so results are not cluttered by partial or filler matches
- suggests completions for a partly typed word
- shows each day folder once, with the caption which best matches and up to 10
  thumbnails, best match first
- renders thumbnails and full size views on demand into a cache outside the
  archive, so heic and movie files work without `200/` or `web-cache/`
- searches an sqlite database, so it stays fast as the archive grows

To rebuild after changing captions or images, run the following. `rnpix meta`
needs the `claude` command for keywords, or Ollama with `--model qwen3:8b`.
Embeddings need Ollama with `nomic-embed-text`.

    cd <path>/rnpix.github.io
    export RNPIX_ROOT=$PWD
    rnpix meta
    rnpix db build

#### Static HTML version (legacy)

Visit https://rnpix.github.io

To run it locally:

    git clone https://github.com/rnpix/rnpix.github.io.git
    <open> rnpix.github.io/index.html

Open `index.html` in a browser and search, e.g.  `pelican`, `bird`, or
`2010`. It needs no install and works on GitHub Pages, because the
search is JavaScript over `rnpix-index.js` made by `rnpix indexer`. It
matches the words of captions and keywords, and years, months, and
days, but not by meaning. Its thumbnails and pages come from `rnpix
generate`.
