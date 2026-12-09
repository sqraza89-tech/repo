---
date: 2026-12-07
tags: [xloop, site-revamp, live-audit, qa, dev-handoff, chat-genie, app-pilot]
---

# Live QA: rebranded pages and tools (7 Dec 2026)

Checked the live site (sitemap, page HTML, both tools run end to end as a test user, no form submitted). Related: [[2026-10-05-xloop-website-revamp-page-status]] · [[2026-11-25-xloop-homepage-and-tools-dev-clarifications]] · [[2026-11-11-xloop-pick-n-pay-text-changes-for-dev]] · [[2026-11-11-xloop-xlab-hub-page-content-v1]]

## What is live with the new copy
Data & AI Consulting (`/ai-consultancy`) · Applied AI · Digital Transformation · Creatio Implementation · Banking & Finance · xCelerate · Privacy Policy · Terms · Data & AI Readiness tool · AI Security tool · Homepage (partly)

## Working well
- Cookie banner: Accept and Decline equal, Consent Mode v2 default denied in the code
- Data & AI Readiness tool: three scores, 2x2, six domains, blocker short names, NEPRA line (shown for Energy + Pakistan, replaces booking and report form), report form with the five size bands, "Book a Data & AI Readiness Review"
- AI Security tool: rescaled scoring (all second answers = 33%, Foundational), tier headline, nine domains, credential line, "Book an AI Security Review"
- Creatio and Banking: "Last updated" at the bottom; `/services/ai-consulting-and-development` redirects to `/ai-consultancy`
- xVision "1,200 branches" still on Applied AI and Banking: left as is per Sana (26 Nov)

## Problems found (sent to dev)
1. Homepage xVision card shows "99.7% Detection Rate · $50M Recalls Prevented" (blocked claim C5)
2. Old SAP wording for the South African retailer still live: Data & AI Consulting proof card, Digital Transformation case line and partner paragraph (also claims Databricks delivery history), data checklist blog
3. Homepage: "two scores" (tool gives three) · "across 5 regions" (8 countries) · "Talk to…" CTAs · generic meta description
4. Menu and footer still pre revamp: two AI Consulting items, "Gen AI Readiness Assessment", Chat Genie, App Pilot; Creatio not in the menu
5. Digital Transformation: British spelling (modernisation, immunisation) and em dashes
6. Creatio H2 still "What Does a Creatio Implementation Include?" (approved change: "What's in a Creatio Implementation?")
7. AI Security tool: when all areas tie, "strongest" and "priority" name the same area; landing page states the question count (spec: don't)
8. Retired pages still 200: `/xlab/chat-genie`, `/xlab/app-pilot`, `/xlab/xCrowdIQ`, `/xlab/xVoltIQ`

## Decisions (7 Dec 2026)
- **Chat Genie: remove from the site.** Already decided 11 Nov (Wassay, product owner: not live, deprecated technology). Remove from menu, footer and sitemap; 301 `/xlab/chat-genie` → `/xlab`
- **App Pilot vs HR App Pilot: keep only HR App Pilot.** `/xlab/app-pilot` is the old generic knowledge assistant page (Meta Human avatars, blocked figures, no product owner, same name as the HR product). Two near identical names split search signals and confuse buyers. 301 `/xlab/app-pilot` → `/services/large-language-models` (assistants on your own data; the investment assistant proof lives there). The digital human interface stays as an add-on line on HR App Pilot
- xCrowdIQ and xVoltIQ: 301 to `/xlab` (already decided 11 Nov)

## Next steps
- [ ] Sana: send the dev message (in chat, 7 Dec)
- [ ] Recheck after dev fixes: homepage, Consulting, DT, blog, menu, redirects
- [ ] Sana: send Zeeshan the even scores email and PDF fix on 8 Dec (spec in the AI Security workflows md); his priority is xCelerate first
- [ ] Not live yet: HR App Pilot, xVision, xServe, xLab hub, Cloud, Data Analytics, Mining, About, Careers pages

## Dev follow ups (7 Dec)
- Homepage hero button also → "Book a Data & AI Readiness Review"
- Digital Transformation partners: add the Creatio logo, "Five technology ecosystems" → "Six technology ecosystems"
- AI Security even scores: results page only for now; email and PDF fix in the next round
- SAP retailer wording: replace everywhere it appears (DAC At a glance, Legacy proof card, blog, six older service pages) with the MySQL wording. Cards use the standard text; one line spots use "Moved a leading South African retailer's reporting from MySQL to Snowflake, cutting report refresh time from five to six hours to 10 to 15 minutes."; At a glance uses "Snowflake reporting platform for a leading South African retailer (refresh time cut from hours to minutes)"

## Recheck 10 Dec 2026
- Fixed: SAP wording (Consulting, DT), DT "Six technology ecosystems", Creatio H2, menu (Chat Genie gone), 301s for chat-genie, app-pilot, xCrowdIQ
- Still live: homepage "99.7% Detection Rate · $50M Recalls Prevented" and "two scores" (resent to Zeeshan)
- Security: NEPRA fixed (H1, title, Regulations 4 to 11); AI Security and Cybersecurity pages still old copy; `/xsecurity` 404; B8 blog built but not published
