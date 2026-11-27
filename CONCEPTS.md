# Concepts

The ideas behind the project, each kept to what you need to build it.

## Web scraping

Fetching pages with code and pulling data out of them, without a browser.
Here the data is image URLs.

## HTTP

The request/response protocol the web runs on.

- **GET**: asks the server for a resource (a page or an image).
- **Status codes**: `2xx` ok, `3xx` redirect, `4xx` client error, `5xx` server error.
- **Headers**: `Content-Type` says what came back (`text/html`, `image/png`). `User-Agent` says who is asking, and some sites block empty ones.

## HTML parsing

Turning raw HTML into elements you can query.

| Element       | Attribute | Gives            |
|---------------|-----------|------------------|
| `<img>`       | `src`     | Image to download |
| `<a>`         | `href`    | Page to crawl next |

## URLs

```
https://example.com:443/blog/post?id=1#top
scheme  host        port path      query fragment
```

- **Absolute or relative**: `/img/a.png` and `../a.png` must be resolved against the page's URL.
- **Normalization**: drop the `#fragment` and resolve `.`/`..` so the same page isn't visited twice.
### Host

```
https://blog.example.co.uk/
        sub  domain  TLD
```

- **Host** = subdomain(s) + registered domain + TLD (top-level domain).
- **Crawl scope**: you can follow links on the same host only (`blog.example.co.uk`), or on the whole registered domain (`*.example.co.uk`). Following external links makes the crawl effectively unbounded.
- **Pitfall**: a plain "ends with" check on the host is unsafe, because `evilexample.com` ends with `example.com`. Compare whole parts separated by dots. Also watch for TLDs made of two parts, like `co.uk`.

## Recursive crawling

The site is a graph: pages are nodes and links are edges.

- **Depth**: how many links away from the start URL you are (`-l`).
- **Visited set**: stops the crawler from looping on pages that link to each other.
- **Visit order**: there are two ways to walk the graph:

```
            start (depth 0)
           /     \
          A       B        depth 1
         / \       \
        C   D       E      depth 2
```

| Order | Name                           | Visits            | How                                                  |
|-------|--------------------------------|-------------------|------------------------------------------------------|
| Level by level | BFS (breadth-first search) | start, A, B, C, D, E | Queue: add links to the back, take pages from the front |
| One branch first | DFS (depth-first search)   | start, A, C, D, B, E | Recursion (or a stack): follow the first link right away |

  Both work with `-l`. BFS handles all depth 1 pages before any at depth 2, which makes the limit easier to follow. DFS is what a plain recursive function gives you.

## File types

A file extension is only a label. The real type is in the first bytes, called the *magic number*:

| Format | Signature (hex)        |
|--------|------------------------|
| JPEG   | `FF D8 FF`             |
| PNG    | `89 50 4E 47 0D 0A 1A 0A` |
| GIF    | `47 49 46 38` (`GIF8`) |
| BMP    | `42 4D` (`BM`)         |

## Metadata

Data about data. There are two layers:

- **Filesystem**: size, permissions, and modified/accessed/changed times (`stat`). The OS stores these, not the file.
- **Embedded**: stored inside the file itself (EXIF, PNG text chunks, GIF comments).

## EXIF

A tag-based metadata format, mostly found in JPEG (and sometimes PNG and others).

- Stored as TIFF-style tag/value entries in an `APP1` segment.
- Common tags: camera make/model, `DateTimeOriginal`, exposure, orientation, software, and **GPS** coordinates.
- Many sites strip EXIF on upload. Images taken straight from a camera or phone often keep it.

## Why it matters (security)

- **OSINT**: metadata can reveal where, when and with what device a photo was taken, and who edited it.
- **Privacy**: strip metadata before publishing files. That is what the bonus "delete" option does.
- **Scraping etiquette**: `robots.txt`, rate limiting and timeouts keep the crawler from hammering a server.
