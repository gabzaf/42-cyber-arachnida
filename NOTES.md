# Notes

The build, step by step. Each step ends with something I can run and check before moving on.

## Spider

### 0. Setup

- [x] Choose a language.
- [x] Choose libraries. An HTTP client and an HTML parser are fine. Crawlers (`scrapy`, `wget`) are not.
- [x] Make `./spider` executable from the repo root.

**Check:** `./spider` runs and prints something.

### 1. Arguments

- [x] Parse `-r`, `-l N`, `-p PATH` and `URL`.
- [x] Defaults: no recursion, depth `5`, path `./data/`.
- [x] Reject bad input: no URL, `N` not a positive number, unknown flag.
- [x] Decide what `-l` without `-r` does (ignore it or error) and record it under Decisions.

**Check:** print the parsed options for a few combinations.

### 2. Fetch one page

- [ ] GET the URL with a timeout and a `User-Agent`.
- [ ] Handle non-`2xx` responses, connection errors and non-HTML `Content-Type`.

**Check:** print the HTML of a real page, and get a clean error on a bad URL.

### 3. Find images

- [ ] Collect `src` from every `<img>`.
- [ ] Resolve each one to an absolute URL.
- [ ] Keep only `.jpg`, `.jpeg`, `.png`, `.gif` and `.bmp` (ignore case and `?query`).
- [ ] Remove duplicates.

**Check:** print the image URL list for one page.

### 4. Download images

- [ ] Create the `-p` directory if it's missing.
- [ ] Build a filename from the URL and handle two files with the same name.
- [ ] Save in binary mode. Skip and report failed downloads.

**Check:** images open correctly from `./data/`.

### 5. Find links

- [ ] Collect `href` from every `<a>`.
- [ ] Resolve, normalize (drop `#fragment`) and filter by crawl scope.
- [ ] Skip `mailto:`, `javascript:`, `tel:` and non-HTTP schemes.

**Check:** print the next pages to visit for one page.

### 6. Recursion

- [ ] Crawl the links with `-r`, stopping at depth `N`.
- [ ] Keep a visited set so no page is fetched twice.

**Check:** run against a site with known structure, and confirm the depth limit holds and nothing loops.

### 7. Hardening

- [ ] One bad page or image never crashes the run.
- [ ] Add a small delay between requests.
- [ ] Show a clear summary at the end (pages visited, images saved, errors).

### Testing locally

I serve a few HTML pages I control with a known link tree and images:

```bash
python3 -m http.server 8000 -d tests/site
```

```bash
./spider -r -l 2 http://localhost:8000
```

## Scorpion

To plan once the spider is done.

## Decisions

Choices the subject leaves open, and what I picked.

| Topic | Choice | Why |
|-------|--------|-----|
| Language | Python 3.11 | Already installed, and the standard library covers HTTP, HTML parsing and arguments |
| Libraries | Standard library only: `urllib.request`, `html.parser`, `argparse` | Nothing to install for the evaluation, and the parsing logic stays my own |
| Entry point | `spider` file at the repo root with a `python3` shebang, made executable | The subject runs it as `./spider`, with no `.py` extension |
| `-l` without `-r` | Error: `-l requires -r` | The subject only defines `-l` together with `-r`, and silently ignoring it would hide a mistake |
| URL check | Only `http://` and `https://` with a host | Fail early with a clear message, before any network call |
| Bad input | `parser.error()`: prints usage plus a message, exits with `2` | Standard CLI behavior, and argparse already does this for its own errors |

## Log

What I did, what broke, what I learned.

- **Step 0**: created `spider` with `#!/usr/bin/env python3` and ran `chmod +x spider`. `./spider` prints a placeholder and exits with `0`. The shebang tells the OS which interpreter to use, and without `chmod +x` the shell refuses to run the file.
- **Step 1**: parsing with `argparse`. `-l` defaults to `None` so I can tell whether it was typed, then becomes `5`. A custom `type=positive_int` rejects `abc`, `0` and negatives. Combined flags (`-rl 3`) work for free. All the check cases pass.
