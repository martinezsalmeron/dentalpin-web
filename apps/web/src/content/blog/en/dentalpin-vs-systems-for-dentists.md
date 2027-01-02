---
title: "Dentalpin vs Systems for Dentists: three decades of NHS work, cloud or self-hosted"
description: "Systems for Dentists publishes no price and, since its site was rebuilt, no hardware or OS requirements either. Sourced from their own pages, re-checked December 2026."
pubDate: 2026-09-11
updatedDate: 2026-12-05
tags: [comparison, systems-for-dentists, uk, nhs, dental-software]
---

Systems for Dentists has been building for UK dentistry since 1987, and the NHS sits in the middle of its product, where most of this industry treats NHS work as a feature. Its site was rebuilt since this comparison was first written, and the new one offers two deployment options, cloud-hosted and self-hosted, without publishing the hardware or operating system behind either.

We make Dentalpin, so we are not neutral. What we can be is accurate.

> **How this comparison is sourced.** Every claim about Systems for Dentists below comes from a page they publish themselves at sfd.co, listed with the date consulted at the end. No aggregator blogs and no review sites. There is a section on when they are the better choice, and for an NHS practice in England or Wales it is a very short argument.

## In thirty seconds

**Systems for Dentists** is a Newcastle company founded in 1987, with "almost four decades of dental software knowledge" behind it. It ships NHS transmission and claim handling across England, Scotland, Wales and the Isle of Man, a patient portal with online payments, periodontal charting with BPE scoring, and over 40 named imaging bridges. It answers a published phone number on weekdays.

**Dentalpin** is open source and costs nothing to license: no fee per surgery, per dentist or per patient, the code published, the records on hardware you choose. In exchange it is from 2026, somebody has to own the server, it bridges to no imaging system, and it submits nothing to the NHS.

The question that decides between them is whether you do NHS dentistry. If you do, this comparison is over on the first row of the table, and the rest of it is for your private-only colleagues.

