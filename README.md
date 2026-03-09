# Burlington RC GitHub Pages site

This package is set up for your existing repo:

`https://github.com/jsonin/burlington-rc`

If you publish from the **main branch root**, the site URL will be:

`https://jsonin.github.io/burlington-rc/`

## Files included

- `index.html` — homepage with field info, getting started, and club overview
- `membership.html` — membership page
- `meetings.html` — meetings page
- `assets/styles.css` — site styling
- `assets/site.js` — small mobile menu script
- `.nojekyll` — tells GitHub Pages to serve the site as plain static files

## Fastest setup

### 1) Download these files
Copy all files and folders into the root of your `burlington-rc` repo.

Your repo should look like this:

```text
burlington-rc/
  index.html
  membership.html
  meetings.html
  .nojekyll
  README.md
  assets/
    styles.css
    site.js
```

### 2) Upload to GitHub

Option A: drag and drop in the GitHub web UI

1. Open the repo.
2. Click **Add file** → **Upload files**.
3. Drag in everything from this package.
4. Commit to `main`.

Option B: use git locally

```bash
git clone https://github.com/jsonin/burlington-rc.git
cd burlington-rc
# copy these files into the repo
git add .
git commit -m "Add new GitHub Pages site"
git push origin main
```

### 3) Turn on GitHub Pages

1. Open the repo on GitHub.
2. Go to **Settings** → **Pages**.
3. Under **Build and deployment**:
   - **Source:** Deploy from a branch
   - **Branch:** `main`
   - **Folder:** `/ (root)`
4. Save.

GitHub will publish the site in a minute or two.

## Final live URL

```text
https://jsonin.github.io/burlington-rc/
```

## What to edit first

Open these files directly on GitHub and replace the placeholder text:

### `index.html`
Update:
- exact field location and directions
- map embed or field diagram
- beginner guidance
- club overview copy
- footer contact info

### `membership.html`
Update:
- fees
- AMA requirement wording
- membership form link
- rules/bylaws links
- payment link

### `meetings.html`
Update:
- regular meeting schedule
- location
- upcoming events

## How to add a Google Map embed

In `index.html`, find:

```html
<div class="map-placeholder">Map embed placeholder</div>
```

Replace it with your embed code from Google Maps, for example:

```html
<iframe
  src="YOUR_GOOGLE_MAPS_EMBED_URL"
  width="100%"
  height="260"
  style="border:0; border-radius: 14px;"
  allowfullscreen=""
  loading="lazy"
  referrerpolicy="no-referrer-when-downgrade"></iframe>
```

## How to swap in real links

Search for `href="#"` and replace those placeholders with:
- membership PDF
- bylaws PDF
- PayPal or payment link
- Facebook or club contact links

## How to add photos

1. Create a folder like `assets/images/`
2. Upload your photos there.
3. Insert them into any page with standard HTML:

```html
<img src="./assets/images/field.jpg" alt="Burlington RC field">
```

## Best maintenance path

For this club site, keep it simple:
- edit the three HTML files directly on GitHub
- commit changes
- let GitHub Pages redeploy automatically

That keeps cost at zero and maintenance low.
