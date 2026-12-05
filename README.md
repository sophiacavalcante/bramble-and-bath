# Bramble & Bath — Digital Solution for an Independent Dog Groomer

> Portfolio project · **AI & Software Solutions for Small Businesses**
> Bramble & Bath is a **fictional** one-to-one dog grooming studio in Rowlands Castle, Hampshire (UK). All reviews and figures are sample data.

**🔗 Live demo:** https://sophiacavalcante.github.io/bramble-and-bath/

Independent groomers lose bookings because they can't answer the phone while working, clients forget to rebook, and quiet days go unnoticed. This project shows a complete, sellable solution:

| Part | What it does | Files |
|---|---|---|
| **Premium landing page** | Turns local visitors (mostly mobile, from Google Maps) into booking requests, 24/7 | [`landing/index.html`](landing/index.html) · [concept](docs/landing-page-concept.md) |
| **Studio dashboard** | Helps the owner decide what to do this week: who to remind, which days to fill, what earns money | [`dashboard/index.html`](dashboard/index.html) · [concept](docs/dashboard-concept.md) |

## Highlights
- Business-first: target audience, pain points, goals and KPIs defined before design.
- Conversion copy in British English, one primary CTA, a 7-field mobile-friendly booking form.
- Dashboard with **hand-built SVG charts** (no chart library): line, bar, stacked and horizontal bars, hover + keyboard tooltips, "view as table", light/dark mode, colour-blind-safe palette.
- Actionable insights in plain English and a "Due for a groom" list with reminder actions.
- Zero build step — open the HTML files in any browser.

## Run it
Open `landing/index.html` or `dashboard/index.html` in your browser. Or publish the folder with GitHub Pages.

## Real-client roadmap
1. Landing page live with a working form (Netlify Forms / Formspree), domain and Google Business link.
2. Dashboard fed from Google Sheets or a booking-app CSV export.
3. Web app (Next.js + Supabase) with automatic "next groom due" reminders and an FAQ chatbot.

## Tech
HTML · CSS · vanilla JavaScript · SVG · accessibility (WCAG-minded) · UK GDPR-aware data plan