![Dentalpin home screen showing today's appointments, who is in the practice, overdue payments and recent patients](/screenshots/home.png)

*Dentalpin's home screen, with the demo data the installation ships with.*

## What Systems for Dentists is

A practice management system published by Systems for Dentists Limited, trading from Suite 9, Q11, Quorum Business Park, Newcastle upon Tyne, NE12 8BU. Their terms page gives the registered office as Rosehill, New Barn Lane, Cheltenham, GL52 3LZ and the company registration number as 02199244, registered in England and Wales.

The About page no longer makes the claims this comparison first sourced, that they are one of the UK's "Big Three" and its "longest-running" DPMS provider. What it says now is plainer: "Founded in Newcastle upon Tyne in 1987" and "Almost four decades of dental software knowledge, still rooted in practical service." It also no longer publishes a customer or practice count of any kind, where it previously said "thousands of dental professionals".

The NHS side covers NHS England, NHS Scotland, NHS Wales and NHS IOM, described on the product page as "Efficient NHS England transmission and claim handling". The specifics this comparison previously sourced here — integrated FP17 forms, UDA forecasting, real-time eligibility checking, and a published Transmissions guide — no longer appear on the current site. Their user guides are now organised by role rather than by named PDF, and "transmissions" is listed among the roles.

Around that sits a broad clinical and front-desk product. The patient portal gives "secure online access to appointments, forms, payments and key information": online booking, account and payment management (Clover or Stripe), personal-details updates and digital treatment-plan approval. Periodontal charting records BPE scores and full pocket charts and tracks change between visits. Clinical notes are "templated notes that keep records consistent and complete across every clinician" — the same-day-editing restriction and the audit trail detail this comparison flagged before no longer appear on the page.

A Referral Management System is still listed among the Practice Management features, though the NHS Trusts page that previously claimed integration "with existing NHS systems including PAS, EPR, and national databases" and described the product as "HL7 FHIR compliant" has been rewritten and no longer makes either claim.

Imaging is handled through bridges rather than built in, and the list has grown: it now names over 40 systems, including Dexis, iTero, Carestream, Schick, Digora, Sidexis, Kodak and KaVo, with Clover and Stripe for payments (Stripe marked "in development") and an AI-powered reception integration also marked "in development".

### What runs it

The site now describes two hosting options rather than a single architecture: "Cloud Hosted", where Systems for Dentists manages the underlying infrastructure and you reach it securely from multiple sites, and "Self-Hosted", where you keep control of your own infrastructure with their software and support on top. Neither page states the operating system, CPU or RAM either option needs, so the Windows-only specification this comparison previously sourced from a dedicated Tech requirements page is no longer published anywhere we could find, and we are not restating it.

The current release, per their release notes, is version 6.26.11.5, dated 1 December 2026. The Firebird, WebView2 and Visual C++ Redistributable utilities this comparison previously sourced from a Downloads page are no longer listed there, and no page we checked names the database engine behind the product.

Remote support runs through LogMeIn Rescue, with a six-digit pin from a technician.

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
| NHS transmissions and claim handling | ✓ Built in, NHS England/Scotland/Wales/IOM | ✗ Nothing |
| Patient portal | ✓ Booking, forms, payments, treatment approval | ✗ Listed as coming soon |
| Imaging bridges | ✓ Over 40 systems named | ✗ None |
| Years in market | ✓ Founded 1987 | ✗ Since 2026 |
| Published support line and hours | ✓ Phone, Mon to Fri | ✗ Telegram and GitHub |
| Staffed migration | ✓ Test conversion, on-site training | ~ Self-service import tool |
| Hosting | ~ Cloud-hosted or self-hosted; OS/hardware not published | ✓ Any Docker host, any modern browser |
| Published price | ✗ No pricing page exists | ✓ £0, everything included |
| Source code | ✗ Not available | ✓ Published on GitHub |
| API documentation | ✗ Not on any page consulted | ✓ Full REST, OpenAPI |
| Customer contract | ✗ Not published, issued during onboarding | ✓ Licence published |
| Install base | ✗ No figure published | ✗ Very few so far |

Several of those rows deserve the detail behind them.

## What Systems for Dentists does not publish

**A price.** Their sitemap lists 38 URLs and none of them is a pricing page, and no figure appears on any page consulted. Every route through the site ends at "Book a Demo", which asks for your current software and says only that "the sales team will come back to you within one working day".

**A customer contract.** The Terms page governs use of the website only, and no service agreement, SLA or contract terms appear on any page we checked. Their onboarding page describes five steps — Planning & Preparation, Data Validation, Personalisation, Training & Go-Live and Post-Launch Support — without naming a contract, an SLA or a Direct Debit mandate at any of them, so contract length, notice period and what happens to your data on the way out are all things to ask for in writing before you sign.

**An uptime figure, or any certification.** Their status page shows current system status and an incident history, but no availability percentage, no ISO 27001, no Cyber Essentials and no NHS Data Security and Protection Toolkit status appears on it or on any other page consulted. For a product sold to NHS Trusts that is the first thing to ask their sales team, and the answer may well be good.

**Where hosted data lives.** Their privacy policy has been rewritten since this comparison first ran. The outdated "Data Protection Act 1998" citation and the GBP10 subject-access fee it previously stated are both gone; it now says plainly that "this policy does not cover patient or practice data processed within SfD software on behalf of dental practices" and that the practice itself is the data controller. It still does not say where the cloud-hosted option physically stores clinical data.

**An install base.** No customer or practice count appears anywhere on the current site. The "thousands of dental professionals" figure and the "2 or 200 practices" / "50+ location groups" range this comparison previously cited have both been removed.

**API documentation.** No developer documentation, endpoint list or integration guide appears anywhere on the site, and the HL7 FHIR compliance claim this comparison previously cited from their NHS Trusts page has been removed along with the rest of that page's content.

## Choose Systems for Dentists if

This is not a formality. For a large share of UK practices, these are decisive.

- **You do NHS dentistry.** Automated NHS transmission and claim handling across England, Scotland, Wales and the Isle of Man. We do none of it, and no amount of open source makes up for a claim you cannot submit.
- **You run a multi-site group or an NHS Trust.** A referral management system and multi-site management tools built for exactly that buyer, and almost nobody else builds for it. The NHS-systems integration detail (PAS, EPR, HL7 FHIR) their NHS Trusts page once claimed is no longer published, so ask for specifics in writing.
- **You want a phone number and named hours.** Support on 0191 500 6789, Monday to Thursday 08:30 to 17:30 and Friday 08:40 to 17:00. We have Telegram and GitHub issues.
- **You want someone else to do the migration.** Test conversions as part of their Data Validation step and on-site training delivered at your practice, with Post-Launch Support after go-live.
- **You take intraoral x-rays.** Over 40 named imaging systems, with more in development. We store images in the record and integrate with none of them.
- **You want a patient portal today.** Booking, forms, payments and treatment-plan approval, ready made. Ours is still on the coming soon list.
- **You have no technical staff and do not want any.** Dentalpin is self-hosted. Somebody has to own the server and the backups.

## Choose Dentalpin if

- **You are wholly private.** Everything above about the NHS stops applying, and the question becomes who holds the records and what you pay as the practice grows.
- **You want to know the price before the demo call.** Ours is published and it is zero. Theirs is a conversation.
- **You want to know what your software runs on.** Their site names cloud-hosted or self-hosted as the options but not the hardware or operating system behind either. Ours runs in a browser, self-hosted on any Docker host.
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

For a practice doing NHS work in the UK, Systems for Dentists is the sensible choice today and this comparison is not going to pretend otherwise. NHS transmissions and claims handling are years of unglamorous work that nobody enjoys, they are the daily reality of the job, and we have not done them.

What we would push back on is the framing that the rest follows from it. A price you can only get on a call and a contract that is not on the open web are decisions, not consequences of doing NHS dentistry well.

Dentalpin is the other bet: that the software holding a practice's clinical records should be readable and ownable by that practice, price included. It is younger and it shows. You can [see what it costs](/en/pricing/), [try the demo](https://demo.dentalpin.com) without installing anything, or [stand it up on your own server in three minutes](/en/blog/install-dentalpin-in-three-minutes/) and judge it yourself.

## Sources

All consulted on 11 September 2026, and re-checked on 5 December 2026, when sfd.co turned out to have been rebuilt on a new URL structure since the first check. Several claims that depended on pages which no longer exist in their old form — the "Big Three"/"longest-running" framing, the FP17/UDA/HL7 FHIR specifics, the Windows hardware specification, the Firebird/WebView2 utilities, the install-base figures and the testimonials quoted on price — were removed or rewritten to match what the rebuilt site actually says today; the outdated Data Protection Act 1998 citation and GBP10 fee this comparison flagged in their privacy policy are also gone, which we note as a correction in their favour, not a fault:

- [Systems for Dentists home page](https://www.sfd.co/): support hours and phone numbers, and the "Cloud Hosting" tile.
- [About](https://www.sfd.co/company/about): "Founded in Newcastle upon Tyne in 1987", "Almost four decades of dental software knowledge", office address, and the absence of any "Big Three", "longest-running" or customer-count claim.
- [Key features](https://www.sfd.co/product/key-features): the Practice Management, Clinical Management, Reporting & Analytics, NHS Dentistry and Patient Portal feature lists, "Efficient NHS England transmission and claim handling", "Templated notes that keep records consistent and complete across every clinician", and the absence of the same-day-editing and audit-trail detail previously cited.
- [Product solutions](https://www.sfd.co/product/solutions): "Cloud Hosted" and "Self-Hosted" deployment options, with no hardware or OS requirements published for either.
- [Product integrations](https://www.sfd.co/product/integrations): the 40+ imaging systems, Clover and Stripe (Stripe "in development"), and the patient-engagement integrations.
- [Onboarding](https://www.sfd.co/product/onboarding): the five-step process (Planning & Preparation, Data Validation, Personalisation, Training & Go-Live, Post-Launch Support), with no Winflector, SLA or Direct Debit mandate step.
- [Book a demo](https://www.sfd.co/product/book-a-demo): the current-software dropdown (Bridge-IT, Carestream R4, Carestream Sensei, Dentsys Edge, Do-IT, iSmile, Orthotrac, OrthoBridge, Pearl, SOE Dentally, SOE Exact) and the absence of any price or timeline.
- [Release notes, v6.26.11.5](https://www.sfd.co/updates/release-notes/v6-6-26-11-5): the current version number and its 1 December 2026 release date.
- [NHS Trusts](https://www.sfd.co/nhs-trusts.html): now a generic description of NHS and community-service support, with no PAS/EPR integration or "HL7 FHIR compliant" claim.
- [Dental Groups](https://www.sfd.co/dental-groups.html): no "2 or 200 practices" or "50+ location groups" figures remain.
- [User guides](https://www.sfd.co/user-guides.html): guides now organised by role rather than by named PDF; "transmissions" is one of the listed roles.
- [Terms](https://www.sfd.co/company/terms): registered office in Cheltenham, company number 02199244, and the website-only scope.
- [Privacy](https://www.sfd.co/company/privacy): no Data Protection Act 1998 or GBP10 reference; states the policy does not cover patient/practice data processed within SfD software, and the practice is the controller.
- [Status](https://www.sfd.co/support/status): current status and incident history, with no uptime figure or security certification.
- [Support contact](https://www.sfd.co/support/contact): support phone and email.
- [Connect to a technician](https://www.sfd.co/support/remote-support): LogMeIn Rescue remote support with a six-digit pin.
- [Dentalpin licence](https://github.com/martinezsalmeron/dentalpin/blob/main/LICENSE) and [source code](https://github.com/martinezsalmeron/dentalpin).

Two checks worth stating: sfd.co still has no pricing page, now across 38 sitemap URLs; and no uptime figure, no ISO certification, no Cyber Essentials and no NHS Data Security and Protection Toolkit status appears on any page consulted, including the dedicated status page.

Something wrong or out of date here? [Tell us](https://github.com/martinezsalmeron/dentalpin/discussions) and we will fix it. That goes for Systems for Dentists too.
