# Facility Management quoting

**From a technician's visit to a priced quote in the client's inbox, without retyping anything.**

A technician on site answers a 2-minute form on their phone. The system builds a priced quote from the company's price list. An account manager checks it on a private website and sends it to the client as a PDF. The manager follows margins, work won and lost quotes on a live dashboard.

Case study built for a fictional company, live since November 2026, tested end to end and loaded with 6 months of made-up history for demos. **All data in the screenshots is made up.** Built with **n8n**, **Supabase**, **Gmail** and **Cloudflare**.

![The manager's dashboard: work won, cost, gross margin, win rate and quotes sent, compared with the period before](screenshots/dashboard-big-numbers.webp)

---

## The problem

The company writes about 300 quotes a month, and each one is slow handwork:

- Technicians' site reports arrive late and incomplete, so the account manager calls them back.
- The same job gets a different price depending on who writes the quote.
- Margins slipped twice in a year without anyone noticing in time.
- Old quotes cannot be searched, so nobody can say which jobs are won or lost, or why.

**Target: about 450 hours saved a month** (about 300 quotes, 1h30 saved on each).

## The solution in one picture

```mermaid
flowchart LR
    A[Account manager<br/>creates the job] --> B[Technician gets a link<br/>by email]
    B --> C[2-minute form<br/>on their phone]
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

## How a job goes, step by step

### 1. The account manager creates the job

They enter the client, the site, the problem the client reported and, if there is one, the client's NTE (the "not-to-exceed" amount agreed with the client). Then they name the technician, who receives a personal link by email, valid 7 days. Technicians need no account.

<p>
  <img src="screenshots/new-assessment-client.png" alt="New assessment: the client's company, site, contact, problem and NTE" width="49%">
  <img src="screenshots/new-assessment-technician.png" alt="New assessment: the technician's name, phone and email" width="49%">
</p>

### 2. The technician answers on their phone

In 1 to 2 minutes: what they found, the job type (door, plumbing leak, electrical fault, lighting, air conditioning, other), the urgency, the working time, the number of technicians and photos. A second screen asks only the questions that matter for that job type, here a plumbing leak.

<p>
  <img src="screenshots/technician-form-job.png" alt="Technician form: job summary, what was found, job type, urgency, time and number of technicians" width="49%">
  <img src="screenshots/technician-form-details.png" alt="Technician form: plumbing leak questions" width="49%">
</p>

### 3. The quote is built at once

Parts, labour (hours x technicians x hourly rate) and transport come from the company's price list and job templates, at the company's target margin. **Nothing is priced by AI.** Any answer typed as free text ("Other", a custom time) leaves its line blank, marked "needs your input", and the quote cannot be validated until the account manager fills it.

*Example from the tests:* an interior wood door needing a new lock and closer, 1 hour, 1 technician. The quote is built at **$373.08** at 35% margin: lock $100, closer $130.77, consumables $12.31, labour $85, transport $45.

### 4. The account manager checks and sends it

They receive a "Quote ready" email and open the quote on the website. The technician's answers sit beside the quote. They edit the steps the client will read and adjust the lines (cost and margin are for staff only), watching the total and margin change.

![An open quote: the work steps, the lines with cost and margin, the technician's assessment, and the total with the Validate button](screenshots/quote-open.png)

Then they validate. A margin outside 25-35%, or a total above the client's NTE, opens a confirmation first: a team member is asked whether they contacted the manager, and their answer is recorded with their name and the time. The client then receives the quote as a PDF from the company's shared mailbox. The PDF shows prices only, never costs or margins. A sent quote can no longer be changed; if the client negotiates, a new version is made.

![A sent quote: the PDF the client received, waiting for their answer, with the button to make a new version](screenshots/quote-sent.png)

### 5. Every quote stays in view

Quotes sit in four tabs (Waiting, Sent, Accepted, Refused). One search bar covers job number, client, site, contact and technician, with filters for job type, creator, send date and margins outside the range. The account manager records the client's answer: accepted, refused (with the reason and the price the client wanted), or a new cheaper version when the client negotiates. A quote with no answer after 30 days counts as expired. A quote can also be written by hand, without a visit.

![The quote list with its search bar, filters and the Waiting, Sent, Accepted and Refused tabs](screenshots/quote-list.png)

## The manager's dashboard

Only the manager sees it. It refreshes every minute and compares any two periods side by side (this month against last month, this year against last year).

- **Big numbers:** work won, its cost, gross margin, win rate, quotes sent, office time from the technician's form to the quote sent.
- **Trends** of work won and margin, week by week or month by month.
- **From job to answer:** how many jobs got a form, a quote, an answer.
- **Margins:** every quote sent outside 25-35%, each one linked to its quote.
- **Lost quotes:** refused and expired, the reasons, and the average gap with the price the client wanted.
- **Renegotiated quotes** and the average discount given.
- **Per account manager and per job type.**
- **Speed** in working hours, nights, weekends and public holidays left out.
- **Emails** received in the company's shared mailbox: emails per day, the share of noise, and how many each team received at each urgency. These numbers come from the company's [email triage system](https://github.com/henrynasr/facility-management-email-triage).

Hovering on any bar or line shows its number. The page downloads as a PDF, or as an Excel file with one row per quote and one row per email (never the email's text).

![Lost quotes and their reasons, then renegotiated quotes and the average discount](screenshots/dashboard-lost-quotes.webp)

## The manager's settings

The numbers and wording that run the system can be changed without a developer. Six sections, each with its own Save button:

- **Margins:** the lowest, target and highest margin, the minimum labour hours, and when a technician's hours are flagged as too far from the standard time.
- **Working hours:** working days, opening and closing time, time zone and public holidays. The same hours are sent to the email triage system, so both systems agree.
- **Emails and wording:** the company name, the emails sent to technicians, account managers and clients, the confirmation pop-ups and the refusal reasons. Each text shows which {words} the system may fill in, with a preview.
- **Clean-up and links:** how long links, quotes, photos and PDFs are kept or valid.
- **Staff:** add a person, change a name, role or team, switch someone off. Nobody is deleted, and there is always at least one manager.
- **Trades and rates:** the hourly labour rate and the transport fee of each trade.

The database checks every value before it is saved (the lowest margin can never be above the highest). Every change is written to a history with who changed it, when, and the old and new value, and any value change can be restored in one click. Quotes already made keep their prices.

![Settings page, Margins section, with the history of changes below](screenshots/settings-margins.webp)

## Built for the real world

- **Prices are never invented.** They come from the company's price list; the price list, job templates and margin rules live in the database, not in the workflows.
- **Nothing is saved before Validate.** Edits stay on the page until the account manager validates.
- **The client only ever has one version.** A new version replaces the old one, which is kept in the history.
- **Private access.** The website asks for an email code; only people on the staff list get in. The technician's link works once, for 7 days.
- **Monitored.** Any failure sends a phone alert to the person who runs the system.
- **Privacy.** Photos and PDFs are deleted 30 days after a quote is closed; the quote's lines, prices and answers are kept.
- **Searchable history.** Every quote is marked as made by the system, made by hand or imported, so old quotes can be added later.

## How it is built

```mermaid
flowchart LR
    T[Technician's phone form<br/>Cloudflare] --> N[15 n8n workflows]
    M[Managers' website<br/>Cloudflare] --> N
    N --> S[(Supabase<br/>Postgres database<br/>and file storage)]
    N --> G[Gmail<br/>links, alerts to staff,<br/>quote PDFs]
```

- **15 n8n workflows:** 2 for the technician's link and form; 12 behind the website (quote list, new job, quote page, validate, send, client answer, new quote, drop a new version, delete, dashboard, settings read, settings save); 1 nightly clean-up of photos and PDFs.
- **A Supabase (Postgres) database** holding jobs, technicians' answers, photos, quotes, every version and every client answer. All pricing and dashboard maths run in the database, never in the workflows.
- **Two web pages on Cloudflare:** the technician's form and the account managers' website, which also makes the PDF.

The source files are kept in a private repository.

## Contact

Henry Nasr, automation builder: [linkedin.com/in/henry-nasr](https://www.linkedin.com/in/henry-nasr)
