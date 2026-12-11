# Adidas Scraper API

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=adidas-scraper&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=adidas-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=adidas-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=adidas-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

Oxylabs’ [Adidas Scraper](https://oxylabs.io/products/web-api/scrape/ecommerce/adidas?utm_source=github&utm_medium=referral&utm_content=adidas-scraper&groupid=877) is a dedicated endpoint for collecting public Adidas data, so you do not have to build and maintain the fetching layer yourself. New projects reach it through [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=adidas-scraper&groupid=877); this guide explains how the Adidas Scraper works and provides code examples you can run.

- [What is the Adidas Scraper?](#what-is-the-adidas-scraper)
- [How it works](#how-it-works)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is the Adidas Scraper?

Adidas sells direct through a storefront per country, and the same shoe is a different record in
each: its own price, its own currency, its own sizes in local sizing, and sometimes its own
release date. The product code stays recognisable across markets, which makes it the sensible key
to join on.

The part that makes Adidas awkward to monitor is release behaviour. Limited drops appear and sell
out within minutes, size availability changes continuously rather than at restock, and a listing
can exist well before it is purchasable. If you are tracking drops, collection frequency matters
more than it does on an ordinary catalogue, and you should record size-level availability rather
than a single in-stock flag.

> **About this guide:** Web Scraper API is currently available to existing customers only — the documentation now lists it as *Web Scraper API (Classic)*. It is kept for customers who already use Web Scraper API. If you are new to Oxylabs, use [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=adidas-scraper&groupid=877) and the [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=adidas-scraper&groupid=877) instead.

## How it works

You can get Adidas results by providing your own URLs to our service. We can return the HTML for any Adidas page you like.

### Python code example

The example below illustrates how you can get HTML of Adidas page.

```python
import requests
from pprint import pprint

# Structure payload.
payload = {
    'source': 'universal',
    'url': 'https://www.adidas.com/us/under_100-shoes'
}

# Get response.
response = requests.request(
    'POST',
    'https://realtime.oxylabs.io/v1/queries',
    auth=('user', 'pass1'),
    json=payload,
)

# Instead of response with job status and results url, this will return the
# JSON response with the result.
pprint(response.json())
```
Find code examples for other programming languages [**here**](https://github.com/oxylabs/adidas-scraper/tree/main/code%20examples)

### Output Example
```json
{
  "results": [
    {
      "content": "<!DOCTYPE html><html lang=\"en\" class=\"theme-adidas\" prefix=\"og: http://ogp.me/ns# fb: http://ogp.me/ ... </html>",
      "created_at": "2023-12-18 10:26:29",
      "updated_at": "2023-12-18 10:26:32",
      "page": 1,
      "url": "https://www.adidas.com/us/under_100-shoes",
      "job_id": "7142460105970199553",
      "status_code": 200
    }
  ]
}
```
With our Adidas Scraper, you can conveniently pull public data from any Adidas web page. Gather the necessary product details, such as sports apparel pricing, customer feedback, or athletic footwear descriptions, to examine the marketplace and maintain a competitive edge. If you need help, reach out to our support team through live chat or send us an email at support@oxylabs.io.

## Practical use cases

| Use case | What you collect |
| --- | --- |
| Regional price comparison | The same product code across country storefronts, each in its own currency |
| Size availability tracking | Which sizes are in stock over time, which is where sell-through actually shows |
| Release monitoring | Limited drops from listing through to sell-out |
| Assortment research | Which models and colourways are carried in a market across a season |
| Markdown analysis | When a product moves to outlet pricing, and how far it falls |
| Product detail collection | Materials, technology names and descriptions, for catalogue enrichment |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=adidas-scraper&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Which Adidas storefronts can I collect?

Adidas runs a site per country, each with its own catalogue, currency and local sizing. Request the storefront you want and geo-target the request to match it.

### How do I compare a product across markets?

Join on the product code, which stays recognisable between storefronts, rather than on the product name, which is localised.

### How do I track sizes?

Collect availability per size rather than one flag for the listing. On footwear especially, the listing stays live long after the common sizes have gone.

### Does it render JavaScript?

Yes. Product and size availability load client-side, so request a rendered page. The example below handles that through the Universal source.

### Is scraping Adidas legal?

Collecting publicly available information is generally permitted, but it depends on your jurisdiction, the data and your use of it. Check the site's terms and take your own legal advice.

## Learn more

- [Adidas Scraper API](https://oxylabs.io/products/web-api/scrape/ecommerce/adidas?utm_source=github&utm_medium=referral&utm_content=adidas-scraper&groupid=877) — the product page for this target
- [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=adidas-scraper&groupid=877) — parameters, sources and response formats
- [E-commerce scraping targets](https://oxylabs.io/products/web-api/scrape/ecommerce?utm_source=github&utm_medium=referral&utm_content=adidas-scraper&groupid=877) — other marketplaces and retailers
- [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=adidas-scraper&groupid=877) — usage, credentials and live chat

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=adidas-scraper&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
