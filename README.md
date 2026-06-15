[Ebay Parser Spider](https://apify.com/getdataforme/ebay-parser-spider?fpr=data)

## Introduction

The Ebay Parser Spider is a powerful Apify Actor designed to extract detailed product information from eBay listings. It efficiently scrapes data such as product names, prices, images, and availability from specified URLs, enabling users to gather comprehensive e-commerce insights. This tool is ideal for businesses, researchers, and developers seeking reliable, structured data from eBay without manual effort.

## Features

- **Comprehensive Data Extraction**: Captures key product details including name, brand, price, images, condition, and availability from eBay listings.
- **Flexible URL Input**: Accepts multiple eBay URLs for batch processing, supporting both individual product pages and search results.
- **High-Quality Output**: Delivers clean, structured JSON data with consistent formatting, ensuring easy integration into databases or analytics tools.
- **Fast and Scalable**: Built on Apify's robust infrastructure for quick scraping, handling large volumes of data efficiently.
- **Error-Resilient**: Includes built-in handling for common issues like rate limits and page changes, minimizing failed runs.
- **Schema.org Compliance**: Outputs data aligned with standard schemas for better compatibility with web standards.
- **Real-Time Crawling**: Provides up-to-date information with timestamps, perfect for monitoring price fluctuations or stock levels.

## Input Parameters

| Parameter | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| Urls | array | Yes | An array of eBay URLs to scrape. Each URL must start with http or https and point to valid eBay product or search pages. Minimum 1 URL required. | ["[https://www.ebay.com/itm/373391761425](https://www.ebay.com/itm/373391761425)", "[https://www.ebay.com/sch/i.html?_nkw=necklace](https://www.ebay.com/sch/i.html?_nkw=necklace)"] |

## Example Usage

### Input JSON

```
{
  "Urls": [
    "https://www.ebay.com/itm/373391761425"
  ]
}
```

### Output JSON

```
[
  {
    "model": null,
    "brand": "trendsmaxcom",
    "name": "Stainless Steel Cuban Curb Chain Silver 16\"-30\" Men Choker Necklace 3/5/7/9/11mm",
    "url": "https://www.ebay.com/itm/373391761425",
    "image": [
      "https://i.ebayimg.com/images/g/yzYAAOSwibJfNngl/s-l1600.jpg",
      "https://i.ebayimg.com/images/g/RdoAAOSwcTNdjdcu/s-l1600.jpg",
      "https://i.ebayimg.com/images/g/3AoAAOSwM0tdjdUJ/s-l1600.jpg",
      "https://i.ebayimg.com/images/g/RW4AAOSwSl1gjKHw/s-l1600.jpg",
      "https://i.ebayimg.com/images/g/JbIAAOSwR1Fdjdct/s-l1600.jpg"
    ],
    "itemCondition": "https://schema.org/NewCondition",
    "availability": "https://schema.org/InStock",
    "priceCurrency": "USD",
    "price": "5.99",
    "shippingRate": "0.0",
    "crawled_date": "01-29-2026",
    "source": "eBay",
    "feedback_url": "https://www.ebay.com/fdbk/mweb_profile?username=trendsmaxcom&entries_per_page=25&page_id_item=1&item_id=373391761425&page_type=CARDS_ITEM&sort_item=RELEVANCEV2&filter_image_item=false&filter_automated_feedback_item=true&filter_topic_item=",
    "actor_id": "wCnMxg6Zu4aZRETcL",
    "run_id": "6kc9u1lcXpyYpowO7"
  }
]
```

## Use Cases

- **Market Research**: Analyze product trends, pricing strategies, and competitor offerings on eBay to inform business decisions.
- **Price Monitoring**: Track price changes and availability for specific items to optimize purchasing or selling strategies.
- **Competitive Intelligence**: Gather data on similar products to benchmark against your own listings or identify market gaps.
- **Content Aggregation**: Build databases of eBay products for content creation, such as comparison articles or affiliate marketing.
- **Academic Research**: Collect data for studies on e-commerce behavior, consumer preferences, or economic analysis.
- **Business Automation**: Integrate scraped data into workflows for inventory management, automated reporting, or e-commerce platforms.

## Installation and Usage

1. Search for "Ebay Parser Spider" in the Apify Store.
2. Click "Try for free" or "Run".
3. Configure input parameters by providing the list of eBay URLs.
4. Click "Start" to begin extraction.
5. Monitor progress in the log for real-time updates.
6. Export results in your preferred format (JSON, CSV, Excel).

## Output Format

The Actor outputs an array of JSON objects, each representing a scraped eBay product. Key fields include:

- `name`: Product title.
- `brand`: Seller or brand name.
- `price`: Current price in the specified currency.
- `image`: Array of image URLs.
- `availability`: Stock status using Schema.org standards.
- `crawled_date`: Date of scraping.
- Additional metadata like `url`, `feedback_url`, and unique IDs for traceability.

Data is structured for easy parsing and integration.

## Support

For custom/simplified outputs or bug reports, please contact:

- Email: [support@getdataforme.com](mailto:support@getdataforme.com)
- Subject line: "custom support"
- Contact form: [https://getdataforme.com/contact/](https://getdataforme.com/contact/)

We're here to help you get the most out of this Actor!