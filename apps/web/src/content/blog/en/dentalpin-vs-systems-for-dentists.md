---
title: "Dentalpin vs Systems for Dentists: nearly 40 years of NHS work, cloud or self-hosted"
description: "Systems for Dentists now offers cloud or self-hosted deployment and publishes no price. Sourced from their own pages, September and December 2026."
pubDate: 2026-09-11
updatedDate: 2026-12-26
tags: [comparison, systems-for-dentists, uk, nhs, dental-software]
---

Systems for Dentists puts 1987 in its own history and the NHS in the middle of its product, where most of this industry treats NHS work as a feature. The company rebuilt its website between our first visit and this recheck, and the rebuild itself is a data point: gone are the old hardware specification pages that named Windows on every server and workstation, replaced by a "Cloud Hosted or Self-Hosted" choice with no technical detail behind either option.

We make Dentalpin, so we are not neutral. What we can be is accurate.

> **How this comparison is sourced.** Every claim about Systems for Dentists below comes from a page they publish themselves at sfd.co, listed with the date consulted at the end. No aggregator blogs and no review sites. There is a section on when they are the better choice, and for an NHS practice in England or Wales it is a very short argument.

## In thirty seconds

**Systems for Dentists** is a Newcastle company with, by its own account, "nearly 40 years developing and supporting practice management software" for UK dentistry. It ships NHS transmission and claim handling for England, Scotland, Wales and the Isle of Man, a patient portal with online payments, periodontal charting with BPE scoring, and dozens of named imaging and clinical-tool integrations. It answers a published phone number on weekdays, and it now offers both cloud-hosted and self-hosted deployment, though it publishes no technical detail behind either.

**Dentalpin** is open source and costs nothing to license: no fee per surgery, per dentist or per patient, the code published, the records on hardware you choose. In exchange it is from 2026, somebody has to own the server, it bridges to no imaging system, and it submits nothing to the NHS.

The question that decides between them is whether you do NHS dentistry. If you do, this comparison is over on the first row of the table, and the rest of it is for your private-only colleagues.

