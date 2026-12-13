# Client Book

A simple, single-file CRM for real estate agents who work owners, tenants and buyers in villa communities.

Built by a Dubai real estate agent to replace slow agency CRMs. No server, no sign-up: open `index.html` in a browser and start adding contacts. Data stays in your own browser (localStorage).

## Features

- **Due list:** shows only the follow-ups due today or overdue, sorted by date
- **Contacts:** owners, tenants, buyers and agents, with stage, unit, budget, lease end and notes
- **One-tap follow-up:** "Done – next follow-up" logs the contact and schedules the next one by interval, skipping weekends
- **Pipeline stats:** contacts, overdue, due today, hot/offer and live listings
- **CSV import/export:** move data in and out of spreadsheets
- **Dark mode** and phone-friendly layout

## Use

1. Download `index.html`.
2. Open it in Chrome, Safari or Edge.
3. Add contacts, or import a CSV with these columns:
   `name, role, stage, phone, email, community, unit, budget, due, interval, lease, last, notes`

Export a CSV regularly as a backup. Browser storage can be cleared.

## Roadmap

- Community masterplan view (colour villas by status)
- Lease-expiry alerts 90 days before renewal
- WhatsApp and email templates

## License

MIT
