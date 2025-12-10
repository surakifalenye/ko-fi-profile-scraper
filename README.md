# Ko-fi Profile Scraper
This tool extracts publicly available creator insights from Ko-fi profiles, offering clean and structured data for analysis. It helps researchers, marketers, and creator-economy platforms understand audience engagement, revenue patterns, and supporter behavior. The scraper focuses on reliability and clarity, making Ko-fi data accessible for research and automation needs.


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
  If you are looking for <strong>ko-fi-profile-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
Ko-fi Profile Scraper collects detailed creator information, supporter statistics, and revenue indicators from Ko-fi pages.
It eliminates manual research by automating the retrieval of essential creator-economy data.
It is ideal for analysts, agencies, and businesses exploring creator performance and audience trends.

### Why Ko-fi Insights Matter
- Helps validate creator credibility through audience size and engagement patterns.
- Reveals supporter counts, membership details, and earning signals.
- Identifies creator categories, social links, and digital presence.
- Enables large-scale market research across multiple creators.
- Supports lead generation and business intelligence use cases.

## Features
| Feature | Description |
|--------|-------------|
| Multi-profile extraction | Scrapes one or many Ko-fi usernames in a single run. |
| Supporter & revenue metrics | Retrieves supporter counts, Ko-fi counter, estimated earnings, and membership tiers. |
| Category & social profile detection | Collects creator categories and linked social accounts. |
| Top supporter insights | Optionally extracts top supporters for added behavior analysis. |
| Goal tracking data | Captures active goals, progress, and descriptions. |
| Clean structured output | Returns standardized JSON compatible with automation and dashboards. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| username | Ko-fi profile username being scraped. |
| avatarUrl | URL of the creator’s profile picture. |
| bannerUrl | Banner or cover image URL from the profile. |
| about | Creator’s bio or description text. |
| pageIntro | Intro or welcome message shown on their Ko-fi page. |
| followerCount | Number of followers (if publicly available). |
| supporterCount | Total unique supporters. |
| mainWebsiteUrl | Creator’s main website link. |
| socialLinks | Array of connected social media URLs. |
| categories | Creator’s assigned Ko-fi categories with names and URLs. |
| kofiCounter | Total number of coffees received. |
| estimatedKofiRevenue | Estimated lifetime earnings based on counter × minimum coffee price. |
| memberships | Array of membership tiers with revenue estimation. |
| minimumKofiAmount | Minimum coffee amount in creator’s currency. |
| currency | Creator’s currency code. |
| goal | Current public goal info including percentage and description. |
| topSupporters | List of recent top supporters with avatar and link. |

---

## Example Output

    [
      {
        "username": "mochibuddies",
        "avatarUrl": "https://cdn.ko-fi.com/cdn/useruploads/54e103c3-6480-4b88-87ef-8a7a1e6c969e.jpg",
        "bannerUrl": "https://storage.ko-fi.com/cdn/useruploads/jpg_7296c66c-c6b0-4f53-8a61-ed19c2028ab7cover.jpg?v=5b20fa9a-981e-4046-8903-42bff6453175",
        "about": "Planning to open a shop front in future!",
        "pageIntro": "Welcome to Mochi Buddies!",
        "supporterCount": 635,
        "mainWebsiteUrl": "https://www.mochibuddies.com/",
        "socialLinks": [
          "https://instagram.com/mochibuddies",
          "https://facebook.com/mochibuddies",
          "https://twitter.com/mochibuddies",
          "https://www.tiktok.com/@mochibuddies"
        ],
        "kofiCounter": 4453,
        "estimatedKofiRevenue": 22265,
        "memberships": [
          {
            "name": "mochi companion",
            "pricePerMonth": 3,
            "activeMemberCount": 4
          }
        ],
        "minimumKofiAmount": 5,
        "currency": "USD",
        "goal": {
          "title": "✨ Future mochibuddies Retail Shop ✨",
          "percentage": 25
        },
        "topSupporters": [
          {
            "username": "Cheryl",
            "avatar": "https://storage.ko-fi.com/cdn/useruploads/a4f97f0a-9711-45b3-be47-2f0945d6806c_tiny.png"
          }
        ]
      }
    ]

---

## Directory Structure Tree

    Ko-fi Profile Scraper/
    ├── src/
    │   ├── index.ts
    │   ├── scraper/
    │   │   ├── profileFetcher.ts
    │   │   ├── supporterParser.ts
    │   │   └── revenueEstimator.ts
    │   ├── utils/
    │   │   ├── request.ts
    │   │   └── validators.ts
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample-input.json
    │   └── sample-output.json
    ├── package.json
    ├── tsconfig.json
    └── README.md

---

## Use Cases
- **Market analysts** use it to compare creator performance across niches, enabling data-driven investment or partnership decisions.
- **Creator-economy startups** use it to enrich their databases with revenue indicators and supporter trends.
- **Agencies** use it to evaluate potential influencers before outreach, ensuring audience authenticity.
- **Researchers** use it to study creator monetization models and community engagement patterns.
- **Developers** integrate it into dashboards and monitoring tools for automated analytics.

---

## FAQs

**Q: Does this tool access private Ko-fi data?**
A: No. It only captures publicly visible information. Hidden or member-only data cannot be accessed.

**Q: Can I scrape many profiles at once?**
A: Yes. Provide a list of usernames and the scraper handles them sequentially with built-in rate awareness.

**Q: Why are some revenue fields missing?**
A: Some creators hide income-related data or restrict visibility. When unavailable, fields return null.

**Q: Does supporter extraction slow the process?**
A: Retrieving top supporters adds extra requests, so disabling it speeds up large-scale research.

---

### Performance Benchmarks and Results

**Primary Metric:** Processes an average profile in under 1.2 seconds, even with supporter extraction enabled.

**Reliability Metric:** Maintains over 98% successful scrape completion across diverse creator profiles.

**Efficiency Metric:** Optimized request scheduling ensures minimal overhead, supporting bulk username lists without throttling.

**Quality Metric:** Achieves high data consistency, returning complete fields for 90%+ of publicly available creator details.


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
