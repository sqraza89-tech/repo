---
date: 2026-12-09
tags: [xloop, site-revamp, media-and-mentions, press-releases, pr, dev-handoff, seo]
---

# Media & Mentions and Press Release Pages · Content v1

**Scope:** the listing page `/insights/media-and-mentions` (new copy) and the 18 press pages under it (fixes only). Press releases are dated records, so their stories stay as published. We only fix errors, unapproved claims, retired products, metadata and structure. Related: [[2026-10-05-xloop-website-revamp-page-status]] · [[2026-12-07-xloop-live-qa-rebranded-pages-and-tools]]

## Part A · Listing page (for design and dev)

| Setup | Value |
|---|---|
| URL | `/insights/media-and-mentions` (unchanged) |
| Title tag | `Media & Mentions: xLoop News and Press Releases \| xLoop` |
| Meta description | `Press releases, partnerships, leadership features and CSR news from xLoop Digital, the data, AI and security consulting firm. Media requests: info@xloopdigital.com.` |
| H1 | xLoop News and Media Coverage |
| Schema | `CollectionPage` with an `ItemList` of the articles · BreadcrumbList |
| Breadcrumb | Home › Insights › Media & Mentions |

**H1:** xLoop News and Media Coverage

**Intro:** This is xLoop Digital's newsroom: press releases, partnership announcements, leadership features and CSR news, newest first. For media requests, email info@xloopdigital.com.

**Filters (5, replacing the current 13):** All · Partnerships · Leadership & Media Features · CSR & Education · Company News · Podcasts

**Each card shows:** category · date · headline. Dates in one format everywhere: 15 October 2025.

**Section H2:** Latest News

**Second section H2:** Beyond the Build *(unchanged)*
Life at xLoop: team events, learning sessions and the moments that shape our culture.

**Media contact block (new, above the newsletter):**
**H2:** Media Requests
For interviews, comments or press information, email info@xloopdigital.com. We reply within two business days.

**Newsletter block:** keep it, but make "Get Tomorrow's Tech & Leadership Insights in Your Inbox" an H2, not an H1 (this applies to every page that shows it, including all article pages; "Discover New Ideas" also becomes an H2).

### Category for each article

| Article | Category |
|---|---|
| Eyhab Burki on the Supply Chain AI Podcast | Podcasts |
| 44 Graduates Complete AI and Digital Skills Bootcamp | CSR & Education |
| Mari Energies and xLoop: AI Education | CSR & Education |
| Mari Energies AI Training for Rural Youth | CSR & Education |
| xLoop Townhall 2026 | Company News |
| xLoop Launches xSecurity | Company News |
| xLoop Launches in Qatar | Company News |
| Bringing End to End AI and Technology Consulting to Europe | Company News |
| xLoop at Web Summit Qatar 2026 | Company News |
| Itiner Digital partnership | Partnerships |
| RTW partnership | Partnerships |
| Sidat Hyder Morshed Associates collaboration | Partnerships |
| Bridgers partnership | Partnerships |
| Optimaze partnership | Partnerships |
| TPL Trakker partnership | Partnerships |
| AWS, Salesforce, Snowflake and Microsoft partnerships | Partnerships |
| Bank of Punjab and xVision | Partnerships |
| Eyhab Burki featured by Qatar Global Leaders | Leadership & Media Features |
| Mir Nasir in "25 Early Adoption Stories" | Leadership & Media Features |

## Part B · Fixes on the article pages (for dev)

### On every article page
- **One H1 only** (the headline). The newsletter heading and "Discover New Ideas" become H2s
- **Schema:** add `NewsArticle` (headline, datePublished, image, author and publisher = xLoop Digital Organization) and BreadcrumbList. Today there is only Organization and WebSite
- **Date format:** 15 October 2025 (some show "Oct 15, 2025", "March 02, 2026")
- **Read time:** one format, "5 min read" (one page says "6-Minute Read")
- **One related link at the end of each article**, to the service or product it is about (table below). This sends news readers to a page that can turn them into a lead
- **og:image:** each article uses its own image (at least one page shares the Qatar image)

