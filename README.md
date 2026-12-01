# VOLT ENERGY

A responsive, single-page brand website built with HTML5, CSS3, vanilla JavaScript, and a small Node.js contact API.

## Run locally

Install Node.js 20 or later, then run:

```sh
npm.cmd install
npm.cmd start
```

Visit `http://localhost:3000`. The Express server serves the website and its contact API. Do not open `index.html` directly from the filesystem when testing submissions; the form requires the running server.

## Deploy on Render

The root `render.yaml` configures a Node.js web service with the repository root as its service directory. Render installs dependencies with `npm ci` and starts the app with `npm start`. Render supplies `PORT`; the server binds to `0.0.0.0` by default. No manually configured environment variables are required for startup.

SQLite data is written to `backend/data/volt-energy.sqlite`, which is on Render's ephemeral filesystem by default. Configure a persistent disk and set `VOLT_DB_PATH` to a path on that disk if submissions need to survive deploys and restarts.

## Project files

- `index.html` contains the complete single-page site and all sections.
- `css/style.css` contains the responsive visual design and animations.
- `js/script.js` contains navigation, scroll, carousel, and form interactions.
- `images/volt-lifestyle.jpg` is the locally stored lifestyle photograph.
- `backend/server.js` serves the site, validates contact submissions, and stores them in SQLite.
- `render.yaml` declares the Render build and start commands.
- `backend/data/volt-energy.sqlite` is created automatically when the server starts.
- `package.json` lists the Node.js dependencies and start command.

The product cans are original CSS illustrations; the page does not depend on remote product image assets. Google Fonts are loaded from Google Fonts when an internet connection is available, with local sans-serif fallbacks.

## Contact form

The contact form validates inputs in the browser and again on the server. Valid submissions are saved to the local SQLite database. The API accepts up to five submissions per IP address per 15 minutes. This starter stores messages locally; it does not email notifications or include an admin dashboard. Keep the database private and arrange secure backups and retention before using it with real customer data.

## Content note

Flavor descriptions are taste-oriented. The site makes no health or performance claims; visitors are directed to the product label for ingredient and caffeine details and reminded to enjoy responsibly.
