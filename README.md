# Arachnida

Two small tools for web image scraping and metadata inspection.

| Tool       | Does                                                    |
|------------|---------------------------------------------------------|
| `spider`   | Crawls a site and downloads its images                  |
| `scorpion` | Reads EXIF and file metadata from images                |

Supported formats: `jpg`, `jpeg`, `png`, `gif`, `bmp`.

Background on the concepts involved: [CONCEPTS.md](CONCEPTS.md).

## Usage

```bash
./spider [-r] [-l N] [-p PATH] URL
./scorpion FILE [FILE ...]
```

| Flag      | Default  | Effect                          |
|-----------|----------|---------------------------------|
| `-r`      | off      | Follow links recursively        |
| `-l N`    | `5`      | Max recursion depth (with `-r`) |
| `-p PATH` | `./data/`| Download directory              |

## Examples

```bash
# Grab images from one page
./spider https://example.com

# Crawl 2 levels deep into a custom folder
./spider -r -l 2 -p ./imgs https://example.com

# Inspect what was downloaded
./scorpion ./imgs/*
```

## Notes

- No `wget`, `scrapy` or similar: crawling and parsing logic is hand-written.
- Metadata can leak authorship, device, location and timestamps; check before sharing images.
