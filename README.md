<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=opencritic-scraper"><img src="images/banner.png" alt="OpenCritic Scraper API by Piloterr – scrape OpenCritic data as JSON" width="100%"></a>
</p>

# OpenCritic Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=opencritic-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr OpenCritic Scraper API** lets you extract public data from OpenCritic as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **OpenCritic Game API** — Get one OpenCritic game by id or URL: Top Critic score, tier, developer, publisher, platforms, genres and release date.
- **OpenCritic Search API** — Search OpenCritic by game name and get the id, title and page address of the closest matching games, ready for a critic score lookup.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [OpenCritic Game API](#opencritic-game-api) | `/v2/opencritic/game` | 100 | Get one OpenCritic game by id or URL |
| [OpenCritic Search API](#opencritic-search-api) | `/v2/opencritic/search` | 100 | Search OpenCritic by game name and get the id, title and page address of the closest matching games, ready for a critic score lookup. |

## Table of contents

- [How it works](#how-it-works)
- [OpenCritic Game API](#opencritic-game-api)
- [OpenCritic Search API](#opencritic-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=opencritic-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## OpenCritic Game API

Get one OpenCritic game by id or URL: Top Critic score, tier, developer, publisher, platforms, genres and release date.

`GET | POST https://api.piloterr.com/v2/opencritic/game` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | OpenCritic game id or game page URL. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/opencritic/game",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "5403",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type OpencriticGame = {
  id?: number;
  url?: string;
  tier?: string;
  image?: string;
  score?: number;
  title?: string;
  genres?: string[];
  developer?: string;
  platforms?: string[];
  publisher?: string;
  description?: string;
  release_date?: string;
  reviews_count?: number;
};

const params = new URLSearchParams({
  "query": "5403",
});

const response = await fetch(`https://api.piloterr.com/v2/opencritic/game?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as OpencriticGame;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/opencritic/game
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "5403"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": 5403,
  "url": "https://opencritic.com/game/5403/celeste",
  "tier": "Mighty",
  "image": "https://img.opencritic.com/game/5403/o/8lqeMRxR.jpg",
  "score": 91.52,
  "title": "Celeste",
  "genres": [
    "Platformer",
    "Action"
  ],
  "developer": "Maddy Thorson",
  "platforms": [
    "PlayStation 4",
    "Xbox One"
  ],
  "publisher": "Maddy Makes Games",
  "description": "Celeste is a platformer about climbing a mountain, from the creators of TowerFall. Unravel the secrets of the mountain and overcome your …",
  "release_date": "2018-01-25",
  "reviews_count": 74
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | integer | OpenCritic game id. |
| `url` | string | Game page on OpenCritic. |
| `tier` | string | OpenCritic tier, such as Mighty, or null. |
| `image` | string | Box art URL, or null. |
| `score` | number | Top Critic average score out of 100, or null. |
| `title` | string | Game title. |
| `genres` | string[] | Genre names. |
| `developer` | string | Developer names, comma-separated, or null. |
| `platforms` | string[] | Platform names. |
| `publisher` | string | Publisher names, comma-separated, or null. |
| `description` | string | Game description, or null. |
| `release_date` | string | First release date as YYYY-MM-DD, or null. |
| `reviews_count` | integer | Number of critic reviews, or null. |

## OpenCritic Search API

Search OpenCritic by game name and get the id, title and page address of the closest matching games, ready for a critic score lookup.

`GET | POST https://api.piloterr.com/v2/opencritic/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Game name or an OpenCritic search address. |
| `page` | number | — | Page number. Only page 1 is available. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/opencritic/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "celeste",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type OpencriticSearch = {
  results?: {
    id?: number;
    url?: string;
    title?: string;
  }[];
  pagination?: {
    next?: unknown;
    page?: number;
    per_page?: number;
    total_pages?: unknown;
    total_results?: unknown;
  };
};

const params = new URLSearchParams({
  "query": "celeste",
});

const response = await fetch(`https://api.piloterr.com/v2/opencritic/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as OpencriticSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/opencritic/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "celeste"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": 5403,
      "url": "https://opencritic.com/game/5403",
      "title": "Celeste"
    },
    {
      "id": 13543,
      "url": "https://opencritic.com/game/13543",
      "title": "Celestian Tales"
    }
  ],
  "pagination": {
    "next": null,
    "page": 1,
    "per_page": 10,
    "total_pages": null,
    "total_results": null
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Closest games: id, title and page address. |
| `results[].id` | integer |  |
| `results[].url` | string |  |
| `results[].title` | string |  |
| `pagination` | object | page and per_page; total_results, total_pages and next are null. |
| `pagination.next` | null |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | null |  |
| `pagination.total_results` | null |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Game | Search |
|---|---|---|
| cURL (Bash) | [`game`](examples/curl/game.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`game`](examples/php/game.php) | [`search`](examples/php/search.php) |
| C# | [`game`](examples/csharp/Game.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`game`](examples/go/game.go) | [`search`](examples/go/search.go) |
| Java | [`game`](examples/java/GameExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`game`](examples/ruby/game.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`game`](examples/nodejs/game.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Listing monitoring** — Get alerted when new ads matching your criteria are published.
- **Price benchmarks** — Compute market prices per model, category or location.
- **Sourcing** — Find stock, vehicles, parts or equipment faster than manual browsing.
- **Market analytics** — Measure supply, turnover and pricing trends over time.
- **Data products** — Feed valuation models and dashboards with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — OpenCritic plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=opencritic-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape OpenCritic?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/opencritic/game` **100**, `/v2/opencritic/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=opencritic-scraper) for plans.

### What data does the OpenCritic API return?

Each endpoint returns structured JSON: **OpenCritic Game** — `id`, `url`, `tier`, `image`, `score`, `title`; **OpenCritic Search** — `results[]`, `results[].id`, `results[].url`, `results[].title`, `pagination`, `pagination.next`.

### How do I paginate OpenCritic results?

Use the `page` parameter and keep requesting while the response indicates more results.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [Agriaffaires Scraper API](https://github.com/piloterr/agriaffaires-scraper)
- [AllKeyShop Scraper API](https://github.com/piloterr/allkeyshop-scraper)
- [Amber Scraper API](https://github.com/piloterr/amberstudent-scraper)
- [Aqar Scraper API](https://github.com/piloterr/aqar-scraper)
- [Arabam Scraper API](https://github.com/piloterr/arabam-scraper)
- [Artnet Scraper API](https://github.com/piloterr/artnet-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=opencritic-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=opencritic-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=opencritic-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=opencritic-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>OpenCritic is a trademark of its respective owner. This repository is not affiliated with or endorsed by OpenCritic. Examples are released under the MIT license.</sub>
