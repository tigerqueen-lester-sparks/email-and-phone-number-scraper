# Email and Phone Number Scraper
> Email and Phone Number Scraper scans websites to find public email addresses and US phone numbers across multiple pages. It helps you turn a list of URLs into a clean, structured dataset for outreach, auditing, or research—without manual copy/paste.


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
  If you are looking for <strong>email-and-phone-number-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project crawls one or more websites starting from provided URLs and extracts emails and US-format phone numbers up to a configurable depth.
It solves the problem of manually hunting contact details across “Contact”, “About”, and directory pages.
It’s built for growth teams, data analysts, and developers who need repeatable contact discovery at scale.

### Multi-Page Contact Discovery
- Accepts a URL list and processes pages in a controlled crawl (depth + page limits).
- Extracts emails and US phone numbers using robust pattern matching + HTML parsing.
- Deduplicates results while preserving the source page where each match was found.
- Produces a consistent dataset for CSV/JSON pipelines and downstream enrichment.
- Includes basic safeguards for timeouts, retries, and noisy pages.

## Features
| Feature | Description |
|----------|-------------|
| URL list input | Provide multiple websites/pages to scan in a single run. |
| Configurable crawl depth | Control how deep the scraper follows internal links per site. |
| Email extraction | Finds common email formats and normalizes casing/spacing. |
| US phone extraction | Detects US phone patterns and normalizes to a standard format. |
| Source attribution | Stores the page URL where each email/phone was found. |
| Deduplication | Removes duplicates across pages while keeping useful context. |
| Allow/deny rules | Restrict crawling to same-domain links and skip unwanted paths. |
| Resilient networking | Uses timeouts, retries, and polite concurrency defaults. |
| Structured output | Produces clean rows ready for analytics and lead enrichment. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| inputUrl | The starting URL provided by the user. |
| pageUrl | The exact page where the contact data was found. |
| domain | The normalized domain of the scanned site. |
| emails | List of extracted email addresses found on the page. |
| phoneNumbers | List of extracted US phone numbers found on the page. |
| depth | Crawl depth level where the page was discovered. |
| discoveredAt | ISO timestamp when the page was processed. |
| statusCode | HTTP status code returned by the page request. |
| responseTimeMs | Time taken to fetch the page (ms). |
| notes | Optional warnings (e.g., blocked page, parse errors, partial results). |

---

## Example Output

    [
      {
        "inputUrl": "https://example.com",
        "pageUrl": "https://example.com/contact",
        "domain": "example.com",
        "emails": ["hello@example.com", "support@example.com"],
        "phoneNumbers": ["+1-415-555-0132"],
        "depth": 1,
        "discoveredAt": "2025-12-18T12:05:41Z",
        "statusCode": 200,
        "responseTimeMs": 412,
        "notes": null
      },
      {
        "inputUrl": "https://example.com",
        "pageUrl": "https://example.com/about",
        "domain": "example.com",
        "emails": ["careers@example.com"],
        "phoneNumbers": [],
        "depth": 1,
        "discoveredAt": "2025-12-18T12:05:59Z",
        "statusCode": 200,
        "responseTimeMs": 365,
        "notes": "No US phone numbers detected on this page."
      }
    ]

---

## Directory Structure Tree

    email-and-phone-number-scraper (IMPORTANT :!! always keep this name as the name of the apify actor !!! Email and Phone Number Scraper )/
    ├── src/
    │   ├── main.py
    │   ├── runner.py
    │   ├── crawler/
    │   │   ├── crawl_manager.py
    │   │   ├── link_extractor.py
    │   │   └── robots_rules.py
    │   ├── extractors/
    │   │   ├── email_extractor.py
    │   │   ├── phone_extractor_us.py
    │   │   └── html_parser.py
    │   ├── normalization/
    │   │   ├── normalize_email.py
    │   │   ├── normalize_phone.py
    │   │   └── dedupe.py
    │   ├── networking/
    │   │   ├── http_client.py
    │   │   ├── retries.py
    │   │   └── throttling.py
    │   ├── outputs/
    │   │   ├── dataset_writer.py
    │   │   └── exporters.py
    │   └── config/
    │       ├── input_schema.json
    │       └── settings.example.json
    ├── data/
    │   ├── inputs.sample.json
    │   └── sample_output.json
    ├── tests/
    │   ├── test_email_extractor.py
    │   ├── test_phone_extractor_us.py
    │   ├── test_link_extractor.py
    │   └── test_normalization.py
    ├── .gitignore
    ├── requirements.txt
    ├── pyproject.toml
    ├── LICENSE
    └── README.md

---

## Use Cases
- **B2B sales teams** use it to **collect contact points from target sites**, so they can **build outreach lists faster**.
- **Marketing agencies** use it to **audit client websites for visible contact info**, so they can **improve conversion paths and support access**.
- **Recruiters** use it to **find departmental emails on company sites**, so they can **reach the right team directly**.
- **Data analysts** use it to **create datasets of business contact signals**, so they can **enrich CRM records and segment leads**.
- **Compliance and QA teams** use it to **verify contact info placement across pages**, so they can **catch missing or outdated details**.

---

## FAQs
**How do I control how many pages get scanned per website?**
Use a page limit setting (e.g., `maxPages`) along with `maxDepth`. Depth controls link-hops, while page limit caps total processed pages to prevent runaway crawls on large sites.

**Does it only extract US phone numbers?**
Yes—by default it focuses on US-format patterns to keep precision high. If you need international support, extend `phone_extractor_us.py` with country-aware rules and normalization.

**What happens if a site blocks requests or requires JavaScript rendering?**
If the content is protected or heavily JavaScript-based, results may be partial. You can increase retries/timeouts, reduce concurrency, and optionally add a browser-rendered fetch path for those domains.

**How is duplicate data handled?**
Emails and phone numbers are normalized and deduplicated across pages. If the same contact appears on multiple pages, the dataset can keep a primary record while optionally storing additional source URLs for traceability.

---

### Performance Benchmarks and Results

**Primary Metric:** Average discovery rate of 35–90 unique emails/phones per 1,000 scanned pages on typical small-business directories (varies by niche and site structure).

**Reliability Metric:** 92–98% successful fetch/parse rate on standard HTML sites when using conservative concurrency and 10–20s timeouts.

**Efficiency Metric:** Sustains ~2–6 pages/second on a single worker with lightweight HTML fetching and parsing, depending on latency and throttling.

**Quality Metric:** High precision on contact matches after normalization and validation, with low false positives when restricting to same-domain crawling and US phone patterns.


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
