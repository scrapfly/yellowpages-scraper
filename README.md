<p align="center">
  <a href="https://scrapfly.io/scrapers/yellowpages"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Yellow Pages Scraper for Python. Local business listings." width="100%">
  </picture></a>
</p>

# Yellow Pages Scraper for Python

Search for a type of business with `scrape_search`. To read the details of specific listings, send their URLs to `scrape_pages`.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-yellowpages) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/yellowpages-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [yellowpages.py](yellowpages.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_pages` | `urls` | None |
| `scrape_search` | `query` | `location`, `max_pages` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_search '{"query": "QUERY", "max_pages": 1}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_search`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "name": {"type": "string"},
      "address": {
        "type": "object",
        "properties": {
          "addressCountry": {"type": "string"},
          "streetAddress": {"type": "string"},
          "addressLocality": {"type": "string"},
          "addressRegion": {"type": "string"},
          "postalCode": {"type": "string"}
        }
      },
      "telephone": {"type": "string"}
    }
  }
}
```

<details>
<summary><code>scrape_pages</code> · name, categories, rating, ratingCount</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "name": {"type": "string"},
      "categories": {"type": "array", "items": {"type": "string"}},
      "rating": {"type": "string"},
      "ratingCount": {"type": "string"},
      "phone": {"type": "string"},
      "website": {"type": "string"},
      "address": {"type": "string"}
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/yellowpages-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
