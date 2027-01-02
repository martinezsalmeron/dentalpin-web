---
title: "Dentalpin vs Systems for Dentists: three decades of NHS work, cloud-hosted or self-hosted"
description: "Systems for Dentists publishes no price and, after a December 2026 site rebuild, no hardware specs either. Sourced from their own pages, re-checked December 2026."
pubDate: 2026-09-11
updatedDate: 2026-12-12
tags: [comparison, systems-for-dentists, uk, nhs, dental-software]
---

Systems for Dentists puts the NHS in the middle of its product, where most of this industry treats NHS work as a feature. Between our last check and this one the company rebuilt its entire site: every URL moved, the pages that gave hardware specifications and the Firebird database reference are gone, and so are the superlatives it used to claim about itself.

We make Dentalpin, so we are not neutral. What we can be is accurate.

> **How this comparison is sourced.** Every claim about Systems for Dentists below comes from a page they publish themselves at sfd.co, listed with the date consulted at the end. No aggregator blogs and no review sites. There is a section on when they are the better choice, and for an NHS practice in England or Wales it is a very short argument.

## In thirty seconds

**Systems for Dentists** is a Newcastle company that now describes itself as "almost 40 years of dental software" rather than repeating the "Big Three" and "longest-running" lines it used in September. It ships NHS transmission and claim handling for England, Scotland, Wales and the Isle of Man, a patient portal with online payments, periodontal charting with BPE scoring, and 68 third-party integrations, 43 of them imaging systems. It answers a published phone number on weekdays.

**Dentalpin** is open source and costs nothing to license: no fee per surgery, per dentist or per patient, the code published, the records on hardware you choose. In exchange it is from 2026, somebody has to own the server, it bridges to no imaging system, and it submits nothing to the NHS.

The question that decides between them is whether you do NHS dentistry. If you do, this comparison is over on the first row of the table, and the rest of it is for your private-only colleagues.

