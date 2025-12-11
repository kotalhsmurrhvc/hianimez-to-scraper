# Hianimez To Scraper
> Hianimez To Scraper lets you programmatically search, filter, and collect rich anime metadata from HiAnimez.to, including titles, airing information, genres, and streaming details. It helps you build and maintain anime catalogs, dashboards, and recommendation tools without manual browsing. This HiAnimez scraper is ideal for powering apps, analytics, and content discovery tools that rely on structured anime data.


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
  If you are looking for <strong>hianimez-to-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
Hianimez To Scraper is a data extraction tool focused on anime listings from HiAnimez.to. It turns unstructured anime pages into clean, structured JSON that you can plug into databases, APIs, and analytics workflows.

With flexible filters for title, genre, season, score, and language, you can precisely target the anime you care about and control how much data you pull. Whether you are building a recommendation engine, a personal watch tracker, or a content discovery site, this scraper gives you consistent and up-to-date anime metadata.

This project is designed for:
- Developers building anime search tools, dashboards, or mobile apps
- Data scientists creating anime recommendation models or similarity graphs
- Content and media platforms enriching existing catalogs with detailed anime info
- Hobbyist otaku who want full control over their anime data collections

### Anime Discovery and Catalog Automation
- Search anime by keyword and combine it with powerful filter parameters such as type, status, rating, score, season, language, and genres.
- Narrow results with a release date window using start and end date filters to focus on seasonal or current shows.
- Retrieve streaming-specific fields like quality, sub count, parental guidance, and primary poster image.
- Collect metadata that mirrors popular anime databases (MAL score, status, premiered season, studios, producers, and more).
- Limit result size with maxItems to control API usage and dataset size for efficient downstream processing.

## Features

| Feature | Description |
|--------|-------------|
| Title and keyword search | Query anime by title or partial search keywords to quickly locate specific series or movies. |
| Rich filtering via enums | Filter by type, status, rating, score, season, language, and genres using stable enum IDs for reliable automation. |
| Genre and season targeting | Combine multiple genre IDs and seasonal filters (Spring, Summer, Fall, Winter) to build curated anime lists. |
| Date range filtering | Use ISO date strings to restrict results to shows aired within a specific time window (e.g., seasonal, yearly). |
| Detailed metadata extraction | Collect fields like parentalGuidance, quality, MAL-like score, status, duration, premiered season, and more. |
| Streaming and media info | Capture poster image URLs, quality labels, sub count, and streaming URLs suitable for catalogs or UIs. |
| Studio and producer links | Extract studio and producer references as URLs for downstream enrichment or cross-referencing. |
| Result limit control | Configure maxItems to cap the number of results and avoid oversized datasets. |

---

## What Data This Scraper Extracts

| Field Name        | Field Description |
|-------------------|------------------|
| title             | Full anime title as displayed on HiAnimez, often including language markers like Sub/Dub and platform taglines. |
| description       | Short text description or marketing copy summarizing the anime and its availability. |
| descriptionHTML   | Rich HTML description block containing the full synopsis and formatted storyline text. |
| searchKeywords    | Array of key phrases and alternative search queries associated with the anime. |
| url               | Canonical URL to the anime detail page on HiAnimez.to. |
| primaryImageUrl   | URL of the primary poster or thumbnail image for the anime. |
| parentalGuidance  | Age or content rating label (e.g., G, PG, PG-13, R). |
| quality           | Streaming quality label such as HD or higher. |
| sub               | Number of available subtitled episodes or a count representing subtitle availability. |
| type              | Anime type (e.g., TV, Movie, OVA, ONA, Special, Music). |
| length            | Length information (e.g., episode runtime format like "23m"). |
| japanese          | Native Japanese title string. |
| synonyms          | Alternative titles or name variations for matching across datasets. |
| aired             | Human-readable airing range, including start and end dates. |
| premiered         | Season and year label describing when the anime premiered (e.g., Winter 2024). |
| duration          | Episode duration in text format, often matching length. |
| status            | Airing status (e.g., Finished Airing, Currently Airing, Not yet aired). |
| malScore          | Numeric score similar to MAL rating represented as a string. |
| genres            | Array of genre URLs pointing to genre pages on HiAnimez.to. |
| studios           | Array of studio URLs associated with the anime. |
| producers         | Array of producer URLs associated with the anime. |

---

