---
title: "Dentalpin vs Systems for Dentists: three decades of NHS work, no published price"
description: "Systems for Dentists has rebuilt its website since we first wrote this. The NHS focus and the absence of a price both hold up; several other details do not. Re-checked December 2026."
pubDate: 2026-09-11
updatedDate: 2026-12-19
tags: [comparison, systems-for-dentists, uk, nhs, dental-software]
---

Systems for Dentists has been doing NHS dentistry software since 1987, and the NHS still sits in the middle of its product, where most of this industry treats NHS work as a feature. Its website has been rebuilt since we first wrote this comparison, and the rebuild removed several of the specifics the first version of this post relied on — among them any published system requirements, so we no longer state an operating system for it.

We make Dentalpin, so we are not neutral. What we can be is accurate.

> **How this comparison is sourced.** Every claim about Systems for Dentists below comes from a page they publish themselves at sfd.co, listed with the date consulted at the end. No aggregator blogs and no review sites. There is a section on when they are the better choice, and for an NHS practice in England or Wales it is a very short argument.

## In thirty seconds

**Systems for Dentists** is a Newcastle company that says it has been "supporting UK dentistry since 1987" and has spent "nearly 40 years developing and supporting practice management software". It builds NHS transmission and claim handling for England, Scotland, Wales and the Isle of Man into the product, alongside a patient portal with online payments, BPE and pocket-depth charting, and integrations with dozens of named imaging systems. It answers a published phone number on weekdays.

**Dentalpin** is open source and costs nothing to license: no fee per surgery, per dentist or per patient, the code published, the records on hardware you choose. In exchange it is from 2026, somebody has to own the server, it bridges to no imaging system, and it submits nothing to the NHS.

The question that decides between them is whether you do NHS dentistry. If you do, this comparison is over on the first row of the table, and the rest of it is for your private-only colleagues.