![Dentalpin home screen showing today's appointments, who is in the practice, overdue payments and recent patients](/screenshots/home.png)

*Dentalpin's home screen, with the demo data the installation ships with.*

## What Systems for Dentists is

A practice management system published by Systems for Dentists Limited, now trading from Suite 9, Q11, Quorum Business Park, Newcastle upon Tyne, NE12 8BU. Their terms page gives the registered office as Rosehill, New Barn Lane, Cheltenham, GL52 3LZ and the company registration number as 02199244, registered in England and Wales. That address and number are unchanged since September.

The About page dropped the superlatives: it now reads "almost 40 years of dental software" and "Founded in Newcastle upon Tyne in 1987", with no "Big Three" or "longest-running" claim. The footer also changed, from a 1987-2025 copyright range to a single year: "Systems for Dentists © Copyright 2026".

The NHS side is still where the depth is, though it reads less specifically than it did in September:

- **NHS transmission and claim handling** for England, Scotland, Wales and the Isle of Man. The current pages describe this in general terms and no longer name FP17 forms, NHS number lookup, UDA forecasting or eligibility checking specifically.
- **A referral management system**, now described as a general feature rather than one aimed specifically at NHS Trusts.

Around that sits a broad clinical and front-desk product. The patient portal now lists four things: online booking, "Account & Payments" through Clover or Stripe, patients managing their own details, and treatment plan approval. The secure messaging and "Document and X-ray access" we noted in September are no longer listed. Periodontal charting records BPE scores and full pocket charts, tracked between visits, without the point-count and starting-direction detail the page used to give. Clinical notes are templated, described now only as keeping "records consistent and complete across every clinician".

> **We can no longer confirm some of what we flagged in September.** The appointment-history detail about recording "date, time, user, and computer for all changes" and the "Same-day editing of notes" line are both gone from the current feature pages. We are not saying either behaviour changed, only that neither is published any more, so ask rather than assume.

The dedicated NHS Trusts page is gone, and with it the "HL7 FHIR compliant" claim and the "existing NHS systems including PAS, EPR, and national databases" wording. What is left is the general referral feature above and a "Regional NHS Workflows" line about supporting NHS dentistry's differing UK requirements.

Imaging is still handled through bridges rather than built in, and the list grew a great deal. A dedicated integrations page now names 68 third-party connections, 43 of them imaging systems (Dexis, iTero, Carestream, Schick, Digora and DBSWIN among them), plus clinical tools, payments (Clover or Stripe), CRM, referrals, reporting and telephony. Several entries are marked "in development", and availability varies by whether the practice is Cloud Hosted or Self-Hosted.

### What runs it

The home page now points to a "Flexible Hosting to Suit Your Practice" card rather than naming "Cloud & Local Hosting Solutions" directly, and the deployment detail moved to a Solutions page: **Cloud Hosted**, where "our team manages the underlying hosting infrastructure", or **Self-Hosted**, where the practice keeps its own.

> **We can no longer confirm the operating system story from a published page.** In September, a Tech requirements section specified Windows 10 or Windows Server 2012 R2 on the server and Windows 10 on every client, with no macOS, Linux or browser mentioned anywhere. That page is gone, and neither current deployment page says whether "Cloud Hosted" means a browser or a remotely hosted Windows desktop. We are not claiming it changed, only that we can no longer verify it either way, so ask before assuming.

The Downloads page is gone too, along with the Firebird database reference and the installer utilities it used to list. A Release Timeline now gives version history instead: the newest build is SfD V6 6.26.12.1, released 9 December 2026, alongside a first V7 release for online booking, but it says nothing about the database engine behind it.

Remote support still runs through LogMeIn Rescue, with a six-digit PIN read over the phone by a technician.

![Dentalpin periodontal chart with six sites recorded per tooth](/screenshots/periodontogram.png)

*Periodontal charting in Dentalpin, with the six sites per tooth.*

## What Dentalpin is

Open source dental practice management software. You download the code, install it where you like (your server, whichever cloud provider you choose) and pay no licence per surgery, per dentist or per patient.

Odontogram, periodontal charting, schedule, clinical records, treatment plans, quotes with digital signature, invoicing, payments, recalls and reports, on PostgreSQL, in any modern browser, on Windows, macOS or Linux. Plus an AI assistant that runs tasks against your real data while respecting each user's permissions.

It is much younger. It stores x-rays in the patient record but bridges to no imaging system, its patient portal is listed on our own site as coming soon rather than shipped, and it does no NHS claim submission at all. That matters, and we come back to it.

## Side by side

Only verifiable rows. Where nothing is published, the row says so.

| | Systems for Dentists | Dentalpin |
|---|---|---|
| Model | Commercial licence and support | Open source (BSL 1.1, Apache 2.0 after 4 years) |
| NHS transmission and claims | ✓ Built in | ✗ Nothing |
| Patient portal | ✓ Booking, payments, account, plan approval | ✗ Listed as coming soon |
| Imaging bridges | ✓ 43 systems named | ✗ None |
| Years in market | ✓ Trading since 1987 | ✗ Since 2026 |
| Published support line and hours | ✓ Phone, Mon to Fri | ✗ Telegram and GitHub |
| Staffed migration | ✓ Five-stage onboarding with test conversion | ~ Self-service import tool |
| Server | ~ Not published | ✓ Any Docker host |
| Client machines | ~ Not published | ✓ Any modern browser |
| Database | ~ Not published | PostgreSQL |
| Published price | ✗ No pricing page exists | ✓ £0, everything included |
| Source code | ✗ Not available | ✓ Published on GitHub |
| API documentation | ✗ Not on any page consulted | ✓ Full REST, OpenAPI |
| Customer contract | ✗ Not published, issued during onboarding | ✓ Licence published |
| Install base | ✗ No figure published | ✗ Very few so far |

Several of those rows deserve the detail behind them.

## What Systems for Dentists does not publish

**A price.** Their sitemap now lists 39 URLs (it listed 26 in September) and none of them is a pricing page. `/pricing.html`, which used to serve the Features page, now 404s outright. Every route through the site still ends at "Book a Demo".

The testimonials we quoted in September, where two customers called the software cheaper than the alternatives, are gone along with the page that carried them: there is no dedicated testimonials URL in the new sitemap, and we could not find that content anywhere else on the site.

**A customer contract.** The Terms & Conditions page, now at `/company/terms`, still governs use of the website only, and still gives the same Cheltenham registered office and company number (02199244). The onboarding page no longer spells out an SLA or a Direct Debit Mandate step, so contract length, notice period and what happens to your data on the way out are still things to ask for in writing before you sign.

**An uptime figure, or any certification.** No availability percentage, no ISO 27001, no Cyber Essentials and no NHS Data Security and Protection Toolkit status appears on any page consulted, including the rebuilt About page. For a product sold to NHS Trusts that is the first thing to ask their sales team, and the answer may well be good.

> **One thing we flagged in September is now fixed.** The privacy policy used to cite "The Data Protection Act 1998" and a GBP10 subject access fee, both long superseded. The rewritten policy now cites UK GDPR and PECR, and the GBP10 fee is gone. Credit where it is due.

**An install base.** The "thousands of dental professionals" figure and the "2 or 200 practices" / "50+ location groups" range we quoted in September are both gone from the pages that carried them. Nothing on the current site gives a figure at all.

**API documentation.** The HL7 FHIR claim is gone along with the NHS Trusts page that made it. No developer documentation, endpoint list or integration guide appears anywhere on the current site.

## Choose Systems for Dentists if

This is not a formality. For a large share of UK practices, these are decisive.

- **You do NHS dentistry.** NHS transmission and claim handling for England, Scotland, Wales and the Isle of Man, plus a referral management system. We do none of it, and no amount of open source makes up for a claim you cannot submit.
- **You want NHS-specific workflows and referral tracking.** Country-specific NHS workflows and referral management are built into the product. We have neither.
- **You want a phone number and named hours.** Support on 0191 500 6789, Monday to Thursday 08:30 to 17:30 and Friday to 17:00. We have Telegram and GitHub issues.
- **You want someone else to do the migration.** A five-stage onboarding: planning, data validation with test conversions and quality checks, personalisation to your practice, training through go-live, and ongoing post-launch support.
- **You take intraoral x-rays.** 43 named imaging systems among 68 integrations in total. We store images in the record and integrate with none of them.
- **You want a patient portal today.** Booking, payments, self-service account details and treatment-plan approval, ready made. Ours is still on the coming soon list.
- **You have no technical staff and do not want any.** Dentalpin is self-hosted. Somebody has to own the server and the backups.

## Choose Dentalpin if

- **You are wholly private.** Everything above about the NHS stops applying, and the question becomes who holds the records and what you pay as the practice grows.
- **You want to know the price before the demo call.** Ours is published and it is zero. Theirs is a conversation.
- **You want to see what you are buying before you install it.** We can no longer tell you what operating system Systems for Dentists runs on: the hardware specifications that said "Windows, every machine" in September are gone. Dentalpin still runs in any modern browser, which you can check for yourself in the demo rather than take on faith.
- **You want to read the code that stores clinical records.** It is on GitHub, and so is the licence.
- **You want to integrate and automate.** A documented REST API with an OpenAPI schema, rather than a compliance claim with no developer documentation behind it.
- **Getting your data out should not require a support ticket.** It is your PostgreSQL database, on your machine, always.

![The Dentalpin AI assistant with the workflows it can run against practice data](/screenshots/ai-copilot.png)

*The AI assistant, running tasks against real practice data under each user's permissions.*

## How migration actually works

The `migration_import` module imports through [dental-bridge](https://github.com/dentaltix/dental-bridge), and it is deliberately not a single button:

1. **You upload the file** and the system validates it before touching anything.
2. **You see a preview** with row counts and sample rows. Nothing has been written yet.
3. **You review the proposals.** The system maps the source treatment catalogue against yours and you decide row by row: accept, relink, create new or ignore. Anything scoring above 0.9 can be accepted in bulk.
4. **You run it**, and the import executes exactly the decisions you made.

> **Step 3 is where almost every migration fails.** No two practices code their treatments the same way, and **a silently guessed equivalence produces wrongly issued invoices that nobody notices for months**.

Systems for Dentists does this for you instead, which for most practices is the better trade. Their demo form asks which software you run today and offers a list that reads as the market they take practices from: Bridge-IT, Carestream R4, Carestream Sensei, Dentsys Edge, DO-IT, iSmile, Orthotrac, OrthoBridge, Pearl, SOE Dentally and SOE Exact. They publish no price and no timeline for the conversion, so ask for both.

## The honest read

For a practice doing NHS work in the UK, Systems for Dentists is the sensible choice today and this comparison is not going to pretend otherwise. NHS transmissions and claim handling are years of unglamorous work that nobody enjoys, they are the daily reality of the job, and we have not done them.

What we would push back on is the framing that the rest follows from it. A price you can only get on a call and a contract that is not on the open web are decisions, not consequences of doing NHS dentistry well. To its credit, the privacy policy that used to cite a 28-year-old, superseded law now cites UK GDPR instead.

Dentalpin is the other bet: that the software holding a practice's clinical records should be readable and ownable by that practice, price included. It is younger and it shows. You can [see what it costs](/en/pricing/), [try the demo](https://demo.dentalpin.com) without installing anything, or [stand it up on your own server in three minutes](/en/blog/install-dentalpin-in-three-minutes/) and judge it yourself.

## Sources

All consulted on 11 September 2026, and re-checked on 12 December 2026, when almost every URL below had moved: the site was rebuilt in between, the "Big Three" and "longest-running" claims are gone from About, the hardware specifications and the Firebird download page are gone entirely, the named imaging bridges grew from ten to 68 integrations in total, the onboarding steps no longer mention Winflector or a Direct Debit Mandate, and the privacy policy was rewritten to cite UK GDPR instead of the superseded 1998 Act, which fixes the problem flagged in September.

- [Systems for Dentists home page](https://www.sfd.co/): the "Flexible Hosting to Suit Your Practice" card and the support hours and phone number.
- [About us](https://www.sfd.co/company/about): "almost 40 years of dental software", "Founded in Newcastle upon Tyne in 1987", the new Quorum Business Park address, and the single-year footer copyright.
- [Key features](https://www.sfd.co/product/key-features): the 20-item feature list across Practice Management, Clinical Management, Reporting & Analytics, NHS Dentistry and the Patient Portal.
- [Solutions](https://www.sfd.co/product/solutions): the Cloud Hosted and Self-Hosted deployment wording.
- [Onboarding](https://www.sfd.co/product/onboarding): the five onboarding stages (Planning & Preparation, Data Validation, Personalisation, Training & Go-Live, Post-Launch Support).
- [Integrations](https://www.sfd.co/product/integrations): the 68 named integrations, 43 of them imaging systems, and their availability by deployment.
- [Terms & Conditions](https://www.sfd.co/company/terms): registered office in Cheltenham, company number 02199244, and the website-only scope, all unchanged since September.
- [Privacy](https://www.sfd.co/company/privacy): the UK GDPR and PECR references, with no Data Protection Act 1998 reference and no subject access fee stated.
- [Connect to a technician](https://www.sfd.co/support/remote-support): LogMeIn Rescue remote support, confirmed still in use.
- [Release notes](https://www.sfd.co/updates/release-notes): the current build, SfD V6 6.26.12.1, released 9 December 2026.
- [Dentalpin licence](https://github.com/martinezsalmeron/dentalpin/blob/main/LICENSE) and [source code](https://github.com/martinezsalmeron/dentalpin).

The URLs this post cited in September for about-us, product, downloads, nhs-trusts, dental-groups, user-guides, testimonials and connect-to-technician no longer exist under those paths; `/pricing.html` still exists but now 404s outright instead of serving the Features page. Three checks still worth stating: sfd.co has no pricing page anywhere in its current 39-URL sitemap; no uptime figure, no ISO certification, no Cyber Essentials and no NHS Data Security and Protection Toolkit status appears on any page consulted; and no customer contract or SLA is published, so this comparison asserts nothing about contract length, notice period or exit terms.

Something wrong or out of date here? [Tell us](https://github.com/martinezsalmeron/dentalpin/discussions) and we will fix it. That goes for Systems for Dentists too.
