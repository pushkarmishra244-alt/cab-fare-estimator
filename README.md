# Patna Cab Fare Estimator

Estimate cab fares between 20 Patna areas, compare hatchback/sedan/SUV/Innova pricing, and build a ready-to-send WhatsApp booking enquiry for any operator.

**Live demo:** https://cab-fare-estimator.vercel.app

## Features

- 20 Patna areas (Patna Junction, Airport, Danapur, Kankarbagh, Bihta, Hajipur and more) with approximate road-distance estimation
- 4 vehicle types with base fare + per-km rates, minimum billed km, and a fare range instead of a fake-exact number
- One-way / round-trip toggle, waiting-time charge and toll/parking input
- Full fare breakdown plus side-by-side comparison of all vehicles
- WhatsApp enquiry builder: operator number, date, time, passengers and landmark produce an editable Hinglish message and a wa.me link
- Clear disclaimer that distances and fares are estimates, not an official tariff

## Tech stack

- Single self-contained `index.html` — vanilla HTML, CSS and JavaScript (no build step, no backend)
- Google Fonts
- `localStorage` for saving state in the browser where applicable

## How to run

Open `index.html` in any modern browser. That's it — no install, no server needed.

## Author

Pushkar Mishra · Ezsites — https://pushkar-portfolio-six.vercel.app
