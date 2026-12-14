[README.md](https://github.com/user-attachments/files/36340331/README.md)
# Handy-Routes# HandyRoutes

Website for **HandyRoutes**: cleaning, transportation and maintenance in Cambridge. *One name, every solution.*

Live site: https://handyroutes.co.uk

It is a plain static site (HTML, CSS and JavaScript). There is nothing to install or build.

## Pages

| Page | File | What it is |
|---|---|---|
| Home | `index.html` | Hero, the three services, "Why HandyRoutes", contact |
| Community | `community.html` | Community mission, interactive globe, ways to get involved |

## Files

| File | Used by | Purpose |
|---|---|---|
| `home.css` | Home | Styles for the home page |
| `community.css` | Community | Styles for the community page |
| `globe.css` | Community | Styles for the globe, its buttons and the place card |
| `topbar.css` | Both | Navigation bar |
| `script.js` | Home | Card animations and the floating dust background |
| `globe.js` | Community | The interactive globe |
| `images/` | Both | Logo, service icons and the social preview image |
| `favicon.ico`, `favicon-32.png`, `apple-touch-icon.png` | Both | Browser tab and home screen icons |
| `CNAME` | Hosting | Custom domain (`handyroutes.co.uk`) |

## Common edits

**Change the services or text:** edit `index.html`. Each service is one `<div class="card">`.

**Change contact emails:**
- Quotes and general enquiries: `handyroutes@gmail.com` (in `index.html`)
- Community and volunteering: `together.handyroutes@gmail.com` (in `community.html` and `globe.js`)

**Add, remove or change a place on the globe:** open `globe.js` and edit the `PLACES` list at the top. Each place has a name, latitude and longitude (south and west are negative), a status badge and a short description. To light up a whole country, add its ISO numeric code as `countryId` (United Kingdom 826, Canada 124, UAE 784).

**Replace images:** keep the same file names in `images/` and the pages update with no code changes. Keep them small: the service icons display at 76 px and the logo at about 460 px wide, so images about twice that size are plenty.

## External libraries

The globe loads these from the jsDelivr CDN, so it needs an internet connection:

- [d3](https://d3js.org/) and [topojson-client](https://github.com/topojson/topojson-client) (drawing the globe)
- [world-atlas](https://github.com/topojson/world-atlas) (country shapes)

If they fail to load, the community page still shows the list of places and the info card.

## Hosting

The site is published with GitHub Pages from the main branch. Changes appear a minute or two after they are committed. The custom domain is set in the `CNAME` file.
