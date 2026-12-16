### Demo of my Photo Software

See @robnagler/rnpix for more details.

The pictures and text in this demo were taken from
[NASA on The Commons](https://www.flickr.com/photos/nasacommons/)
and are all public domain.

#### Demo

The 1933 to 2023 folders hold public domain images (see SOURCES.md) which
show both modes. The photos include a heic and a movie.

Static: open `index.html` in a browser and search, e.g. `pelican` or `2010`.

Dynamic: install rnpix, then from this directory:

    pip install git+https://github.com/robnagler/rnpix.git
    export RNPIX_ROOT=$PWD
    rnpix meta .
    rnpix db build .
    rnpix server

`RNPIX_ROOT` is where `rnpix.sqlite` is written and read. Use another
`--port` (e.g. `rnpix server --port 1626`) if a server is already on 1625.
Open http://localhost:1625. Try `pelican`, `exploding star` (matches by
meaning), or `neb` (suggests `nebula`). `rnpix meta` needs the `claude`
command for keywords, or Ollama with `--model qwen3:8b`.
