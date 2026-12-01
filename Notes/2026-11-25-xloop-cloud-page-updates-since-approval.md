---
date: 2026-11-25
tags: [xloop, cloud, service-page, design-handoff, updates]
---

# Cloud & Hyperscaling: updates since the 8 Oct approval

Checked Sana's approved docx (`2026-10-08-xloop-cloud-hyperscaling-page-content-v1.2.docx`) against everything decided since. The page isn't live yet (25 Nov), so these can go to design now. Sana's own rewrites of sections 3 and 4 stay as approved. Related: [[2026-10-08-xloop-cloud-hyperscaling-page-content-v1.2]] · [[2026-11-11-xloop-pick-n-pay-text-changes-for-dev]]

## 1. Must change (accuracy)

| Where | Now | Change to | Why |
|---|---|---|---|
| At a glance → Delivered | …cloud native operations platform · **Snowflake lakehouse on AWS** · cloud to cloud migrations | …cloud native operations platform · **Snowflake reporting platform (refresh time cut from hours to minutes)** · cloud to cloud migrations | The South African retailer case now follows Irfan's project document (MySQL to Snowflake), not the old SAP lakehouse wording |

## 2. CTAs (value CTA rule, light first call)

| Where | Now | Change to |
|---|---|---|
| Hero button | Talk to a Cloud Architect (30 min) → | **Book a 30 Minute Cloud Review →** |
| Line under the hero button | We'll look at what you're running, what's holding it back, and where to start. | **Tell us what you're running and what's holding it back. A cloud architect will tell you where to start, in 30 minutes.** |
| CTA band H2 | Talk to a Cloud Architect | **Find Out What to Move First** |
| CTA band button | Book a 30-Minute Cloud Review → | **Book a 30 Minute Cloud Review →** |
| Proof line above the CTA band button (new) | — | **Planned an AWS to Azure migration with Microsoft for a leading Middle East retail and real estate group, and scaled a platform past 10,000 users at 99.9% uptime.** |
| CTA band form | Name · Work email · Company · Company size · Role · What are you looking to move or scale? | **Name · Work email · Company · What are you looking to move or scale?** (four fields; role and size are asked on the call) |

## 3. Answer first lines under each H2 (AEO convention, 27 Oct)

Add one plain sentence under each H2 that names xLoop and answers it directly.

| H2 | Opening line to add |
|---|---|
| What Are Cloud Migration and Hyperscaling Services? | Change the first words to: **"xLoop's cloud migration services move applications, data and infrastructure…"** (rest unchanged) |
| Cloud challenges we solve | **xLoop helps organizations at every stage of the cloud journey, from a first migration to platforms that need to scale for data and AI.** |
| Our Cloud Services | **xLoop's cloud services cover the full lifecycle: assessment and strategy, foundation design, migration, cloud native modernization, and ongoing optimization and operations.** |
| How Does a Cloud Migration Work? | **xLoop runs cloud migrations in four steps: a 30 minute review, an assessment and plan, migration in waves, then scaling and handover.** |
| Cloud Work We've Delivered | **xLoop has planned and delivered cloud migrations and cloud native platforms for retail, financial services and logistics companies.** |
| Cloud Platforms We Work With | **xLoop works across AWS, Microsoft Azure, Google Cloud and private cloud, and is a partner of AWS and Microsoft.** |

## 4. Small fixes

- **Visible "Last updated" date:** small grey line at the end of the page, just above the footer, not in the hero (sitewide rule, 1 Dec)
- **Related links** as descriptive links (highlight them yellow): [Digital transformation services](/services/digital-transformation) · [Legacy system modernization](/services/legacy-system-modernization) · [Data analytics and engineering](/services/data-analytics) · [Cybersecurity services](/services/cyber-security-service)
- **Process step 3** ("Each wave is tested before the next begins"): still marked for the delivery lead to confirm. Irfan confirmed the services on 8 Oct; check this one line with him
- **Brand voice, hyphens in the parts I wrote:** lift and shift · cross border · AI assisted · on premise · low risk · go live · mid size · re architect (or "rework") · total cost of ownership. Your own section 3 and 4 wording stays as approved

## 5. Resolved since October (no change needed)

- **Financial wellness card** (10,000+ users, 99.9% uptime): anonymous is fine; it now appears the same way on the Banking page and in the readiness tool
- **Cloud Titans testimonial:** keep it on this page (it's about a migration)
- **Legacy link:** `/services/legacy-system-modernization` is live
- **Offices row** (Karachi · San Mateo · Dubai · Doha): matches the Privacy Policy
- **Technology partners:** add "· Creatio" to the text lines (Huzaifa approved, 1 Dec)

## 6. Cloud Platforms We Work With: logos instead of the table (1 Dec 2026)

Same treatment as the Data Analytics page. The sentence replaces the earlier opening line for this H2 in section 3.
- **Sentence under the H2 (visible HTML text):** "xLoop works across AWS, Microsoft Azure, Google Cloud and private cloud, with Docker and Kubernetes for containers, Terraform and Ansible for infrastructure as code, and Prometheus, Grafana and the Elastic Stack for monitoring. xLoop is a technology partner of AWS, Microsoft, Snowflake, Databricks, Salesforce and Creatio."
- **Logo grid, each brand once:** AWS (Partner) · Microsoft Azure (Partner) · Google Cloud · Docker · Kubernetes · Terraform · Ansible · Prometheus · Grafana · Elastic · Snowflake (Partner) · Databricks (Partner) · Salesforce (Partner) · Creatio (Partner). Private cloud stays in the sentence only (no logo)
- Alt text "[Brand] logo" on each; no visible captions needed; no hidden text
