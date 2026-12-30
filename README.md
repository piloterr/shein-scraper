<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=shein-scraper"><img src="images/banner.png" alt="SHEIN Scraper API by Piloterr – scrape SHEIN data as JSON" width="100%"></a>
</p>

# SHEIN Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=shein-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr SHEIN Scraper API** lets you extract public data from SHEIN as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **SHEIN Product API** — Get one SHEIN US fashion product from its URL or goods ID: price, images, sizes, stock and recent reviews, to monitor listings.
- **SHEIN Search API** — Search the SHEIN US fashion store by keyword or search URL and get products with price, rating and images, to track a catalog.

Use it for price monitoring, assortment tracking, competitor analysis, product research or catalog enrichment.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [SHEIN Product API](#shein-product-api) | `/v2/shein/product` | 100 | Get one SHEIN US fashion product from its URL or goods ID |
| [SHEIN Search API](#shein-search-api) | `/v2/shein/search` | 100 | Search the SHEIN US fashion store by keyword or search URL and get products with price, rating and images, to track a catalog. |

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

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=shein-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## SHEIN Product API

Get one SHEIN US fashion product from its URL or goods ID: price, images, sizes, stock and recent reviews, to monitor listings.

`GET | POST https://api.piloterr.com/v2/shein/product` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | SHEIN product URL or numeric goods ID. |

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
  "price": 39.93,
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
    },
    {
      "date": "2026-09-08 20:54:55",
      "author": "example",
      "rating": 5,
      "content": "Super cute dress with built-in shorts so you're protected from any slips I love the fabric and the flow of the dress super comfy i would …"
    }
  ],
  "sold_by": "Sold by SHEIN",
  "category": "Women Mini Dresses",
  "currency": "USD",
  "goods_id": "564689578",
  "in_stock": true,
  "recent_sales": "600+",
  "review_count": 1001,
  "price_display": "$39.93",
  "promotion_end": "2026-12-30 23:59:59",
  "original_price": 64.22,
  "discount_percent": 38,
  "original_price_display": "$64.22"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `sku` | string | SHEIN SKU number. |
| `spu` | string | Code of the product family. |
| `url` | string | Product page URL on the US store. |
| `name` | string | Product title. |
| `brand` | string | Store or brand name. |
| `image` | string | Main image URL. |
| `price` | number | Current price. |
| `sizes` | string[] | Size labels of the product. |
| `stock` | integer | Stock figure reported by the store. |
| `images` | string[] | All image URLs. |
| `rating` | number | Average review rating out of 5. |
| `reviews[]` | object[] | Up to 3 reviews with rating, content, date and masked author. |
| `reviews[].date` | string |  |
| `reviews[].author` | string |  |
| `reviews[].rating` | integer |  |
| `reviews[].content` | string |  |
| `sold_by` | string | Seller mention of the listing. |
| `category` | string | Category name. |
| `currency` | string | Currency code of the prices. |
| `goods_id` | string | SHEIN goods ID. |
| `in_stock` | boolean | Whether the product can be bought. |
| `recent_sales` | string | Sales over the last 90 days, as a rounded label. |
| `review_count` | integer | Number of reviews. |
| `price_display` | string | Current price as shown, with its symbol. |
| `promotion_end` | string | End time of the running promotion. |

## SHEIN Search API

Search the SHEIN US fashion store by keyword or search URL and get products with price, rating and images, to track a catalog.

`GET | POST https://api.piloterr.com/v2/shein/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Keyword, or a SHEIN search URL containing /pdsearch/. A keyword returns the first page; a URL also reads its page number. |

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
    discount_percent?: number;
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
      "sku": "sz25040298389670875",
      "spu": "z250402983896",
      "url": "https://us.shein.com/MISSGUIDED-One-Shoulder-Drape-Jersey-Maxi-Dress-With-Side-Split-And-Tie-Back-Waist-Cinch-Formal-Evening-Gown-p-46642…",
      "name": "MISSGUIDED One Shoulder Drape Jersey Maxi Dress With Side Split And Tie Back Waist Cinch Formal Evening Gown",
      "image": "https://img.ltwebstatic.com/v4/j/sxfs/2026/05/12/71/1778556796a6564c9982fb01ed5a27e0f1ad130cf9_thumbnail_405x552.jpg",
      "price": 91.75,
      "images": [
        "https://img.ltwebstatic.com/v4/j/sxfs/2026/05/12/71/1778556796a6564c9982fb01ed5a27e0f1ad130cf9_thumbnail_405x552.jpg",
        "https://img.ltwebstatic.com/v4/j/sxfs/2026/05/12/4f/177855679714b93ec438474d30b6047879f3b5ded5_thumbnail_405x552.jpg"
      ],
      "rating": 4.78,
      "category": "Women Long Dresses",
      "currency": "USD",
      "goods_id": "466429896",
      "in_stock": true,
      "review_count": 197,
      "price_display": "$91.75",
      "discount_percent": 0
    },
    {
      "sku": "sz260813164189945072075",
      "spu": "z2607061755397296",
      "url": "https://us.shein.com/Avenya-Halter-Neck-Tie-Back-Open-Back-Sexy-Elegant-Romantic-Ruffle-Mini-Dress-Party-Dinner-Date-Night-Wedding-Guest-…",
      "name": "Avenya Halter Neck Tie Back Open Back Sexy Elegant Romantic Ruffle Mini Dress, Party Dinner Date Night, Wedding Guest Outfit, Birthday Da…",
      "image": "https://img.ltwebstatic.com/v4/j/dps/PS2026122310233/cfcca3acc1eec9197b50e11f06bec70e1f92645ffd6230c554d4efc6b93a7c69_thumbnail_405x552.jpg",
      "price": 64.68,
      "images": [
        "https://img.ltwebstatic.com/v4/j/dps/PS2026122310233/cfcca3acc1eec9197b50e11f06bec70e1f92645ffd6230c554d4efc6b93a7c69_thumbnail_405x552.jpg",
        "https://img.ltwebstatic.com/v4/j/dps/PS2026122310233/a3e39c4b5c3a41eca44e9c664309bae331132501d61a3b055a9b40f271374fc7_thumbnail_405x552.jpg"
      ],
      "rating": 4.27,
      "category": "Women Short Dresses",
      "currency": "USD",
      "goods_id": "559080399",
      "in_stock": true,
      "review_count": 288,
      "price_display": "$64.68",
      "promotion_end": "2026-12-29 09:00:00",
      "original_price": 76.93,
      "discount_percent": 16,
      "original_price_display": "$76.93"
    }
  ],
  "pagination": {
    "next": "https://us.shein.com/pdsearch/dress/?page=2",
    "page": 1,
    "per_page": 19,
    "total_pages": null,
    "total_results": 19242
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Products of the page: goods_id, name, url, sku, category, images, price, currency, rating and review_count. |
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
| `results[].discount_percent` | integer |  |
| `pagination` | object | page, per_page, total_results, total_pages (null) and next, the URL of the following page. |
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
- **One API key, hundreds of sources** — SHEIN plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=shein-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape SHEIN?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/shein/product` **100**, `/v2/shein/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=shein-scraper) for plans.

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
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=shein-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=shein-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=shein-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=shein-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>SHEIN is a trademark of its respective owner. This repository is not affiliated with or endorsed by SHEIN. Examples are released under the MIT license.</sub>
