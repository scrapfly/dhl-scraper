<p align="center">
  <a href="https://scrapfly.io/blog/posts/how-to-scrape-dhl"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="DHL Scraper for Python. Shipment tracking events." width="100%">
  </picture></a>
</p>

# DHL Scraper for Python

Pass your tracking number to `scrape_tracking` to read the shipment history. Keep tracking numbers out of logs and issue reports.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-dhl) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/dhl-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [dhl.py](dhl.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_tracking` | `tracking_number` | None |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_tracking '{"tracking_number": "TRACKING_NUMBER"}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

This JSON Schema lists common fields. A page may omit some of them.

### `scrape_tracking`

```json
{
  "type": "object",
  "properties": {
    "classification": {"type": "string"},
    "tracking_number": {"type": "string"},
    "status": {"type": ["string", "null"]},
    "events": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "timestamp": {"type": ["string", "null"]},
          "status": {"type": ["string", "null"]},
          "description": {"type": ["string", "null"]},
          "location": {"type": ["string", "null"]}
        }
      }
    },
    "estimated_delivery": {"type": ["string", "null"]},
    "origin": {"type": ["string", "null"]},
    "destination": {"type": ["string", "null"]}
  }
}
```

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/dhl-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