![Dentalpin home screen showing today's appointments, who is in the practice, overdue payments and recent patients](/screenshots/home.png)

*Dentalpin's home screen, with the demo data the installation ships with.*

## What Systems for Dentists is

A practice management system published by Systems for Dentists Limited, trading from Principal House, Back Grove Avenue, Gosforth, Newcastle-Upon-Tyne. Their terms page gives the registered office as Rosehill, New Barn Lane, Cheltenham, GL52 3LZ and the company registration number as 02199244, registered in England and Wales.

The company history is now told by year rather than by marketing label: "Founded in Newcastle upon Tyne in 1987", with "nearly 40 years developing and supporting practice management software" for UK dentistry. The claims to be "one of the UK's Big Three" and "the UK's longest-running" DPMS provider, both present when we first checked this comparison, no longer appear anywhere we could find on the site.

The NHS side is where the depth is, described per nation rather than as a single badge:

- **NHS England**: "Efficient NHS England transmission and claim handling."
- **NHS Scotland**: "Reliable support for Scottish NHS workflows and submissions."
- **NHS Wales**: "Integrated Welsh transmission support built into your workflow."
- **NHS Isle of Man**: "Connected Isle of Man dental transmission management."

Neither UDA nor FP17 is named on the current pages, where both appeared explicitly when we first checked. That may be a simplification of the marketing copy rather than a change to the product underneath it, so if UDA forecasting and FP17 handling specifically matter to your practice, confirm them are still there by name before you rely on this summary.

Around that sits a broad clinical and front-desk product. The patient portal does online booking and appointment control, account and payment management through Clover or Stripe, patient-managed personal details, and digital review and acceptance of treatment plans. Periodontal charting records BPE scores and full pocket charts and tracks change between visits. Clinical notes are "templated notes that keep records consistent and complete across every clinician"; the line we previously quoted about same-day editing of notes no longer appears on any page we could find, so we no longer assert anything about when a note stops being editable.

Imaging and clinical-tool integrations have grown substantially since we first looked. The current integrations page names over 40 digital imaging systems (including Carestream, Dexis, Schick, Digora, DBSWIN, Sidexis, iTero and KaVo among them), plus a separate list of clinical tools that includes Florida Probe, Dragon Dictate, Dental Monitoring and Blue Sky Plan. Card payments run through Clover or Stripe, with Stripe marked as in development on some deployments.

### What runs it

The old hardware specification pages are gone. Where the site once published exact server and workstation requirements naming Windows throughout, it now offers a choice framed only in general terms: **Cloud Hosted**, where "our team manages the underlying hosting infrastructure", or **Self-Hosted**, where the practice "maintains control of your own infrastructure" and still gets SfD's software and support. Neither option states an operating system, a minimum specification, or a database engine anywhere we could find, and the Downloads page that used to list a release build and offer Firebird, WebView2 and Visual C++ utilities no longer exists in that form.

> **We can no longer confirm this is a Windows-only product.** When we first checked this comparison, sfd.co's own tech requirements and downloads pages named Windows on every server and workstation and offered Firebird, a database engine, as a utility beside the installer. Those specific pages are gone. The current site's "Cloud Hosted" and "Self-Hosted" framing may mean the underlying architecture is unchanged and simply no longer documented in public, or it may mean something has genuinely changed about how the product is delivered. Either way, ask them directly before assuming anything about the client machine or server your practice would need.

Release notes are now published individually rather than as a single Downloads page. The latest we found, dated 17 December 2026, is version 6.26.12.2, so the product is still on its "V6" line.

Onboarding is now described as five stages — Planning & Preparation, Data Validation, Personalisation, Training & Go-Live, and Post-Launch Support — without the specific step-by-step list we quoted before, which included installing a named remote-access tool and issuing an SLA and Direct Debit Mandate. We cannot confirm those specific steps still happen, only that the five-stage shape above is what the current page describes.

Remote support still runs through LogMeIn Rescue, with a six-digit pin from a technician, unchanged from our first visit.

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
| NHS transmissions and claims | ✓ England, Scotland, Wales, Isle of Man | ✗ Nothing |
| Patient portal | ✓ Booking, forms, payments, plan approval | ✗ Listed as coming soon |
| Imaging and clinical-tool integrations | ✓ Dozens of named systems | ✗ None |
| Years in market | ✓ Founded 1987 | ✗ Since 2026 |
| Published support line and hours | ✓ Phone, Mon to Fri | ✗ Telegram and GitHub |
| Staffed migration | ✓ Five-stage onboarding programme | ~ Self-service import tool |
| Deployment | ~ Cloud-hosted or self-hosted, no technical detail published | ✓ Any Docker host, documented |
| Database | ✗ Not published | ✓ PostgreSQL, documented |
| Published price | ✗ No pricing page exists | ✓ £0, everything included |
| Source code | ✗ Not available | ✓ Published on GitHub |
| API documentation | ✗ Not on any page consulted | ✓ Full REST, OpenAPI |
| Customer contract | ✗ Not published, issued during onboarding | ✓ Licence published |
| Uptime or certification | ✗ Status page lists incidents, no figure or certification | ✗ Not published either |

Several of those rows deserve the detail behind them.

## What Systems for Dentists does not publish

**A price.** The current sitemap lists 40 URLs and none of them is a pricing page; no figure appears on any page consulted, and `/pricing.html` now returns a 404 rather than redirecting anywhere. Every route through the site ends at "Book a Demo".

**A customer contract.** No terms of service for the software itself are published; the Terms & Conditions page governs use of the website only. The service agreement presumably still exists, but contract length, notice period, what happens to your data on the way out, and the terms of any SLA are all things to ask for in writing before you sign.

**An uptime figure, or any certification.** The status page tracks service-wide incidents but states no availability percentage, and no ISO 27001, Cyber Essentials or NHS Data Security and Protection Toolkit status appears on any page consulted. For a product sold to NHS Trusts that is the first thing to ask their sales team, and the answer may well be good.

**Where hosted data lives.** The current privacy policy is explicit about what it does not cover: "This policy does not cover patient or practice data processed within SfD software on behalf of dental practices", stating instead that the practice is the data controller and SfD the processor under the customer agreement. That is a clearer statement of scope than before — when we first checked, the same policy cited the superseded Data Protection Act 1998 and a £10 subject access fee, both now gone in favour of plain "UK GDPR" language — but it still does not say where cloud-hosted clinical data is physically stored.

**An install base.** The figure we previously quoted, "thousands of dental professionals", no longer appears on the pages we checked, and neither does the "2 or 200 practices" / "50+ location groups" range for dental groups. No install-base figure of any kind is published now.

**API documentation.** No developer documentation, endpoint list or integration guide appears anywhere on the site, and the NHS-systems interoperability claim ("HL7 FHIR compliant") we previously quoted from an NHS Trusts page no longer appears on the version of that content we could find.

## Choose Systems for Dentists if

This is not a formality. For a large share of UK practices, these are decisive.

- **You do NHS dentistry.** Transmission and claim handling for England, Scotland, Wales and the Isle of Man, built by a company that has been doing this since 1987. We do none of it, and no amount of open source makes up for a claim you cannot submit.
- **You want a phone number and named hours.** Support on 0191 500 6789, Monday to Thursday 08:30 to 17:30 and Friday to 17:00. We have Telegram and GitHub issues.
- **You want someone else to run the switch.** A five-stage onboarding programme — planning, data validation, personalisation, training and go-live, and post-launch support — rather than a tool you drive yourself.
- **You take intraoral x-rays or use other dental clinical tools.** Dozens of named imaging and clinical-tool integrations, covering a far wider range than most vendors publish. We store images in the record and integrate with none of them.
- **You want a patient portal today.** Booking, forms, payments and plan approval, ready made. Ours is still on the coming soon list.
- **You do not want to think about server architecture at all.** Cloud-hosted means SfD runs the infrastructure for you.

## Choose Dentalpin if

- **You are wholly private.** Everything above about the NHS stops applying, and the question becomes who holds the records and what you pay as the practice grows.
- **You want to know the price before the demo call.** Ours is published and it is zero. Theirs is a conversation.
- **You want to know exactly what you're running.** Our architecture — PostgreSQL, Docker, a browser-based client — is documented. We could not confirm what sits behind either of SfD's "Cloud Hosted" or "Self-Hosted" options.
- **You want to read the code that stores clinical records.** It is on GitHub, and so is the licence.
- **You want to integrate and automate.** A documented REST API with an OpenAPI schema, rather than a page with no developer documentation at all.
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

Systems for Dentists does this for you instead, which for most practices is the better trade. Their demo form still asks which software you run today, with the same named list we found on our first visit: Bridge-IT, Carestream R4, Carestream Sensei, Dentsys Edge, DO-IT, iSmile, Orthotrac, OrthoBridge, Pearl, SOE Dentally and SOE Exact. They publish no price and no timeline for the conversion, so ask for both.

## The honest read

For a practice doing NHS work in the UK, Systems for Dentists is the sensible choice today and this comparison is not going to pretend otherwise. Transmissions and claim handling across four nations are years of unglamorous work that nobody enjoys, they are the daily reality of the job, and we have not done them.

What we would push back on is the framing that the rest follows from it. A price you can only get on a call and a contract that is not on the open web are decisions, not consequences of doing NHS dentistry well. We would also note, in fairness, that the company has cleaned up a few things since we first wrote this: the privacy policy no longer cites a superseded data protection statute, and the marketing claims to being one of a "Big Three" are gone along with the specific hardware requirements that made this product look more dated than, on a fresh look, it necessarily is.

Dentalpin is the other bet: that the software holding a practice's clinical records should be readable and ownable by that practice, price included. It is younger and it shows. You can [see what it costs](/en/pricing/), [try the demo](https://demo.dentalpin.com) without installing anything, or [stand it up on your own server in three minutes](/en/blog/install-dentalpin-in-three-minutes/) and judge it yourself.

## Sources

Consulted on 11 September 2026, and substantially re-checked on 26 December 2026, when we found sfd.co had been rebuilt: new URL structure, no more "Big Three" or "longest-running" claims, no published hardware or tech requirements, no Downloads page with version/Firebird utilities, a far longer imaging and clinical-tool integration list, per-nation rather than UDA/FP17-named NHS wording, a five-stage onboarding description replacing the old step list, an updated privacy policy with no 1998 Act reference, and no "2 or 200 practices" dental-groups figure or customer-price testimonials. Everything below reflects the 26 December 2026 state unless marked otherwise.

- [Systems for Dentists home page](https://www.sfd.co/): "The Complete Practice Management Software for Modern Dentistry", "Supporting UK dentistry since 1987", support phone and hours, and no install-base figure.
- [Key features](https://www.sfd.co/product/key-features): the per-nation NHS wording, the patient portal features, periodontal charting and BPE, the templated clinical-notes wording, and Clover/Stripe payments.
- [Solutions](https://www.sfd.co/product/solutions): the "Cloud Hosted" and "Self-Hosted" deployment framing, with no hardware or OS detail for either.
- [Product integrations](https://www.sfd.co/product/integrations): the 40+ named digital imaging systems and the separate clinical-tools, payments, CRM, referrals, reporting and telephony integration lists.
- [Onboarding](https://www.sfd.co/product/onboarding): the five stages — Planning & Preparation, Data Validation, Personalisation, Training & Go-Live, Post-Launch Support.
- [Book a demo](https://www.sfd.co/product/book-a-demo): the "Current Software" dropdown naming Bridge-IT, Carestream R4, Carestream Sensei, Dentsys Edge, Do-IT, iSmile, Orthotrac, OrthoBridge, Pearl, SOE Dentally and SOE Exact.
- [Release notes, v6.26.12.2](https://www.sfd.co/updates/release-notes/v6-6-26-12-2): version 6.26.12.2, released 17 December 2026.
- [Company: about](https://www.sfd.co/company/about): "Founded in Newcastle upon Tyne in 1987", "nearly 40 years developing and supporting practice management software", no market-position or install-base claim.
- [Company: terms](https://www.sfd.co/company/terms) (also at the legacy URL [terms-conditions.html](https://www.sfd.co/terms-conditions.html)): registered office in Cheltenham, company number 02199244, and the website-only scope.
- [Company: privacy](https://www.sfd.co/company/privacy): "UK GDPR" throughout, no Data Protection Act 1998 or £10 fee, the explicit statement that the policy "does not cover patient or practice data processed within SfD software", and website hosting "on SfD-managed servers in the UK".
- [Support: status](https://www.sfd.co/support/status): the incident log, with no uptime figure or certification.
- [Support: software support](https://www.sfd.co/support/software-support): support phone 0191 500 6789, email helpdesk@sfd.support, and the Monday–Thursday/Friday hours.
- [Support: remote support](https://www.sfd.co/connect-to-technician.html): LogMeIn Rescue remote support, unchanged.
- [Dentalpin licence](https://github.com/martinezsalmeron/dentalpin/blob/main/LICENSE) and [source code](https://github.com/martinezsalmeron/dentalpin).

The pages we relied on in September 2026 for the old hardware specifications, the Downloads page, the dental-groups scale figures and the customer-price testimonials no longer show that content at the URLs we originally cited, and we could not locate equivalents elsewhere on the site, so every one of those claims has been removed rather than updated.

Something wrong or out of date here? [Tell us](https://github.com/martinezsalmeron/dentalpin/discussions) and we will fix it. That goes for Systems for Dentists too.
