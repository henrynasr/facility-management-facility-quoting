# Facility Management quoting

An automation for a facility management company. A technician on site answers a 2-minute form on his phone, and the system turns his answers into a correctly priced quote. The account manager checks the quote on a private website and sends it to the client as a PDF. The manager follows margins, money won and lost quotes on a live dashboard.

Case study built for a fictional company, live since November 2026, tested end to end and loaded with 6 months of made-up history for demos. Built with **n8n**, **Supabase**, **Gmail** and **Cloudflare**.

---

## The problem

**About 450 hours gained per month.**

The company writes about 300 quotes a month. Technicians' site reports arrive late and incomplete, so the account manager calls them back. The same job gets a different price depending on who writes the quote. Margins slipped twice in a year without anyone noticing in time. Old quotes cannot be searched, so nobody can say which jobs are won or lost, or why.

## What it does

```mermaid
flowchart LR
    A[Account manager<br/>creates the job] --> B[Technician gets a link<br/>by email]
    B --> C[2-minute form<br/>on his phone]
    C --> D[Quote built from<br/>the price list]
    D --> E[Account manager<br/>checks and validates]
    E --> F[PDF quote emailed<br/>to the client]
    F --> G{Client answer}
    G -- accepted --> H[Accepted]
    G -- refused --> I[Refused, with reason]
    G -- negotiates --> J[New version sent]
    J --> G
    G -- no answer in 30 days --> K[Expired]
```

1. **The account manager creates the job** on the website: client, site, problem, technician. The technician receives a personal link by email, valid 7 days.
2. **The technician answers on his phone** in 1 to 2 minutes: what he found, job type (door, plumbing leak, electrical fault, lighting, air conditioning, other), urgency, hours, number of technicians, photos, and a few questions specific to the job type.
3. **The quote is built at once** from the company's price list and job templates: parts, labour (hours x technicians x hourly rate) and transport, at the company's target margin. Nothing is priced by AI. Any answer typed as free text ("Other", a custom time) leaves its line blank, marked "needs your input", and the quote cannot be validated until the account manager fills it.
4. **The account manager receives a "Quote ready" email**, opens the quote on the website, adjusts lines from the price list, and validates. A margin outside 25-35%, or a total above the client's spending limit, asks the account manager to confirm first.
5. **The client receives the quote as a PDF** from the company's shared mailbox.
6. **The account manager records the client's answer**: accepted, refused (with the reason and the price the client wanted), or a new cheaper version when the client negotiates. A quote with no answer after 30 days counts as expired.

The website lists every quote in four tabs (Waiting, Sent, Accepted, Refused) with one search bar. An account manager can also write a quote by hand, without a technician's visit.

### Example from the tests

A technician reports an interior wood door needing a new lock and closer, 1 hour, 1 technician. The quote is built at **$373.08** at 35% margin: lock $100, closer $130.77, consumables $12.31, labour $85, transport $45. The account manager validates it, the client receives the PDF and accepts.

## The manager's dashboard

The manager (and only the manager) sees a Dashboard page on the website, refreshed every minute:

- **Big numbers:** work won, its cost, gross margin, win rate, quotes sent, office time from the technician's form to the quote sent.
- **Trends** of work won and margin, week by week or month by month.
- **From job to answer:** how many jobs got a form, a quote, an answer.
- **Margins:** every quote sent outside 25-35%, each one linked to its quote.
- **Lost quotes:** refused and expired, the reasons, and the average gap with the price the client wanted.
- **Renegotiated quotes** and the average discount given.
- **Per account manager and per job type.**
- **Speed** in working hours (Monday-Friday, 08:00-18:00), nights and weekends left out.
- **Emails** received in the company's shared mailbox: emails per day, the share of noise (newsletters, spam...), and how many each team received at each urgency. These numbers come from the company's [email triage system](https://github.com/henrynasr/facility-management-email-triage).

Any two periods can be compared on the same page (this month against last month, this year against last year). Hovering on any bar or line shows its number. The page downloads as a PDF or as an Excel file with one row per quote and one row per email (never the email's text).

## The manager's settings

The manager (and only the manager) also has a Settings page, so the numbers and wording that run the system can be changed without a developer. Six sections, each with its own Save button; nothing is saved until the manager presses Save:

- **Margins:** the lowest, target and highest margin, and when a quote's hours are flagged as too far from the standard time.
- **Working hours:** working days, opening and closing time, time zone, and the company's public holidays. The same hours are sent to the email triage system, so both systems agree. Holidays do not count as working time in the Dashboard's speed numbers.
- **Emails and wording:** the company name, the emails sent to technicians, account managers and clients, the confirmation pop-ups, and the reasons offered when a client refuses. Each text shows which {words} the system may fill in and a preview.
- **Clean-up and links:** how long links, quotes, photos and PDFs are kept or valid.
- **Staff:** add a person, change a name, role or team, switch someone off. Nobody is deleted, and there is always at least one manager.
- **Trades and rates:** the hourly labour rate and the transport fee of each trade.

The database checks every value before it is saved (for example the lowest margin can never be above the highest). Every change is written to a history with who changed it, when, and the old and new value, and any value change can be restored in one click. Quotes already made keep their prices; new quotes use the new settings.

## Built for the real world

- **Prices are never invented.** Every price comes from the company's price list; the price list, job templates and margin rules live in the database, not in the workflows.
- **Nothing is saved before Validate.** An account manager's edits stay on the page until they validate; closing the page throws them away.
- **The client only ever has one version.** A new version replaces the old one; the old one is kept in the history.
- **Private access.** The website asks for an email code; only people on the staff list get in. The technician's link works once, for 7 days.
- **Monitored.** Any failure sends a phone alert to the person who runs the system.
- **Privacy.** Photos and PDFs are deleted 30 days after a quote is closed; the quote's lines, prices and answers are kept.
- **Searchable history.** Every quote is marked as made by the system, made by hand or imported, so old quotes can be added later.

## How it is built

- 15 n8n workflows: 2 for the technician's link and form; 12 behind the website (quote list, new job, quote page, validate, send, client answer, drop a new version, delete, blank quote, dashboard, settings read, settings save); 1 nightly clean-up of photos and PDFs.
- A Supabase (Postgres) database holding jobs, technicians' answers, photos, quotes, every version and every client answer. All pricing and dashboard maths run in the database, never in the workflows.
- Two web pages hosted on Cloudflare: the technician's form and the account managers' website, which also makes the PDF.

The source files are kept in a private repository.

## Contact

Henry Nasr, automation builder: [linkedin.com/in/henry-nasr](https://www.linkedin.com/in/henry-nasr)
