# Dashboard Concept — Bramble & Bath Studio Dashboard

> **Portfolio project.** Bramble & Bath is a fictional dog grooming studio in Rowlands Castle, Hampshire. All data is sample data designed to be realistic for a two-groomer studio (~85 grooms/month).

The goal: show how a small business owner can make better decisions with data they **already have** in their booking diary — without becoming a "data person".

---

## 1. Business context

| | |
|---|---|
| **Business** | One-to-one dog grooming studio, appointment only |
| **Team** | Hannah (owner-groomer, full-time) + one part-time groomer |
| **Capacity** | 6 grooms per day, Monday–Saturday (~150 slots/month) |
| **Volume** | 60–95 grooms per month, ~£53 average ticket |
| **Revenue** | ~£4,000–£5,000 per month, seasonal (peak in summer, dip in January) |
| **Data today** | Paper diary + WhatsApp + a spreadsheet updated "when there's time" |

**The owner's real questions:**
- *Am I doing better than last month — and last year?*
- *Which days are quiet, and what should I do about it?*
- *Which clients haven't come back, and who should I message today?*
- *Which services make the money? Are my prices right?*
- *How much am I losing to no-shows?*

---

## 2. Problems the dashboard solves

| Problem | Cost today | What the dashboard does |
|---|---|---|
| Clients forget to rebook; coats get matted, dogs go elsewhere | Each lost regular ≈ £400/year | **"Due for a groom" list** with one-click reminder |
| Quiet days go unnoticed | Empty slots = lost income | **Utilisation by weekday** shows where the gaps are |
| No-shows | ~4 per month × £53 ≈ £200/month | No-show KPI + trend; supports a deposit decision |
| No idea which services are profitable | Pricing by gut feel | **Revenue by service** |
| Seasonality surprises (January dip) | Cash-flow stress | **12-month revenue trend** to plan ahead |
| Growth vs. churn unclear | Can't tell if marketing works | **New vs returning clients** by month |

---

## 3. Required data

The minimum data a groomer already records — no extra admin.

**Appointments** (one row per groom)

| Field | Example |
|---|---|
| appointment_id | A-1043 |
| date / start_time | 2026-11-14 09:30 |
| client_id | C-221 |
| dog_name / breed / size | Bella / Cockapoo / Medium |
| service | Full Groom |
| price_gbp | 55.00 |
| status | completed / no-show / cancelled |
| groomer | Hannah |

**Clients** — client_id, owner name, mobile, first_visit_date, consent_to_texts (UK GDPR).

**Settings** — daily capacity per weekday, rebook interval per breed (default 6–8 weeks).

**Sources:** Google Sheets or CSV export from a booking app (most booking tools export CSV). Later: direct API connection.

---

## 4. Important KPIs

Only six — each tied to a decision.

| KPI | Definition | Decision it supports | Healthy target |
|---|---|---|---|
| **Revenue (month)** | Sum of completed grooms | Are we on track? | ≥ same month last year |
| **Grooms completed** | Count of completed appointments | Workload & capacity | 80–110 / month |
| **Average ticket** | Revenue ÷ grooms | Pricing, upselling add-ons | ≥ £50 |
| **Rebook rate** | % of clients whose next groom is booked within 8 weeks | Retention — the biggest lever | ≥ 70% |
| **No-show rate** | No-shows ÷ booked appointments | Deposits / reminder policy | ≤ 3% |
| **Clients overdue** | Clients past their rebook interval with nothing booked | Who to message today | As low as possible |

Rejected as vanity metrics: total Facebook likes, total clients ever, page views.

---

## 5. Dashboard layout

Desktop (1280px+), one screen, read top-to-bottom like a story: **How are we doing? → Why? → What do I do today?**

```
┌───────────────────────────────────────────────────────────────────┐
│ Bramble & Bath · Studio Dashboard            [Period: 12 months ▾]│
├──────────┬──────────┬──────────┬──────────┬──────────┬────────────┤
│ Revenue  │ Grooms   │ Avg      │ Rebook   │ No-show  │ Clients    │
│ £4,610   │ 87       │ ticket   │ rate     │ rate     │ overdue    │
│ ▲ 5.0%   │ ▲ 4      │ £53.00   │ 68%      │ 4.6%     │ 8          │
├──────────┴──────────┴──────────┴──┬───────┴──────────┴────────────┤
│ Monthly revenue (line)            │ Utilisation by weekday (bar)  │
│                                   │                               │
├───────────────────────────────────┼───────────────────────────────┤
│ New vs returning clients (stacked)│ Revenue by service (h-bar)    │
├───────────────────────────────────┴───────────────────────────────┤
│ What this means — 3 plain-English insights with suggested actions │
├───────────────────────────────────────────────────────────────────┤
│ Due for a groom — table with [Send reminder] per client           │
└───────────────────────────────────────────────────────────────────┘
```

