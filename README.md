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

To change a photo, replace the file in `img/` and keep the same name.

Never put door codes, passwords or guest details in this repository.

## Publish with Netlify

1. In Netlify, add a new project and import this repository.
2. Leave the build command empty and set the publish directory to `.`
3. Each change saved to `main` then updates the live site.
