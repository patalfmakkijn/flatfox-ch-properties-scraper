# FlatFox.ch Properties Scraper
> A high-performance tool for extracting detailed real estate listings from FlatFox.ch, including prices, images, amenities, and property specifications. This scraper helps automate property research, market monitoring, and rental or sales analysis with accurate and structured data.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>flatfox-ch-properties-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
FlatFox.ch Properties Scraper collects structured real estate listing data from FlatFox.ch and outputs it in multiple formats. It solves the challenge of gathering consistent, detailed housing data across Switzerland, making it ideal for analysts, investors, or rental seekers.

### Why This Scraper Is Essential
- Retrieves structured property listing data with prices, amenities, and geolocation.
- Enables fast market comparisons across Swiss cities and neighborhoods.
- Supports exporting data in JSON, CSV, Excel, HTML, or XML.
- Ideal for trend monitoring, real estate research, and automated data collection.
- Processes up to 400 listings per query with speed and reliability.

## Features
| Feature | Description |
|--------|-------------|
| High-performance scraping | Quickly extracts property listings without requiring proxies or login. |
| Multi-format export | Download final output in JSON, CSV, Excel, HTML, or XML formats. |
| Rich property details | Collects pricing, images, property type, rooms, size, address, agency info, and more. |
| Search parameter filtering | Filter by location, rooms, offer type, and other parameters. |
| Supports batch URLs | Add multiple search URLs for broader data coverage. |
| Reliable scrolling simulation | Captures listings as FlatFox.ch loads more results dynamically. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| id | Unique listing identifier. |
| offer_type | Indicates SALE or RENT. |
| status | Whether the listing is active or archived. |
| category | Property type such as apartment, house, room, etc. |
| dateCreated | Listing’s creation timestamp. |
| image | Primary image URL of the property. |
| priceUnit | Indicates price type (sell/rent). |
| rentNet | Net rent value for rental listings. |
| rentGross | Gross rent value for rental listings. |
| url | Direct property page URL. |
| title | Title of the listing containing price and basic info. |
| description | Listing description text. |
| street | Street address if available. |
| city | City or town where the property is located. |
| zipcode | Postal code of the listing. |
| latitude | Latitude coordinates. |
| longitude | Longitude coordinates. |
| surfaceLiving | Size of the living area in m². |
| floor | Property’s floor number. |
| isFurnished | Indicates if the property is furnished. |
| isTemporary | Indicates if the property is temporary/accommodation-type. |
| yearBuilt | Construction year of the property. |
| yearRenovated | Most recent renovation year. |
| agencyName | Listing agency or property manager. |

---

## Example Output


    {
      "id": 1303263,
      "offer_type": "SALE",
      "status": "act",
      "category": "APARTMENT",
      "dateCreated": "2024-08-27T05:02:09.537315+02:00",
      "image": "https://flatfox.ch/thumb/ff/2024/08/q4ieb0wdbcwtfdvz9tfcjwtw9jz4a24gqbcitmuga9kre061t1.jpg",
      "priceUnit": "sell",
      "rentNet": null,
      "rentGross": null,
      "url": "https://flatfox.ch/en/flat/1219-le-lignon/1303263/",
      "title": "1219 Le Lignon - CHF 1’090’000",
      "description": "Ce spacieux appartement, situé au 16ème étage, ...",
      "street": null,
      "city": "Le Lignon",
      "zipcode": 1219,
      "latitude": 46.20406244385692,
      "longitude": 6.095970827774912,
      "surfaceLiving": 148,
      "floor": 16,
      "isFurnished": false,
      "isTemporary": false,
      "yearBuilt": 1975,
      "yearRenovated": null,
      "agencyName": "Union Suisse des Propriétaires Fonciers"
    }

---

## Directory Structure Tree


    FlatFox.ch Properties Scraper/
    ├── src/
    │   ├── runner.py
    │   ├── extractors/
    │   │   ├── flatfox_parser.py
    │   │   └── helpers.py
    │   ├── outputs/
    │   │   └── exporters.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── inputs.sample.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---

## Use Cases
- **Real estate analysts** use it to collect structured Swiss housing data, enabling accurate neighborhood-level pricing analysis.
- **Investors** use it to monitor property availability and evaluate investment opportunities across multiple cities.
- **Rental agencies** automate listing collection to compare competing rental units and adjust pricing strategy.
- **Market researchers** track long-term real estate trends using recurring scheduled scrapes.
- **Data scientists** integrate property datasets into models for prediction, clustering, or valuation studies.

---

## FAQs

**1. Does this scraper require proxies?**
No, FlatFox.ch allows stable scraping without proxies for normal usage. However, using proxies for large-scale operations may improve reliability.

**2. How many listings can be scraped per search?**
FlatFox.ch restricts search results to 400 listings. To gather more data, run multiple queries with varying filters.

**3. What input format does the scraper accept?**
You can provide URLs directly or structured parameters such as location, type, minRooms, and maxItems in JSON format.

**4. Can I download the results in Excel or CSV?**
Yes, the scraper supports multiple export formats, including JSON, Excel, CSV, XML, and HTML.

---

### Performance Benchmarks and Results

**Primary Metric:**
Processes up to 400 listings per query in under a few seconds, depending on network conditions.

**Reliability Metric:**
Consistently maintains a high success rate in fetching complete listings across various Swiss regions.

**Efficiency Metric:**
Optimized to minimize resource usage, handling large search pages with smooth scrolling simulation.

**Quality Metric:**
Delivers highly structured, complete datasets with rich property metadata suitable for analytics or reporting.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