### Page by page

| Page | Fix |
|---|---|
| **Mari Energies AI Training for Rural Youth** (`/mari-energies-ai-training-for-rural-youth`) | Title tag typo "xLooop" → "xLoop". H1 "…with 100% Guaranteed Employment" → **"Mari Energies Sponsors AI Training for Rural Youth, With a Path to Employment"** (a guarantee reads as a promise for future cohorts). Related link: [xCelerate training programs](/xcelerate) |
| **Mari Energies and xLoop: AI Education** | Change "this program is first of its kind in the country" → "this program links training directly to jobs". Related link: [xCelerate training programs](/xcelerate) |
| **44 Graduates Complete…** | No content change. Related link: [xCelerate training programs](/xcelerate) |
| **xLoop Launches xSecurity** | Change "As one of the first consultancies to achieve certifications in AI security" → "Our team holds certifications in AI security and information security audits". Related link: [AI security services](/services/ai-security-service) |
| **AWS, Salesforce, Snowflake and Microsoft partnerships** | Remove "top tier" (partner tiers aren't confirmed). Related link: [Data analytics and engineering](/services/data-analytics) |
| **xLoop Launches in Qatar** | Remove the xCrowdIQ paragraph (product retired, page redirects). "XLoop Middle East" → "xLoop Middle East". Related link: [xLab AI products](/xlab) |
| **Eyhab Burki featured by Qatar Global Leaders** | Meta description is copied from the RTW article. Replace with: `Eyhab Burki, CEO of xLoop Middle East, is featured by Qatar Global Leaders for his work on AI and enterprise consulting across the region.` "6-Minute Read" → "6 min read". Related link: [Data and AI consulting](/ai-consultancy) |
| **Mir Nasir in "25 Early Adoption Stories"** | Fix the broken sentence "…solutions such as. xVision helped…" → "…solutions such as xVision helped…". Related link: [xVision](/xlab/xVision) |
| **Bank of Punjab and xVision** | Typo "Prevention of unauthorize access" → "Prevention of unauthorized access". Related link: [xVision](/xlab/xVision). See internal note before any other change |
| **Bridgers partnership** | "organisation" → "organization" |
| **RTW partnership** | Related link: [AI agents and autonomous systems](/services/ai-agents-and-autonomous-systems) |
| **TPL Trakker partnership** | Related link: [Digital transformation services](/services/digital-transformation) |
| **Itiner, Sidat Hyder, Optimaze, Europe, Web Summit, Townhall** | No content change. Related link for the partnership pages: [Digital transformation services](/services/digital-transformation) |
| **Supply Chain AI Podcast** | Related link: [Transport and logistics](/industries/transports-and-logistics) |

## Internal notes (not for design)

- **Bank of Punjab page (published 2 Dec 2025) says xLoop "partnered with BOP to introduce xVision".** The BOP bid opens 10 Dec 2026. If that partnership was real, the page helps the bid; if it was only a proposal, a public evaluator could read it as an overstated claim. Only Mir Nasir knows. One question for him: "Was the Dec 2025 BOP xVision announcement a real partnership?" If no, dev unpublishes the page (301 to `/xlab/xVision`). Until he answers, only the typo fix goes ahead
- **Why no rewrites:** press releases are dated records. Rewriting old news changes what was announced on that date. Fixes are limited to errors, unapproved claims, retired products and SEO structure
- **Qatar:** Qatar promotion is outside marketing's scope (Sep 2026). The Qatar pages stay; only the retired product line and the typo change
- **Why 5 filters:** 13 overlapping filters (Strategic Partnerships and Ecosystem on the same cards, "Nasir's featured", "Eyhab's Feature") made the list hard to scan; each article now sits in one category
- **Why a related link per article:** news pages get links from outside sites (partners, press). A link to the matching service page passes that authority on and gives readers a next step
- **Two business days reply time** on the media block: assumed standard; change if the team prefers

## Next steps
- [ ] Sana: send Part A to design and Part B to dev
- [ ] Sana: ask Mir Nasir the one BOP question
- [ ] Later: case study pages (Release 2)
