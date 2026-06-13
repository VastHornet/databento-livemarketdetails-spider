[Databento Livemarketdetails Spider](https://apify.com/getdataforme/databento-livemarketdetails-spider?fpr=data)

## Description

This Apify Actor efficiently scrapes live market data from Databento catalog pages, delivering real-time financial insights in structured JSON. Ideal for market research, trading strategies, and analysis, with customizable URLs, high reliability, and easy integration into workflows.

---

# Databento Livemarketdetails Spider

## Introduction

The Databento Livemarketdetails Spider is a powerful Apify Actor designed to scrape and extract live market data from Databento's catalog pages. It efficiently gathers real-time details on various financial instruments, enabling users to access up-to-date market information for analysis and decision-making. This tool streamlines data collection from Databento, providing structured outputs that can be easily integrated into workflows for market research, trading strategies, and more.

## Features

- **Efficient Data Extraction**: Quickly scrapes live market details from specified Databento URLs, handling multiple endpoints in a single run.
- **Structured Output**: Delivers clean, JSON-formatted data with source URLs, extracted data arrays, and run metadata for easy parsing.
- **Customizable Inputs**: Supports a list of URLs for flexible targeting of specific market data pages.
- **Reliable Performance**: Built on Apify's robust infrastructure, ensuring high uptime and error resilience.
- **Real-Time Insights**: Focuses on live data, ideal for applications requiring current market conditions.
- **Scalable and Secure**: Handles large-scale extractions while adhering to ethical scraping practices.
- **Easy Integration**: Outputs are compatible with various formats like JSON, CSV, and Excel for seamless data processing.

## Input Parameters

| Parameter | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| Urls | array | No | A list of URLs to scrape for live market details from Databento. Each URL should point to a valid Databento catalog page. | ["[https://databento.com/catalog/cme/GLBX.MDP3](https://databento.com/catalog/cme/GLBX.MDP3)"] |

## Example Usage

### Input Configuration

```
{
  "Urls": [
    "https://databento.com/catalog/cme/GLBX.MDP3"
  ]
}
```

### Output Example

```
[
  {
    "source_url": "https://databento.com/assets/index-B5liMffh.js",
    "data": {
      "ICE_LIVE_DATA": [],
      "XEUR.EOBI": [],
      "XCBF.PITCH": []
    },
    "actor_id": "k4ef8lnitCcc16aaJ",
    "run_id": "35rkg8THxshpzkqdP"
  }
]
```

## Use Cases

- **Market Research and Analysis**: Gather live data on commodities, equities, or derivatives to inform investment strategies.
- **Competitive Intelligence**: Monitor pricing and market movements from Databento to stay ahead of competitors.
- **Price Monitoring**: Track real-time prices for automated alerts or dashboards.
- **Content Aggregation**: Collect and aggregate market data for news articles or reports.
- **Academic Research**: Access structured financial data for studies on market trends.
- **Business Automation**: Integrate with trading bots or analytics tools for automated decision-making.

## Installation and Usage

1. Search for "Databento Livemarketdetails Spider" in the Apify Store
2. Click "Try for free" or "Run"
3. Configure input parameters
4. Click "Start" to begin extraction
5. Monitor progress in the log
6. Export results in your preferred format (JSON, CSV, Excel)

## Output Format

The Actor outputs an array of JSON objects, each representing data extracted from a source URL. Key fields include:

- `source_url`: The URL from which the data was scraped.
- `data`: An object containing arrays of live market data, such as "ICE_LIVE_DATA", "XEUR.EOBI", and "XCBF.PITCH" (these may vary based on the page).
- `actor_id`: The unique identifier of the Actor run.
- `run_id`: The specific run identifier for tracking.

This structure ensures easy access to extracted details, with arrays potentially containing nested objects for detailed market information.

## Support

For custom/simplified outputs or bug reports, please contact:

- Email: [support@getdataforme.com](mailto:support@getdataforme.com)
- Subject line: "custom support"
- Contact form: [https://getdataforme.com/contact/](https://getdataforme.com/contact/)

We're here to help you get the most out of this Actor!

---