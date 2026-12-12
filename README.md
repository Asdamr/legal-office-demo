# Legal Office Demo — Arabic RTL case-management UI

A single-file demo of a law-office workspace in Arabic: cases, clients, hearings, tasks and
fees. It opens offline in any modern browser, needs no build step, no server and no
dependencies, and ships with synthetic data so nothing real is involved.

![Dashboard](docs/screenshot-dashboard.png)

## Why this exists

A portfolio piece: a compact, complete interface in Arabic RTL, built to show layout,
information hierarchy and interaction in a domain with dense structured data. It is a
standalone demo, not a product, and it has no connection to any real office, client or case.

## What it does

- **Dashboard** — open cases, upcoming hearings, overdue tasks, uncollected fees.
- **Cases** — search and filter by status; each row opens a case file with parties, court,
  fee summary, hearings, a timeline and its tasks.
- **Clients** — cards with the number of cases per client.
- **Hearings** — every hearing in date order, with a form to add one.
- **Tasks** — priority and due date; overdue items first; toggle done.
- **Accounts** — fees, collected, expenses and the remainder per case, with totals.
- **Light and dark themes**, remembered between visits.
- **Print stylesheet** — a case file prints cleanly without the app chrome.

![Case file](docs/screenshot-case-file.png)

## Run it

Open `index.html` in a browser. That is the whole setup.

```
git clone <repo-url>
cd legal-office-demo
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

It also works from a phone: open the file in Chrome, then "Add to home screen".

## Data

Everything on screen is invented. State lives in `localStorage` under one key; the
"إعادة تعيين" (reset) button restores the seed data. There is no network access anywhere in
the file: no `fetch`, no `XMLHttpRequest`, no external script, font or image.

## Structure

```
index.html   the app: markup, CSS variables for the two themes, and one inline script
docs/        screenshots
```

Roughly 30 KB, one file, vanilla HTML/CSS/JS.

## Status and limits

- Tested in Chrome and Chromium. Not tested in Safari or Firefox.
- Single device, single user: the demo has no accounts, no permissions and no server.
- Dates in the seed data are relative to the day you open it, so the demo always looks current.

## How it was built

Built as a portfolio piece with AI assistance: an AI agent wrote the code to a brief, and the
layout, states and copy were reviewed and corrected by hand against the rendered page.

## Licence

No licence file. All rights reserved by the author; the code is published to be read, not
reused. Open an issue if you want to use part of it.
