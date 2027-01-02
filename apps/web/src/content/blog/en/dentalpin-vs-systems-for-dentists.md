---
title: "Dentalpin vs Systems for Dentists: three decades of NHS work, cloud or self-hosted"
description: "Systems for Dentists rebuilt its site in late 2026 and now publishes no hardware specs for either hosting option, and still no price. Sourced from their own pages, January 2027."
pubDate: 2026-09-11
updatedDate: 2027-01-02
tags: [comparison, systems-for-dentists, uk, nhs, dental-software]
---

Systems for Dentists puts 1987 in its own "Supporting UK Dentistry Since 1987" tagline and the NHS in the middle of its product, where most of this industry treats NHS work as a feature. Their site was rebuilt since we first wrote this comparison, with a new URL structure, a much longer integrations list, and a hosting page that, unlike before, names no operating system at all.

We make Dentalpin, so we are not neutral. What we can be is accurate.

> **How this comparison is sourced.** Every claim about Systems for Dentists below comes from a page they publish themselves at sfd.co, listed with the date consulted at the end. No aggregator blogs and no review sites. There is a section on when they are the better choice, and for an NHS practice in England or Wales it is a very short argument.

## In thirty seconds

**Systems for Dentists** is a Newcastle company that has been trading since 1987. It ships NHS transmission and claim handling per nation, UDA-style contract workflows, a patient portal with online payments, periodontal charting, and 68 named third-party integrations, 43 of them for digital imaging. It answers a published phone number.

**Dentalpin** is open source and costs nothing to license: no fee per surgery, per dentist or per patient, the code published, the records on hardware you choose. In exchange it is from 2026, somebody has to own the server, it bridges to no imaging system, and it submits nothing to the NHS.

The question that decides between them is whether you do NHS dentistry. If you do, this comparison is over on the first row of the table, and the rest of it is for your private-only colleagues.

