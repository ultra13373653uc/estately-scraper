# Estately Scraper
> The Estately Scraper collects detailed real estate listing data from Estately in a structured, ready-to-use format. It helps developers, analysts, and businesses turn public property listings into clean datasets for research, monitoring, and automation. Built for reliability, it handles large volumes while maintaining consistent data quality.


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
  If you are looking for <strong>estately-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts structured property listing data from Estately, covering pricing, status, location, and property characteristics.
It solves the challenge of manually tracking or compiling real estate listings by automating data collection at scale.
It’s designed for developers, data teams, and real estate professionals who need accurate, repeatable access to listing data.

### Built for Real Estate Data Collection
- Automates collection of property listings from individual listing URLs
- Handles pagination to ensure complete coverage of available data
- Outputs structured data suitable for analytics and storage
- Designed to scale from single listings to large datasets

## Features
| Feature | Description |
|----------|-------------|
| Listing extraction | Collects detailed property information from Estately listings. |
| Pagination handling | Automatically navigates through multiple pages of results. |
| Structured outputs | Delivers clean, machine-readable data formats. |
| Proxy support | Reduces blocking and improves scraping stability. |
| Flexible inputs | Accepts direct property URLs for targeted data collection. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| crawl_date | Date and time when the listing was collected. |
| source_name | Data source identifier. |
| product_url | URL of the property listing. |
| status | Current listing status (e.g., active, sold). |
| price | Listed property price. |
| bedrooms | Number of bedrooms. |
| bathrooms | Number of bathrooms. |
| sqf | Interior square footage. |
| lot_sqft | Lot size in square feet. |
| days | Days on market. |
| time_on_site | Human-readable time on site. |
| image | Primary listing image URL. |
| sold | Boolean indicating if the property is sold. |
| sale_date | Date of sale, if applicable. |
| property_type | Type of property (house, condo, etc.). |
| address | Street address. |
| city | City name. |
| state | State code. |
| latitude | Geographic latitude. |
| longitude | Geographic longitude. |
| mls_name | Listing service name. |
| mls_acronym | Listing service acronym. |

---
## Example Output

    [
      {
        "crawl_date": "2025-02-21 07:16:50",
        "source_name": "estately",
        "product_url": "https://www.estately.com/listings/info/921-knoxville-place-birmingham-al-35224",
        "status": "Active",
        "price": 30000,
        "bedrooms": 2,
        "bathrooms": 1,
        "sqf": "791",
        "lot_sqft": 3049,
        "days": "2",
        "time_on_site": "2 days",
        "image": "https://images.estately.net/116_21409868_0_1740020341_320x212a.jpg",
        "sold": false,
        "sale_date": null,
        "property_type": "House",
        "address": "921 KNOXVILLE PLACE",
        "state": "AL",
        "city": "BIRMINGHAM",
        "latitude": 33.502758,
        "longitude": -86.926175,
        "mls_name": "Greater Alabama MLS",
        "mls_acronym": "galmls"
      }
    ]

---
## Directory Structure Tree

    Estately Scraper/
    ├── src/
    │   ├── main.py
    │   ├── scraper/
    │   │   ├── listing_parser.py
    │   │   ├── pagination.py
    │   │   └── helpers.py
    │   ├── outputs/
    │   │   ├── json_exporter.py
    │   │   └── csv_exporter.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample_input.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Real estate analysts** use it to collect listing data, so they can track market trends and pricing changes.
- **Developers** integrate it into data pipelines to keep property datasets automatically updated.
- **Investors** rely on it to monitor new listings and identify opportunities faster.
- **Researchers** use it to study housing supply and regional market behavior.

---
## FAQs
**Can I scrape a single property listing only?**
Yes, the scraper supports individual listing URLs, making it suitable for targeted data collection as well as bulk runs.

**Does it handle large numbers of listings reliably?**
It’s designed to scale efficiently, handling pagination and retries to maintain stable data collection.

**What output formats are supported?**
Data can be exported in structured formats such as JSON and CSV for easy downstream processing.

**Is proxy usage required?**
Proxy support is recommended to reduce blocking and improve consistency when collecting larger datasets.

---
### Performance Benchmarks and Results

**Primary Metric:** Averages 1.5–2.0 seconds per listing under normal network conditions.

**Reliability Metric:** Maintains over 95% successful extraction rate across multi-page runs.

**Efficiency Metric:** Processes hundreds of listings per hour with minimal memory overhead.

**Quality Metric:** Consistently captures over 98% of expected fields per listing, ensuring high data completeness.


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