![Dentalpin home screen showing today's appointments, who is in the practice, overdue payments and recent patients](/screenshots/home.png)

*Dentalpin's home screen, with the demo data the installation ships with.*

## What Systems for Dentists is

A practice management system published by Systems for Dentists Limited, which its About page says was "founded in Newcastle upon Tyne in 1987". Its contact page now gives Suite 9, Q11, Quorum Business Park, Newcastle upon Tyne, NE12 8BU as its trading address; its terms page still gives the registered office as Rosehill, New Barn Lane, Cheltenham, GL52 3LZ and the company registration number as 02199244, registered in England and Wales.

The NHS side is where the depth is:

- **NHS England, Scotland, Wales and Isle of Man transmission and claim handling**, named as separate, built-in capabilities rather than a single badge.
- **A referral management system** for connected, practice-wide visibility, aimed at NHS Trusts and community dental services.

Around that sits a broad clinical and front-desk product. The patient portal covers online booking, account management and payments (now through Clover or Stripe, with Stripe listed as "in development"), and treatment plan review and acceptance. Periodontal charting records BPE scores and full pocket charts and tracks change between visits. Clinical notes are templated, "to keep records consistent and complete across every clinician".

Imaging is handled through bridges rather than built in, and the list has grown substantially since we first sourced this comparison: their integrations page now names over 40 digital-imaging systems, among them DBSWIN, Schick, Digora, DentalEye, MediaDent and ProImage, with a separate "Clinical Tools" category covering products like Florida Probe. Two names from the version of this list we sourced in September, Blue Soft and Pattersons, no longer appear on it.

### What runs it

Systems for Dentists rebuilt its website after we first wrote this comparison, and the rebuild removed the pages that used to carry its system requirements. The old architecture section and its four Windows specification lists are gone, and no page we could find on the current site — including the solutions, onboarding and key-features pages — names an operating system, a server spec or a client spec for either deployment option. **We are dropping the Windows-only claim this comparison made before: it is no longer something their site states, so we no longer state it either.**

What the site does now say about deployment is framed as a choice rather than an architecture: "Cloud Hosted" ("our team manages the underlying hosting infrastructure") against "Self-Hosted" ("maintain control of your own infrastructure"), with neither page naming the operating system either option runs on.

The onboarding page was also rewritten, and the specific steps this comparison used to quote — "Install Winflector and apply licenses" and "Issue and complete SLA & Direct Debit Mandate" — no longer appear anywhere on the current site. The current five-stage process (Planning & Preparation, Data Validation, Personalisation, Training & Go-Live, Post-Launch Support) describes a staffed migration in general terms but no longer names a remote-access product, so we can no longer state how a cloud-hosted installation is actually delivered to a desktop.

Their release notes page does still publish a version history: the current release is SfD V6 6.26.12.2, dated 17 December 2026, with a changelog going back several months. The specific utilities it used to list alongside the installer (Firebird, WebView2, the Visual C++ redistributable) are no longer published anywhere we could find.

Remote support still runs through LogMeIn Rescue, with a six-digit pin from a technician.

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
| NHS transmission and claim handling | ✓ Built in, England/Scotland/Wales/IOM | ✗ Nothing |
| Patient portal | ✓ Booking, account, payments, plan approval | ✗ Listed as coming soon |
| Imaging bridges | ✓ 40+ systems named | ✗ None |
| Years in market | ✓ Founded 1987, per their own About page | ✗ Since 2026 |
| Published support line and hours | ✓ Phone, Mon to Fri | ✗ Telegram and GitHub |
| Staffed migration | ✓ Five-stage onboarding with data validation and training | ~ Self-service import tool |
| Server operating system | ✗ Not published on any page consulted | ✓ Any Docker host |
| Client operating system | ✗ Not published on any page consulted | ✓ Any modern browser |
| Database | ✗ Not published on any page consulted | PostgreSQL |
| Published price | ✗ No pricing page exists | ✓ £0, everything included |
| Source code | ✗ Not available | ✓ Published on GitHub |
| API documentation | ✗ Not on any page consulted | ✓ Full REST, OpenAPI |
| Customer contract | ✗ Not published, issued during onboarding | ✓ Licence published |
| Install base | ✗ No figure on any page consulted | ✗ Very few so far |

Several of those rows deserve the detail behind them.

## What Systems for Dentists does not publish

**A price.** Their sitemap now lists 40 URLs, none of them a pricing page, and no figure appears anywhere we could find. `/pricing.html` used to serve the Features page as a fallback; on the rebuilt site it returns a plain 404. Every route through the site still ends at "Book a Demo".

The testimonials page that used to carry two customer quotes about price — "less expensive than the leading offers in the market", "cheaper than the other systems" — no longer has any testimonials on it at all, so that supporting detail is gone along with the main claim it supported, and the published post no longer cites it.

**A customer contract.** The Terms & Conditions page still governs use of the website only, as it did before. A service agreement must still exist, since the rebuilt onboarding process still describes a formal setup stage, but it is not on the open web, so contract length, notice period, exit terms and what happens to your data on the way out are all things to ask for in writing before you sign.

**An uptime figure, or any certification.** No availability percentage, no ISO 27001, no Cyber Essentials and no NHS Data Security and Protection Toolkit status appears on any page consulted. For a product sold to NHS Trusts that is the first thing to ask their sales team, and the answer may well be good.

**Where hosted data lives.** The privacy policy was rewritten along with the rest of the site, and the version we quoted before — citing the 1998 Data Protection Act and a £10 subject access fee, both long superseded — is gone. The current policy correctly cites UK GDPR and promises a response "within one month", with no fee mentioned, and it states plainly that it "does not cover patient or practice data processed within SfD software on behalf of dental practices". That is the right scope for a website privacy policy, and it still means nothing on the pages consulted says where the cloud-hosted option actually stores clinical data.

**An install base.** No customer, practice or location-group count appears on any page we could find this time, including the pages that used to carry "thousands of dental professionals" and "2 or 200 practices" — both are gone along with the rest of the old content.

**API documentation.** The claim this post used to cite here — "HL7 FHIR compliant", on an NHS Trusts page naming PAS and EPR integration — is also gone; the current site makes no interoperability-standard claim we could find. No developer documentation, endpoint list or integration guide appears anywhere on the site either.

## Choose Systems for Dentists if

This is not a formality. For a large share of UK practices, these are decisive.

- **You do NHS dentistry.** Built-in transmission and claim handling for NHS England, Scotland, Wales and the Isle of Man. We do none of it, and no amount of open source makes up for a claim you cannot submit.
- **You are an NHS Trust or a community dental service.** The referral management system and the multi-site pathways are built for exactly that buyer, and almost nobody else builds for it.
- **You want a phone number and named hours.** Support on 0191 500 6789, Monday to Thursday 08:30 to 17:30 and Friday to 17:00. We have Telegram and GitHub issues.
- **You want someone else to do the migration.** A five-stage onboarding with data validation and test conversions, training before and during go-live, and a dedicated post-launch team.
- **You take intraoral x-rays.** Over 40 named imaging systems with custom bridges on request. We store images in the record and integrate with none of them.
- **You want a patient portal today.** Booking, account management, payments and plan approval, ready made. Ours is still on the coming soon list.
- **You have no technical staff and do not want any.** Dentalpin is self-hosted. Somebody has to own the server and the backups.

## Choose Dentalpin if

- **You are wholly private.** Everything above about the NHS stops applying, and the question becomes who holds the records and what you pay as the practice grows.
- **You want to know the price before the demo call.** Ours is published and it is zero. Theirs is a conversation.
- **You want to read the code that stores clinical records.** It is on GitHub, and so is the licence.
- **You want to integrate and automate.** A documented REST API with an OpenAPI schema, rather than a vendor whose own integrations page publishes no developer documentation.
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

For a practice doing NHS work in the UK, Systems for Dentists is the sensible choice today and this comparison is not going to pretend otherwise. NHS transmissions are years of unglamorous work that nobody enjoys, they are the daily reality of the job, and we have not done them.

What we would push back on is the framing that the rest follows from it. A price you can only get on a call and a contract that is not on the open web are decisions, not consequences of doing NHS dentistry well. Their rebuilt privacy policy, to their credit, is no longer one of those marks against them.

Dentalpin is the other bet: that the software holding a practice's clinical records should be readable and ownable by that practice, price included. It is younger and it shows. You can [see what it costs](/en/pricing/), [try the demo](https://demo.dentalpin.com) without installing anything, or [stand it up on your own server in three minutes](/en/blog/install-dentalpin-in-three-minutes/) and judge it yourself.

## Sources

All consulted on 11 September 2026 and re-checked on 19 December 2026, when Systems for Dentists turned out to have rebuilt its entire website: the URLs below are the current ones, several facts that used to come from this row (the Windows-only specifications, "Big Three" and "longest-running" marketing lines, the FP17/UDA/NHS-number-lookup specifics, the Transmissions guide PDF, "Same-day editing of notes", the audit-trail wording, the HL7 FHIR and PAS/EPR claim, the install-base figures, the two price testimonials and the 1998 Data Protection Act / £10 fee criticism) no longer appear anywhere on the site and have been removed from this post rather than carried over unverified, and the imaging-integration count, the software version and the deployment wording have been corrected to what the site states now.

- [Systems for Dentists home page](https://www.sfd.co/): "Supporting UK dentistry since 1987", "Almost 40 years of dental software", "Flexible Hosting to Suit Your Practice", the support hours and phone number (0191 500 6789).
- [About us](https://www.sfd.co/company/about): "Founded in Newcastle upon Tyne in 1987", "nearly 40 years developing and supporting practice management software", and the Suite 9, Q11, Quorum Business Park, Newcastle upon Tyne, NE12 8BU trading address. No "Big Three", "longest-running" or install-base claim appears here any more.
- [Key features](https://www.sfd.co/product/key-features): the current feature summary — Practice Management, Clinical Management, Reporting & Analytics, NHS Dentistry, Patient Portal — including the NHS England/Scotland/Wales/IOM wording, BPE and pocket charting, templated clinical notes, and the referral-tracking line.
- [Solutions](https://www.sfd.co/product/solutions): the current "Cloud Hosted" vs "Self-Hosted" deployment wording. No operating system, browser or hardware specification appears on this page or anywhere else on the site we could find.
- [Onboarding](https://www.sfd.co/product/onboarding): the current five-stage process. No mention of Winflector, licences, an SLA or a Direct Debit Mandate.
- [Integrations](https://www.sfd.co/product/integrations): the imaging-system list (40+ named systems) and the Clover/Stripe payment-provider wording, Stripe marked "in development".
- [Release notes](https://www.sfd.co/updates/release-notes): the current version, SfD V6 6.26.12.2, dated 17 December 2026.
- [Book a demo](https://www.sfd.co/product/book-a-demo): the "Current Software" field and its listed options, unchanged since September.
- The site's [sitemap.xml](https://www.sfd.co/sitemap.xml): the current 40-URL site map, which carries no pricing page.
- [Terms & Conditions](https://www.sfd.co/company/terms): registered office in Cheltenham, company number 02199244, and the website-only scope — unchanged since September.
- [Privacy](https://www.sfd.co/company/privacy): the rewritten policy, now citing UK GDPR and a one-month response time with no fee, and stating it "does not cover patient or practice data processed within SfD software on behalf of dental practices".
- [Connect to a technician](https://www.sfd.co/support/remote-support): LogMeIn Rescue remote support, unchanged since September.
- [Dentalpin licence](https://github.com/martinezsalmeron/dentalpin/blob/main/LICENSE) and [source code](https://github.com/martinezsalmeron/dentalpin).

Three checks worth stating, re-confirmed on the rebuilt site: it has no pricing page (the old `/pricing.html` fallback now 404s, and none of the 40 URLs in its current sitemap is a tariff); no uptime figure, no ISO certification, no Cyber Essentials and no NHS Data Security and Protection Toolkit status appears on any page consulted; and no customer contract or SLA is published, so this comparison asserts nothing about contract length, notice period or exit terms.

Something wrong or out of date here? [Tell us](https://github.com/martinezsalmeron/dentalpin/discussions) and we will fix it. That goes for Systems for Dentists too.
