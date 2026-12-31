# PRD: Sunrise Solar Website and CRM

**Client:** Kamran Ahmed, Sunrise Solar, Lahore | **Timeline:** 2 weeks from kickoff | **Budget:** free plans wherever possible

## Goal
Give Sunrise Solar a professional website that collects quote requests, and one place to track every lead so none are lost. **If time runs short, the website and quote form launch first.**

## Users
- **Visitors:** home and small business owners in Lahore, mostly on phones.
- **Owner:** Kamran, the only CRM login. Sales team logins may come later.

## Sitemap
Every public page exists in English and Urdu, and shares a header (logo, menu, language switch, "Get a free quote" button), a footer (phone, email, address, hours) and a WhatsApp button.

| Page | What is on it |
|---|---|
| **Home** | Headline and quote button, key facts (6 years, 300+ systems), services summary, how it works, photos of past installs, reviews (if supplied) |
| **Services** | Home systems (3-15 kW), commercial systems, net metering paperwork, battery backup, cleaning and maintenance; quote button after each |
| **About** | Company story, Kamran and the team of 8, areas served, more install photos |
| **Contact** | "Get a free quote" form, phone, WhatsApp, email, address with map link, working hours |
| **CRM** (private) | Login, Dashboard, Leads List, Lead Details; not linked from the public menu |

## Part 1: Website Features
- English/Urdu switch, with right-to-left layout for Urdu
- "Get a free quote" form: name, phone, email (optional), city area, system size (not sure / 3-5 kW / 6-10 kW / 10 kW+), message
- Required-field and phone checks, spam protection, clear success and error messages
- WhatsApp button on every page
- Email to Kamran for each new enquiry

## Part 2: CRM Features
- Secure owner login
- All leads in one list, with filter by status
- Add phone, WhatsApp and Facebook leads by hand, with source
- Status: new, contacted, site visit, quote sent, won, lost
- Notes and a follow-up date on each lead
- Edit or delete a lead, with a confirmation before deleting
- Dashboard: leads this week, total won, leads by status, follow-ups due today or overdue
- Download all leads as CSV

## CRM Screens
The CRM is in English and works on phones. Urdu typed by customers displays correctly.

| Screen | What is on it |
|---|---|
| **Login** | Email, password, "Forgot password" link, clear error message; no public sign-up |
| **Dashboard** (opens after login) | Leads this week, total won, leads by status, follow-ups due today or overdue; each links to the matching leads |
| **Leads List** | Name, phone, area, system size, source, status, follow-up date, date received; newest first; status filter, "Add lead" and "Download CSV" buttons |
| **Lead Details** | All enquiry details, call and WhatsApp buttons, status dropdown, follow-up date, dated notes, Save and Delete buttons |

### CRM Rules
- **Leads this week:** received Monday to Sunday, Lahore time, from any source.
- **Total won:** all leads currently marked "won", since launch.
- **New leads:** website leads start as "new" with source "website"; hand-added leads need a name, phone and source.
- **Overdue:** follow-up date has passed and the lead is not won or lost.
- **Repeat enquiries:** saved as a new lead and marked "same phone number"; never merged or rejected.
- **CSV:** always exports all leads with every field, including notes.

## Out of Scope
Online payments, customer accounts, solar calculator, blog, WhatsApp or Facebook integration, team logins, reminder emails, importing old notebook leads, mobile app.

## Tech
- **Frontend:** mobile-first plain HTML, CSS and JavaScript (no framework, no build step)
- **Backend:** Supabase for database, login and an Edge Function that triggers emails through an email service
- **Security:** Row Level Security on; visitors can only submit leads, only Kamran can read or edit them; no secret keys in the browser (secrets go in `.env.local` and Vercel's environment variables)
- **Hosting:** Vercel, on a free web address until a domain is bought (see Costs)

## Timeline
| Days | Work | Kamran's part |
|---|---|---|
| 1-3 | Page designs, database, draft English and Urdu text | Send all content by day 3 |
| 4-7 | Build website and quote form | Approve text by day 6 |
| 8-11 | Build CRM, email alerts, CSV | Review website by day 9 |
| 12-14 | Testing, fixes, walkthrough, launch | Final approval on day 13 |

- Two rounds of changes are included. Later changes are quoted separately.
- Late content or approvals move the launch by the same number of days.
- If photos or reviews are missing, those sections are hidden at launch. No fake reviews or photos.

## Costs, Ownership and Support
- **Hosting:** Vercel's free plan does not cover business sites. Before launch, Kamran approves either the paid Pro plan or another host that allows business use for free.
- **Domain:** recommended before launch. Without one, email alerts run in test mode and reach only the email service account's own address.
- **Database:** free Supabase projects pause after a week of low activity, so a small daily automatic request keeps it active.
- **Ownership:** all accounts, code and data belong to Kamran and are opened in his name. The developer has access only while working on the project.
- **Support:** 14 days of free bug fixes after launch. New features are quoted separately.
- **Backup:** Kamran downloads the CSV once a week.

## Content Checklist (Kamran to send by day 3)
**Brand and photos**
- [ ] Logo (SVG or large PNG) and brand colors, if any
- [ ] 10-15 photos of past installs, with area and system size, and customers' permission to show them
- [ ] Photo of Kamran and the team

**Contact details**
- [ ] Phone number and WhatsApp number
- [ ] Public email address, and the email that should receive enquiry alerts
- [ ] Full office address and Google Maps link
- [ ] Working hours confirmed (Monday to Saturday, 10 am to 7 pm)
- [ ] Facebook page link

**Wording**
- [ ] Short company story and what makes Sunrise Solar different
- [ ] Details for each service: what is included, brands used, warranty
- [ ] Areas of Lahore served
- [ ] Key facts confirmed (6 years, 300+ systems)
- [ ] 3-5 customer reviews, with permission to use names
- [ ] Approval of the English and Urdu text we draft (by day 6)

## Definition of Done
- [ ] All 4 public pages are live in English and Urdu
- [ ] Pages work at 360 px width with no sideways scrolling
- [ ] Home page scores 90+ on Lighthouse mobile performance
- [ ] A test enquiry appears in the CRM and emails Kamran within 1 minute
- [ ] WhatsApp button opens the correct number on every page
- [ ] Logged-out users cannot open the CRM or read any lead data
- [ ] Kamran can add a lead, change its status, write notes and set a follow-up
- [ ] Dashboard numbers match the leads list and follow the CRM Rules
- [ ] CSV contains every lead and shows Urdu text correctly in Excel
- [ ] Hosting plan is approved and allows business use
- [ ] All accounts are in Kamran's name, and he can log in to each
- [ ] Kamran has approved all content and completed a walkthrough