![Dentalpin home screen showing today's appointments, who is in the practice, overdue payments and recent patients](/screenshots/home.png)

*Dentalpin's home screen, with the demo data the installation ships with.*

## What Systems for Dentists is

A practice management system published by Systems for Dentists Limited, now trading from Suite 9, Q11, Quorum Business Park, Newcastle upon Tyne, NE12 8BU. Their terms page gives a separate registered office, Rosehill, New Barn Lane, Cheltenham, GL52 3LZ, with company registration number 02199244, registered in England and Wales.

The current About page dates the company plainly: "Founded in Newcastle upon Tyne in 1987", with "nearly 40 years developing and supporting practice management software for the UK dental profession." The older marketing lines calling it "one of the UK's Big Three" and "the UK's longest-running" provider are gone from every page we could find, and so is any customer or install-base figure: no "thousands of dental professionals", no practice count, nothing.

The NHS side is still where the depth is, though the wording has changed from naming forms to naming nations:

- **Per-nation transmission handling.** "Efficient NHS England transmission and claim handling", "Reliable support for Scottish NHS workflows and submissions", "Integrated Welsh transmission support", and "Connected Isle of Man dental transmission management."
- **No FP17, UDA or HL7 FHIR wording on any page we could find.** The old NHS Trusts page, which claimed integration "with existing NHS systems including PAS, EPR, and national databases" and described the product as "HL7 FHIR compliant", no longer exists at its old address, and we found no replacement page making the same claims. That may mean the claim moved, or it may mean it was dropped; either way, we can no longer source it, so we are not repeating it.

Around that sits a broad clinical and front-desk product. The patient portal does online booking, online payment and account management through Clover or Stripe, and treatment plan acceptance. Periodontal charting now describes itself more simply than before: "Record BPE scores and full pocket charts, and track change between visits." Clinical notes are templated, and the current wording is "Templated notes that keep records consistent and complete across every clinician" — the older line about same-day editing is gone, so we cannot say whether notes still lock after the day they were written.

Imaging and practice-adjacent tools are handled through integrations rather than built in, and the list grew considerably since we last checked: 68 named systems across digital imaging (43, including DBSWIN, Dexis, Schick, Digora, Carestream, iTero, Sopro and Trophy), clinical tools (10, including Florida Probe, Dragon Dictate and Dental Monitoring), payments (Clover and Stripe), CRM, referrals, reporting and patient communications.

### What runs it, and what we can no longer confirm

The old site named Windows explicitly, on the server and on every client, with published CPU and RAM minimums. The rebuilt site does not. Its deployment page offers two named options and no hardware detail for either:

> **"Flexible Deployment. Technology that works around your organisation."** Cloud Hosted: "Access SfD securely across locations while our team manages the underlying hosting infrastructure." Self-Hosted: "Maintain control of your own infrastructure while continuing to benefit from SfD's comprehensive software" and dedicated support. Neither option names an operating system, a minimum spec, or a database engine. The Downloads page that used to list a Firebird utility alongside the installer is gone too; the site now publishes dated release notes instead (the latest consulted was numbered in the v6.6.26 series).

That is a genuine gap in what we can tell you, not a decision we are making on their behalf. **We can no longer confirm that Systems for Dentists requires Windows**, which was a load-bearing claim in the first version of this comparison. It is possible the underlying product is unchanged and they simply stopped publishing the detail; it is possible "Self-Hosted" now covers more than a Windows box in a cupboard. Ask them directly before assuming either way.

Their public status page is a plus worth naming: it discloses incidents rather than hiding them, including a cloud-hosting outage on 25–26 November 2026 that affected ten hosted customers, and a tablet update issue on 11 November 2026. Neither page states an uptime figure, ISO 27001 status, Cyber Essentials or NHS Data Security and Protection Toolkit status, so those remain things to ask for directly.

Remote support runs through the same support line, 0191 500 6789 (helpdesk@sfd.support); for anything stopping a practice from seeing patients, their current guidance is to call rather than raise a ticket.

![Dentalpin periodontal chart with six sites recorded per tooth](/screenshots/periodontogram.png)

*Periodontal charting in Dentalpin, with the six sites per tooth.*

## What Dentalpin is

Open source dental practice management software. You download the code, install it where you like (your server, whichever cloud provider you choose) and pay no licence per surgery, per dentist or per patient.

Odontogram, periodontal charting, schedule, clinical records, treatment plans, quotes with digital signature, invoicing, payments, recalls and reports, on PostgreSQL, in any modern browser, on Windows, macOS or Linux. Plus an AI assistant that runs tasks against your real data while respecting each user's permissions.

It is much younger. It stores x-rays in the patient record but bridges to no imaging system, its patient portal is listed on our own site as coming soon rather than shipped, and it does no NHS claim submission at all. That matters, and we come back to it.

## Side by side

Only verifiable rows. Where nothing is published, or we could no longer confirm a claim from before, the row says so.

| | Systems for Dentists | Dentalpin |
|---|---|---|
| Model | Commercial licence and support | Open source (BSL 1.1, Apache 2.0 after 4 years) |
| NHS transmissions, per nation | ✓ England, Scotland, Wales, Isle of Man | ✗ Nothing |
| Patient portal | ✓ Booking, payments, plan acceptance | ✗ Listed as coming soon |
| Integrations | ✓ 68 named, 43 for imaging | ✗ None |
| Years in market | ✓ Trading since 1987 | ✗ Since 2026 |
| Published support line | ✓ Phone, named for urgent issues | ✗ Telegram and GitHub |
| Staffed migration/onboarding | ✓ Five-stage onboarding, incl. test data conversion | ~ Self-service import tool |
| Hosting hardware requirements | ~ Not published for either Cloud Hosted or Self-Hosted | ✓ Any Docker host, documented |
| Incident/status transparency | ✓ Public status page with dated incidents | ~ Not yet published |
| Published price | ✗ No pricing page exists | ✓ £0, everything included |
| Source code | ✗ Not available | ✓ Published on GitHub |
| API documentation | ✗ Not on any page consulted | ✓ Full REST, OpenAPI |
| Customer contract | ✗ Not published, issued during onboarding | ✓ Licence published |
| Install base | ✗ No figure published at all | ✗ Very few so far |

Several of those rows deserve the detail behind them.

## What Systems for Dentists does not publish

**A price.** The site's sitemap lists 40 URLs and none of them is a pricing page; `/pricing.html`, which used to redirect to a Features page, now returns a plain 404. Every route through the site still ends at "Book a Demo".

**Any hardware or technical requirement.** Neither the Cloud Hosted nor the Self-Hosted description on the deployment page names an operating system, a minimum spec, or a database engine. This is new since our last check, when four separate specification lists named Windows throughout.

**A customer contract.** The Terms & Conditions page still governs use of the website only. The service agreement exists, because onboarding still runs through a five-stage process starting with planning and data validation, but it is not on the open web, so contract length, notice period, what happens to your data on the way out, and any SLA terms are all things to ask for in writing before you sign.

**An uptime figure, or any certification.** The public status page discloses incidents, which is a genuine improvement in transparency, but it states no availability percentage, no ISO 27001, no Cyber Essentials and no NHS Data Security and Protection Toolkit status. For a product sold to NHS Trusts that is the first thing to ask their sales team, and the answer may well be good.

**An install base, at all.** Earlier this year the figure was "thousands of dental professionals", with "2 or 200 practices" and "50+ location groups" describing the range they serve. None of those figures, or any replacement for them, appears on the current site.

**API documentation.** No developer documentation, endpoint list or integration guide appears anywhere on the site we could find, and we could not locate a current page making the HL7 FHIR or NHS-systems-integration claim this comparison previously cited.

## Choose Systems for Dentists if

This is not a formality. For a large share of UK practices, these are decisive.

- **You do NHS dentistry.** Per-nation transmission and claim handling across England, Scotland, Wales and the Isle of Man. We do none of it, and no amount of open source makes up for a claim you cannot submit.
- **You want a phone number for urgent issues.** 0191 500 6789, with guidance to call directly rather than wait on a ticket when it's stopping you seeing patients. We have Telegram and GitHub issues.
- **You want someone else to run the migration.** A five-stage onboarding covering planning, data validation with test conversions, personalisation to how your practice works, training online or on-site, and a dedicated post-launch team. We have a self-service import tool.
- **You take intraoral x-rays, or use any of a long list of other clinical tools.** 68 named integrations, 43 of them imaging systems. We store images in the record and integrate with none of them.
- **You want a patient portal today.** Booking, payments and plan acceptance, ready made. Ours is still on the coming soon list.
- **You want incident transparency.** Their public status page names outages as they happen. We have nothing like it yet.

## Choose Dentalpin if

- **You are wholly private.** Everything above about the NHS stops applying, and the question becomes who holds the records and what you pay as the practice grows.
- **You want to know the price before the demo call.** Ours is published and it is zero. Theirs is a conversation, still.
- **You need to know exactly what you're running.** Their current site names no operating system for either hosting option, so we can no longer tell you whether a Self-Hosted install still means a Windows box — ask them directly before assuming either way. Ours runs in a browser, on whatever the machine already is.
- **You want to read the code that stores clinical records.** It is on GitHub, and so is the licence.
- **You want to integrate and automate.** A documented REST API with an OpenAPI schema, rather than a partner list with no public documentation.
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

Systems for Dentists does this for you instead, which for most practices is the better trade. Their demo form still asks which software you run today, with the same list of systems it offered before: Bridge-IT, Carestream R4, Carestream Sensei, Dentsys Edge, DO-IT, iSmile, Orthotrac, OrthoBridge, Pearl, SOE Dentally and SOE Exact. They publish no price and no timeline for the conversion, so ask for both.

## The honest read

For a practice doing NHS work in the UK, Systems for Dentists is the sensible choice today and this comparison is not going to pretend otherwise. Per-nation transmission handling and UDA-style contract workflows are years of unglamorous work that nobody enjoys, they are the daily reality of the job, and we have not done them.

What we would push back on is the framing that the rest follows from it. A price you can only get on a call, a contract that is not on the open web, and a rebuilt site that names two hosting options but no technical detail behind either one are decisions, not consequences of doing NHS dentistry well.

Dentalpin is the other bet: that the software holding a practice's clinical records should be readable and ownable by that practice, price included. It is younger and it shows. You can [see what it costs](/en/pricing/), [try the demo](https://demo.dentalpin.com) without installing anything, or [stand it up on your own server in three minutes](/en/blog/install-dentalpin-in-three-minutes/) and judge it yourself.

## Sources

All consulted on 11 September 2026, and substantially re-checked on 2 January 2027, when we found sfd.co had been rebuilt with a new URL structure since our last visit: several claims below (the "Big Three"/"longest-running" lines, the install-base figures, the Windows-only hardware specs, the Winflector onboarding step, the ten-system imaging list, and the NHS Trusts page's PAS/EPR/HL7 FHIR claim) no longer appear anywhere on the rebuilt site and have been removed rather than updated.

- [Systems for Dentists home page](https://www.sfd.co/): "The Complete Practice Management Software for Modern Dentistry", "Supporting UK dentistry since 1987", the Cloud Hosting card, and the support phone number and hours.
- [Company, about us](https://www.sfd.co/company/about): "Founded in Newcastle upon Tyne in 1987", "nearly 40 years developing and supporting practice management software", the Quorum Business Park trading address, and the absence of any install-base or customer-count figure.
- [Product, key features](https://www.sfd.co/product/key-features): the NHS per-nation wording, periodontal charting, patient portal and templated-notes descriptions.
- [Product, solutions](https://www.sfd.co/product/solutions): the "Flexible Deployment" section, the Cloud Hosted and Self-Hosted wording, and the absence of any hardware or operating-system detail.
- [Product, integrations](https://www.sfd.co/product/integrations): the 68 named integrations across digital imaging, clinical tools, payments, CRM, referrals, reporting and patient communications.
- [Product, onboarding](https://www.sfd.co/product/onboarding): the five-stage onboarding process (Planning & Preparation, Data Validation, Personalisation, Training & Go-Live, Post-Launch Support), and the absence of any Winflector, licence or Direct Debit Mandate wording.
- [Company, terms](https://www.sfd.co/company/terms): registered office in Cheltenham, company number 02199244, and the website-only scope.
- [Company, privacy](https://www.sfd.co/company/privacy): reference to UK GDPR and PECR rather than the Data Protection Act 1998, no subject-access fee stated, and a one-month response commitment.
- [Support, contact](https://www.sfd.co/support/contact): the support phone number and the call-rather-than-ticket guidance for urgent issues.
- [Support, status](https://www.sfd.co/support/status): the public incident log, including the 25–26 November 2026 cloud outage affecting ten hosted customers.
- [Sitemap](https://www.sfd.co/sitemap.xml): the current 40-URL site structure and the absence of any pricing URL.
- [Product, book a demo](https://www.sfd.co/product/book-a-demo): the "Current Software" dropdown naming Bridge-IT, Carestream R4, Carestream Sensei, Dentsys Edge, DO-IT, iSmile, Orthotrac, OrthoBridge, Pearl, SOE Dentally and SOE Exact.
- [Dentalpin licence](https://github.com/martinezsalmeron/dentalpin/blob/main/LICENSE) and [source code](https://github.com/martinezsalmeron/dentalpin).

Two checks worth stating: `sfd.co/pricing.html` now returns a 404, and no URL in the current sitemap is a pricing page; and no uptime figure, ISO certification, Cyber Essentials or NHS Data Security and Protection Toolkit status appears on any page consulted, including the new public status page.

Something wrong or out of date here? [Tell us](https://github.com/martinezsalmeron/dentalpin/discussions) and we will fix it. That goes for Systems for Dentists too.
