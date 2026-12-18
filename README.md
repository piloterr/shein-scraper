<p align="center">
  <a href="https://www.piloterr.com"><img src="images/banner.png" alt="SHEIN Scraper API by Piloterr – scrape SHEIN data as JSON" width="100%"></a>
</p>

# SHEIN Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr SHEIN Scraper API** lets you extract public data from SHEIN as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **SHEIN Product API** — Retrieve one SHEIN product, including price, images, sizes, and recent reviews.
- **SHEIN Search API** — List SHEIN products for a keyword or a search URL.

Use it for price monitoring, assortment tracking, competitor analysis, product research or catalog enrichment.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [SHEIN Product API](#shein-product-api) | `/v2/shein/product` | 100 | Retrieve one SHEIN product, including price, images, sizes, and recent reviews. |
| [SHEIN Search API](#shein-search-api) | `/v2/shein/search` | 100 | List SHEIN products for a keyword or a search URL. |

## Table of contents

- [How it works](#how-it-works)
- [SHEIN Product API](#shein-product-api)
- [SHEIN Search API](#shein-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## SHEIN Product API

Retrieve one SHEIN product, including price, images, sizes, and recent reviews.

`GET | POST https://api.piloterr.com/v2/shein/product` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | SHEIN product URL or goods id. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/shein/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://us.shein.com/Aloruh-Women-s-Elegant-Halter-Neck-Tie-Mini-Dress-p-564689578.html",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type SheinProduct = {
  sku?: string;
  spu?: string;
  url?: string;
  name?: string;
  brand?: string;
  image?: string;
  price?: number;
  sizes?: string[];
  stock?: number;
  images?: string[];
  rating?: number;
  reviews?: {
    date?: string;
    author?: string;
    rating?: number;
    content?: string;
  }[];
  sold_by?: string;
  category?: string;
  currency?: string;
  goods_id?: string;
  in_stock?: boolean;
  recent_sales?: string;
  review_count?: number;
  price_display?: string;
  promotion_end?: string;
  original_price?: number;
  discount_percent?: number;
  original_price_display?: string;
};

const params = new URLSearchParams({
  "query": "https://us.shein.com/Aloruh-Women-s-Elegant-Halter-Neck-Tie-Mini-Dress-p-564689578.html",
});

const response = await fetch(`https://api.piloterr.com/v2/shein/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as SheinProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/shein/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://us.shein.com/Aloruh-Women-s-Elegant-Halter-Neck-Tie-Mini-Dress-p-564689578.html"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "sku": "sz25042590866475511",
  "spu": "z250425908664",
  "url": "https://us.shein.com/Aloruh-Women-s-Elegant-Halter-Neck-Tie-Mini-Dress-p-564689578.html",
  "name": "Aloruh Women's Elegant Halter Neck Tie Mini Dress",
  "brand": "Aloruh",
  "image": "https://img.ltwebstatic.com/v4/j/dps/PS2026090320862/914b31c2b54be30c09b811e95b061c408ce64ea6f449c119c7619e302db77e35_thumbnail_405x552.jpg",
  "price": 72.49,
  "sizes": [
    "XS",
    "S"
  ],
  "stock": 20,
  "images": [
    "https://img.ltwebstatic.com/v4/j/dps/PS2026090320862/914b31c2b54be30c09b811e95b061c408ce64ea6f449c119c7619e302db77e35_thumbnail_405x552.jpg",
    "https://img.ltwebstatic.com/v4/j/dps/PS2026090320862/65793a5c7964edd5f09b675ccea2da6392aab88019ed7697fddf0028ae2c5fa9_thumbnail_405x552.jpg"
  ],
  "rating": 4.68,
  "reviews": [
    {
      "date": "2026-08-21 08:59:08",
      "author": "example",
      "rating": 5,
      "content": "Wore it for my bday and got a bunch of compliments! True to size and very comfortable! Looks great in pictures 😊 definitely going to look…"
    }
  ],
  "sold_by": "Sold by SHEIN",
  "category": "Women Mini Dresses",
  "currency": "USD",
  "goods_id": "564689578",
  "in_stock": true,
  "recent_sales": "10k+",
  "review_count": 1001,
  "price_display": "$72.49",
  "promotion_end": "2026-12-27 23:59:59",
  "original_price": 115.14,
  "discount_percent": 37,
  "original_price_display": "$115.14"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `sku` | string |  |
| `spu` | string |  |
| `url` | string |  |
| `name` | string |  |
| `brand` | string |  |
| `image` | string |  |
| `price` | number |  |
| `sizes` | string[] |  |
| `stock` | integer |  |
| `images` | string[] |  |
| `rating` | number |  |
| `reviews[]` | object[] |  |
| `reviews[].date` | string |  |
| `reviews[].author` | string |  |
| `reviews[].rating` | integer |  |
| `reviews[].content` | string |  |
| `sold_by` | string |  |
| `category` | string |  |
| `currency` | string |  |
| `goods_id` | string |  |
| `in_stock` | boolean |  |
| `recent_sales` | string |  |
| `review_count` | integer |  |
| `price_display` | string |  |
| `promotion_end` | string |  |

## SHEIN Search API

List SHEIN products for a keyword or a search URL.

`GET | POST https://api.piloterr.com/v2/shein/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Keyword or a SHEIN search URL. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/shein/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "dress",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type SheinSearch = {
  results?: {
    sku?: string;
    spu?: string;
    url?: string;
    name?: string;
    image?: string;
    price?: number;
    images?: string[];
    rating?: number;
    category?: string;
    currency?: string;
    goods_id?: string;
    in_stock?: boolean;
    review_count?: number;
    price_display?: string;
    original_price?: number;
    discount_percent?: number;
    original_price_display?: string;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: unknown;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "dress",
});

const response = await fetch(`https://api.piloterr.com/v2/shein/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as SheinSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/shein/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "dress"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "sku": "sz260112133381631238678",
      "spu": "z2601121333816312",
      "url": "https://us.shein.com/Aloruh-Women-s-One-Shoulder-Asymmetrical-Design-Ruched-Mini-Dress-p-558797405.html",
      "name": "Aloruh Women's One Shoulder Asymmetrical Design Ruched Mini Dress",
      "image": "https://img.ltwebstatic.com/v4/j/smartflow/2026/08/17/ca/178697483712b2271a145a33c6d2cc8f85b552c738_thumbnail_405x552.jpg",
      "price": 45.34,
      "images": [
        "https://img.ltwebstatic.com/v4/j/smartflow/2026/08/17/ca/178697483712b2271a145a33c6d2cc8f85b552c738_thumbnail_405x552.jpg",
        "https://img.ltwebstatic.com/v4/j/smartflow/2026/08/17/81/1786974837ca6659b9b40d39c49b87f0a358a74177_thumbnail_405x552.jpg"
      ],
      "rating": 4.65,
      "category": "Women Mini Dresses",
      "currency": "USD",
      "goods_id": "558797405",
      "in_stock": true,
      "review_count": 1001,
      "price_display": "$45.34",
      "original_price": 50.96,
      "discount_percent": 11,
      "original_price_display": "$50.96"
    }
  ],
  "pagination": {
    "next": "https://us.shein.com/pdsearch/dress/?page=2",
    "page": 1,
    "per_page": 15,
    "total_pages": null,
    "total_results": 22088
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] |  |
| `results[].sku` | string |  |
| `results[].spu` | string |  |
| `results[].url` | string |  |
| `results[].name` | string |  |
| `results[].image` | string |  |
| `results[].price` | number |  |
| `results[].images` | string[] |  |
| `results[].rating` | number |  |
| `results[].category` | string |  |
| `results[].currency` | string |  |
| `results[].goods_id` | string |  |
| `results[].in_stock` | boolean |  |
| `results[].review_count` | integer |  |
| `results[].price_display` | string |  |
| `results[].original_price` | number |  |
| `results[].discount_percent` | integer |  |
| `results[].original_price_display` | string |  |
| `pagination` | object |  |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | null |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Product | Search |
|---|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`product`](examples/php/product.php) | [`search`](examples/php/search.php) |
| C# | [`product`](examples/csharp/Product.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`product`](examples/go/product.go) | [`search`](examples/go/search.go) |
| Java | [`product`](examples/java/ProductExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Price monitoring** — Track prices, promotions and availability over time to react to competitors.
- **Assortment & catalog tracking** — Follow new products, delisted items and category changes.
- **Competitor analysis** — Benchmark ranges, brands and positioning across retailers.
- **Product research** — Spot best-sellers and trends from search results.
- **Catalog enrichment** — Pull titles, images and attributes into your PIM or marketplace listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — SHEIN plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape SHEIN?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/shein/product` **100**, `/v2/shein/search` **100**. See the [Piloterr website](https://www.piloterr.com) for plans.

### What data does the SHEIN API return?

Each endpoint returns structured JSON: **SHEIN Product** — `sku`, `spu`, `url`, `name`, `brand`, `image`; **SHEIN Search** — `results[]`, `results[].sku`, `results[].spu`, `results[].url`, `results[].name`, `results[].image`.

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

- [About You Scraper API](https://github.com/piloterr/aboutyou-scraper)
- [Action Scraper API](https://github.com/piloterr/action-scraper)
- [Adidas Scraper API](https://github.com/piloterr/adidas-scraper)
- [Aeromotors Scraper API](https://github.com/piloterr/aeromotors-scraper)
- [Aldi Scraper API](https://github.com/piloterr/aldi-scraper)
- [Alibaba Scraper API](https://github.com/piloterr/alibaba-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library).
- 🔑 [Get your API key](https://app.piloterr.com).

---

<p align="center">
  <a href="https://www.piloterr.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>SHEIN is a trademark of its respective owner. This repository is not affiliated with or endorsed by SHEIN. Examples are released under the MIT license.</sub>
