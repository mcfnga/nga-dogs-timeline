# Dogs in NGA Art

An interactive beeswarm timeline of 2,595 National Gallery of Art works that show a dog.
Each circle is a work, placed at the middle of its date range, sized by how much of the
picture the largest dog covers, and colored by classification.

- `index.html`: the timeline (no build step; loads Google Fonts, `dogs.json` and `viewer.js`)
- `viewer.js`: click a circle to open the artwork and zoom in on the dog (images from NGA's IIIF server, capped at 900 px)
- `about.html`: how the dogs were found

On the timeline: search by title or artist, "Show me a dog" for a random work, filters for classification, scan-only finds and small dogs, and arrow-key navigation. In the viewer: earlier/later work buttons (or swipe, or ← →), N for the next dog, and a Share button. Each open work has its own link, `#work-<NGA object id>`.
- `dogs.json`: one row per work: `[year, dog share of image, class index, title, artist, date, found by scan only (0/1), object id, classification, image uuid, dog boxes as [x0,y0,x1,y1] fractions (largest first), image width/height]`

Data: NGA open data (github.com/NationalGalleryOfArt/opendata), December 2026, with every
dog visually reviewed. Works the reviewer was unsure about and two works with no year are not shown.

## Deploy

Static site, no build. On Netlify: Add new site → Import from Git → pick this repo
(build command empty, publish directory `.`). Or drag this folder onto app.netlify.com/drop.