Tablet/mobile: KPI tiles in a 2- or 3-column grid, charts stack in one column, table scrolls horizontally.

---

## 6. Charts and visualisations

| Question | Visual | Why this form |
|---|---|---|
| Headline numbers | **Stat tiles** with change vs last month | A single number doesn't need a chart |
| How is revenue trending through the year? | **Line chart**, 12 months, hover crosshair + tooltip | Change over time |
| Which weekdays have spare capacity? | **Vertical bar**, % utilisation Mon–Sat, 100% reference line | Comparing a few categories |
| Are we winning new clients and keeping old ones? | **Stacked column**, returning + new per month, legend | Part-to-whole over time, 2 series only |
| Which services earn the most? | **Horizontal bar**, sorted high → low, £ labels | Ranking with long category names |
| Who should I contact? | **Table** with status badges and action button | Action list, not a chart |

**Visual rules**
- Validated colour-blind-safe categorical palette, used in fixed order (blue = returning/primary, orange = new).
- One y-axis per chart, starting at zero for bars.
- Thin marks, light gridlines, values in text colour (never in series colour).
- Every chart has hover tooltips and a **"View as table"** option for accessibility.
- Status (overdue) always shown with text + icon, never colour alone.
- Light and dark mode.

---

## 7. User journey

**Monday 8:00, before the first dog arrives — Hannah has 5 minutes with a coffee.**

1. **Opens the dashboard on her laptop/tablet.** Sees revenue up 5% vs last month — good.
2. **Notices the rebook rate (68%) is below her 70% target** and 8 clients are overdue.
3. **Scrolls to "Due for a groom"**, sorted by weeks overdue. Clicks *Send reminder* for Bella, Max and Teddy (pre-written friendly text).
4. **Checks utilisation:** Monday is only 54% full, Friday/Saturday are fully booked.
5. **Reads the insight panel:** *"Mondays are your quietest day — try a Monday 'puppy & senior' offer and offer Saturday wait-list clients a Monday slot."*
6. **Decides** to post a Monday offer and start asking for a £10 deposit on Saturday bookings (no-show rate above target).
7. **Closes the dashboard.** Total time: under 5 minutes. Result: 3 rebookings ≈ £160 recovered before the day starts.

---

## 8. Technical implementation plan

### Portfolio demo (this repo)
- Single `index.html`, vanilla JS, **hand-built SVG charts** (no libraries) — shows real front-end skill.
- Sample data embedded as JSON; period filter (3 / 6 / 12 months) recalculates charts.
- Responsive grid, light/dark mode, keyboard-accessible tooltips, table views.
- Free hosting on GitHub Pages.

### Real client version — phased
| Phase | Scope | Stack | Effort |
|---|---|---|---|
| **1. Sheets MVP** | Owner keeps appointments in Google Sheets (template provided); dashboard reads the sheet | Google Sheets + this front-end (or Looker Studio) | 1–2 weeks |
| **2. Web app** | Login, appointments CRUD, clients, automatic KPIs | Next.js + Supabase (Postgres + auth) on Vercel | 3–5 weeks |
| **3. Automation** | Automatic "next groom due" texts, weekly email summary | Scheduled job + SMS/WhatsApp provider (with client consent) | 1–2 weeks |

**Data & privacy:** client names and phone numbers are personal data → UK GDPR: consent for marketing texts, data stored in the UK/EU region, login required, no data in URLs, export/delete on request.

**KPI logic (SQL sketch)**
```sql
-- Average ticket for a month
SELECT SUM(price_gbp) / COUNT(*) AS avg_ticket
FROM appointments
WHERE status = 'completed'
  AND date >= '2026-11-01' AND date < '2026-12-01';

-- Clients overdue: last completed groom older than their interval, nothing booked
SELECT c.client_id, c.dog_name, MAX(a.date) AS last_groom
FROM clients c
JOIN appointments a ON a.client_id = c.client_id AND a.status = 'completed'
WHERE NOT EXISTS (
  SELECT 1 FROM appointments f
  WHERE f.client_id = c.client_id AND f.date > CURRENT_DATE
)
GROUP BY c.client_id, c.dog_name, c.rebook_weeks
HAVING MAX(a.date) < CURRENT_DATE - (c.rebook_weeks * 7);
```

### Suggested pricing (UK, early portfolio stage)
- **Phase 1 (Sheets + dashboard):** £400–£700
- **Phase 2 (web app):** £1,200–£2,500
- **Support:** £40/month

### How we'll know it works
Rebook rate ≥ 70% within 3 months · no-shows ≤ 3% · Monday utilisation ≥ 75% · owner uses it weekly.