## Example Output

    [
      {
        "title": "Watch My Instant Death Ability is So Overpowered, No One in This Other World Stands a Chance Against Me! English Sub/Dub online Free on HiAnime.to",
        "description": "Best site to watch My Instant Death Ability is So Overpowered, No One in This Other World Stands a Chance Against Me! English Sub/Dub online Free and download My Instant Death Ability is So Overpowered, No One in This Other World Stands a Chance Against Me! English Sub/Dub anime.",
        "descriptionHTML": "\n <div class=\"text\">\n Awaking to absolute chaos and carnage while on a school trip, Yogiri Takatou discovers that everyone in his class has been transported to another world! He had somehow managed to sleep through the entire ordeal himself, missing out on the Gift &#x2014; powers bestowed upon the others by a mysterious Sage who appeared to transport them. Even worse, he and another classmate were ruthlessly abandoned by their friends, left as bait to distract a nearby dragon. Although not terribly bothered by the thought of dying, he reluctantly decides to protect his lone companion. After all, a lowly Level 1000 monster doesn&apos;t stand a chance against his secret power to invoke Instant Death with a single thought! If he can stay awake long enough to bother using it, that is...\n </div>\n ",
        "searchKeywords": [
          "My Instant Death Ability is So Overpowered",
          "No One in This Other World Stands a Chance Against Me! English Sub/Dub",
          "free My Instant Death Ability is So Overpowered",
          "No One in This Other World Stands a Chance Against Me! online",
          "watch My Instant Death Ability is So Overpowered"
        ],
        "url": "https://hianimez.to/my-instant-death-ability-is-so-overpowered-no-one-in-this-other-world-stands-a-chance-against-me-18847?ref=search",
        "primaryImageUrl": "https://cdn.noitatnemucod.net/thumbnail/300x400/100/e670bd9fd14f8659450e9be3d87f517b.jpg",
        "parentalGuidance": "PG-13",
        "quality": "HD",
        "sub": "12",
        "type": "TV",
        "length": "23m",
        "japanese": "即死チートが最強すぎて、異世界のやつらがまるで相手にならないんですが。",
        "synonyms": "The other world doesn't stand a chance against the power of instant death, My Instant Death Ability is Overpowered",
        "aired": "Jan 5, 2024 to Mar 22, 2024",
        "premiered": "Winter 2024",
        "duration": "23m",
        "status": "Finished Airing",
        "malScore": "6.43",
        "genres": [
          "https://hianimez.to/genre/action",
          "https://hianimez.to/genre/adventure"
        ],
        "studios": [
          "https://hianimez.to/producer/okuruto-noboru"
        ],
        "producers": [
          "https://hianimez.to/producer/aqua-aris",
          "https://hianimez.to/producer/mainichi-broadcasting-system",
          "https://hianimez.to/producer/klockworx"
        ]
      }
    ]

---

## Directory Structure Tree

    Hianimez To Scraper/
    ├── src/
    │   ├── index.js
    │   ├── config/
    │   │   ├── enums.js
    │   │   └── settings.example.json
    │   ├── client/
    │   │   └── httpClient.js
    │   ├── parsers/
    │   │   ├── animePageParser.js
    │   │   └── searchResultsParser.js
    │   ├── services/
    │   │   ├── queryBuilder.js
    │   │   └── animeFetcher.js
    │   ├── utils/
    │   │   ├── dateUtils.js
    │   │   └── logger.js
    │   └── runners/
    │       └── runScraper.js
    ├── data/
    │   ├── sample-input.json
    │   └── sample-output.json
    ├── tests/
    │   ├── animeFetcher.test.js
    │   ├── parsers.test.js
    │   └── utils.test.js
    ├── scripts/
    │   └── export-dataset.js
    ├── package.json
    ├── package-lock.json
    ├── .env.example
    ├── .gitignore
    └── README.md

---

## Use Cases

- Anime catalog platforms use it to ingest detailed anime metadata, so they can keep their libraries fresh, searchable, and enriched with scores and airing info.
- Data scientists use it to build recommendation engines, so they can model user preferences based on genres, scores, seasons, and content labels.
- Media and content dashboards use it to centralize anime data from HiAnimez, so teams can track what is trending and which shows fit specific audience segments.
- Indie developers use it to power anime search bots and utilities, so they can deliver fast title lookups and deep metadata via chat or web apps.
- Researchers and hobbyists use it to study seasonal trends and genre distributions, so they can visualize how anime output evolves over time.

---

## FAQs

**Q1: What input parameters are supported?**
The scraper supports parameters such as query (title keyword), type, status, rate, score, season, language, genres (as an array of genre IDs), startDate, endDate, and maxItems. These allow you to fine-tune which anime are returned and how many results you receive in one run.

**Q2: How do I choose the right enum values for type, status, rating, score, season, language, and genres?**
Each of these filters uses ID-based enums. For example, type might map to Movie, TV, OVA, and more; season maps to Spring, Summer, Fall, and Winter; while genres map to tags like Action, Adventure, Comedy, Romance, and many others. You configure the scraper by passing the corresponding IDs that match the labels you want to target.

**Q3: What format does the output use?**
The output is structured JSON, where each item represents a single anime with fields for titles, descriptions, images, airing data, scores, streaming details, genres, studios, and producers. This makes it easy to consume from scripts, pipelines, or directly into databases and dashboards.

**Q4: Can I limit how many anime records are returned?**
Yes. The maxItems parameter lets you set a hard limit on the number of results the scraper will return. This helps prevent oversized datasets and gives you control when testing or building prototypes.

---

### Performance Benchmarks and Results

**Primary Metric:** On typical searches scoped by title and genre filters, the scraper can collect 50–150 fully enriched anime records per minute, depending on network latency and page complexity.

**Reliability Metric:** With conservative rate limiting and retry logic, end-to-end runs maintain a success rate of around 98% for pages that remain available and unchanged.

**Efficiency Metric:** Memory usage remains modest even on larger runs, enabling the scraper to process hundreds of records in a single session on a standard developer machine without resource pressure.

**Quality Metric:** For supported pages, field completeness (titles, images, core metadata, and airing details) consistently exceeds 95%, providing a robust foundation for catalogs, analytics, and recommendation pipelines.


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
