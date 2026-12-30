# Daddy's Home

Website for our family Airbnb at Shore 3, Tower 3, Mall of Asia area, Pasay City.

It is one plain HTML page with images. There is nothing to install or build: open `index.html` in a browser to see it.

## Files

- `index.html`: the whole page, with its styles and script
- `img/`: photos
- `favicon.svg`: the house icon

## Common changes

Near the bottom of `index.html`, look for "Edit content here":

- `AMEN`: amenities
- `SCORES` and `QUOTES`: Airbnb ratings and guest reviews (also update the 4.8 rating, review count and date in the page text)
- `PLACES`: nearby places
- `EXTRA` and `INCLUDED`: extra guest fee per night, and how many guests are included before it applies (also update the fee under "Good to know")

To change the price shown at the top, search for `class="cost"` and update both the amount and the dates it applies to.

To change a photo, replace the file in `img/` and keep the same name.

This repository is public. Never put door codes, passwords or guest details in it.

## Publishing

Live address: https://daddyshome-moa.netlify.app

The site is published by the Netlify project `daddyshome-moa`. This repository is linked to it, so each change saved to `main` updates the live site. Every update uses some of the monthly Netlify credits, so save several small changes together. `netlify.toml` holds the settings.
