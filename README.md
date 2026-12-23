<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img src="assets/logo-light.svg" alt="TAF4ME" width="340">
  </picture>
</p>

<p align="center">
  <strong>Time, quotes, invoices and cash flow for a French freelancer, in one place.</strong><br>
  It replaced the spreadsheet I ran my business on.
</p>

<p align="center">
  <a href="https://dev4.me">dev4.me</a> · Private app, no public sign-up · Source code is private
</p>

![Today screen: the day's timeline, the monthly goal and the money on its way](assets/today.webp)

TAF stands for *Temps, Activité, Facturation* (time, activity, invoicing). *Taf* is also French slang for "work". The interface is in French.

## Screenshots

All names and figures in the screenshots, including the one above, are fictitious.

| Client portal | Quotes and invoices |
| --- | --- |
| ![Client portal: hours this month, forecast invoice, budget and calendar](assets/client-portal.webp) | ![List of quotes and invoices with amounts due and overdue](assets/quotes-invoices.webp) |
| **Yearly review** | **Week by week** |
| ![Charts: monthly revenue, hourly rate against target, hours, quotes](assets/yearly-charts.webp) | ![Chart: time and revenue per week, then revenue and hours per client](assets/weekly-charts.webp) |

![Clients: revenue, hours, hourly rate, amount due and payment delay](assets/clients.webp)

## Key features

- **Today screen.** The day's timeline, progress towards the monthly goal, and money at each stage: worked, invoiced, paid.
- **Time tracking.** A timer available on every page, one-line entry (`1h15 studio dev homepage`), and two-way sync with Google Calendar.
- **Quotes and invoices.** Pick unbilled time by project, month or any period, then bill it hourly, daily, as a fixed price or as a monthly fee. Documents print to A4 or PDF.
- **Client portal.** Clients follow their hours, forecast invoice and budget during the month, and can accept a quote online.
- **Follow-ups.** Overdue invoices call for a reminder at 3, 15 and 30 days, each with a pre-filled email that I review and send myself.
- **Yearly review.** Revenue, real hourly rate against target, hours worked, billed and paid, and breakdowns by week and by client.
- **French micro-business rules.** Revenue to declare to Urssaf, VAT and turnover thresholds with a projected crossing date, and a month-end checklist.

## Architecture

```mermaid
flowchart LR
  F([Freelancer]) --> W
  C([Client]) --> W

  subgraph App[TAF4ME]
    W["Next.js app<br/>pages and server actions"] --> R["Business rules<br/>pure TypeScript"]
    W --> D[("MariaDB<br/>via Drizzle ORM")]
    S["Sync worker<br/>every 15 minutes"] --> D
  end

  W <--> G[Google Calendar]
  S <--> G
  S --> I["INSEE<br/>minimum wage data"]
  W --> E["French company<br/>directory"]
  W --> M[Email]
```

## Tech stack

| Area | Tools |
| --- | --- |
| App | Next.js 16 (App Router, Server Actions), React 19, TypeScript 5 |
| UI | Tailwind CSS 4, Recharts 3 |
| Data | MariaDB 11.4, Drizzle ORM, Zod |
| Integrations | Google Calendar API, INSEE, French company directory, Nodemailer |
| Tests | Vitest, 230+ tests |
| Delivery | Docker Compose, GitHub Actions, Caddy, self-hosted on a VPS |

## Technical choices

### 1. Replacing a live spreadsheet without a leap of faith

- **Problem:** the spreadsheet ran the business. A wrong figure in the new app could mean a wrong invoice.
- **Solution:** the app first read the sheet in read-only mode, recalculated the yearly KPIs, and listed every gap with the sheet's own results. The cutover then converted the imported rows into native ones, with a way back.
- **Trade-off:** I had to reproduce the sheet's formulas, quirks included, and build import code meant to be retired. Going back also drops later edits to the converted rows.

### 2. A calendar and an app that both edit the same time entries

- **Problem:** I plan work in Google Calendar but complete it in the app. Two-way sync can easily overwrite changes or create duplicates.
- **Solution:** each side owns its fields. The calendar decides when and how long; the app owns the client, task and quote. Writes are refused if the event changed since it was read, and the app never deletes a calendar event.
- **Trade-off:** work events must follow a short title convention, and calendar changes can take up to 15 minutes to appear, unless I refresh by hand.

### 3. Business rules as pure functions

- **Problem:** hourly rates, due dates, thresholds and declarations share the same figures, and must agree on every screen.
- **Solution:** the rules are plain TypeScript functions, separate from the database and the UI. Screens reuse the same calculations, and tests run in seconds without a database.
- **Trade-off:** figures are computed in memory from the account's full history rather than in SQL. That is simple and fast enough for a freelancer's volume, but would need rethinking for much larger accounts.

### 4. Zero-downtime releases on a single server

- **Problem:** the app is self-hosted on one VPS, and clients can open their portal at any time.
- **Solution:** blue-green deployment. The new version starts next to the old one, and traffic moves only after it passes repeated health checks. If it fails, the old version stays online.
- **Trade-off:** database migrations run before the switch, so each one has to stay compatible with the version still running.

## Status

In production since December 2026 and under active development. I use it to run my own freelance business. It is built to host several freelancers, but registration is closed for now.

The source code is private. This repository only presents the project: it contains no application code and grants no open source license.

---

Built by **Julien Vigneron**, French freelance developer · [dev4.me](https://dev4.me)
