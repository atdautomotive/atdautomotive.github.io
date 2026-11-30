# atdautomotive.github.io

Landing page for **ATD Mobile Automotive** — Japanese and Korean vehicle specialists, mobile service across New Plymouth, by appointment only.

**Live site:** [https://atdautomotive.co.nz](https://atdautomotive.co.nz)

---

## Who should edit

This repo is **public** (anyone can see it). Only the **owner** or **admin** (or whoever has commit access) should make edits. If you haven’t been given access, don’t try to push changes — they’ll be rejected. Repo settings can be tightened so only specific people can commit; that’s separate from this guide.

---

## Guide for owner / admin: find the repo and make edits

### 1. Open the project

1. In your browser go to: **https://github.com/atdautomotive/atdautomotive.github.io**
2. **Files to edit:**
   - **`index.html`** — all visible text (name, tagline, services, about, contact, meta tags, JSON-LD). Start here for copy changes.
   - **`css/styles.css`** — colours (top `:root` block), fonts, spacing, layout. Edit to change look.
   - **`js/config.js`** — phone number (the `['027', '515', '1399']` array), Google Place ID, and Maps API key (referrer-restricted in Google Cloud Console).
   - **`js/main.js`** — tap-to-call behaviour, mobile nav, and reviews loader.
3. GitHub Pages serves everything from the repo root; the site works with these relative paths. Don’t move or rename `index.html`, `css/`, or `js/` unless you update the links.

### 2. View the live site

- **https://atdautomotive.co.nz** — this is what customers see. Changes you commit can take a minute or two to show up.

### 3. How to edit (recommended)

**Option A — Copy the file into an AI**  
Open `index.html` on GitHub, click **Raw**, then copy the whole page. Paste it into ChatGPT, Claude, or another AI and say what you want changed (e.g. “Update the phone number to 027 123 4567”, “Change the email to …”). Copy the AI’s edited version back, then on GitHub edit `index.html` (pencil icon), paste over the contents, and commit.

**Option B — Use Cursor IDE**  
Open this repo in [Cursor](https://cursor.com) (or clone it and open the folder). Open `index.html` and use the AI in Cursor to make the edits (e.g. “Update the phone number to …”). Save, then push/commit your changes. Cursor can handle Git for you.

**Option C — Edit directly on GitHub**  
Click the file you need, then the **pencil icon**. Use **Ctrl+F** / **Cmd+F** to find text:
- **index.html**: Email (`info@atdautomotive.co.nz`), service-area text (`Bell Block`, `Oakura`), tagline, services, about copy.
- **js/config.js**: Phone number — edit the array `['027', '515', '1399']`. Google Place ID and API key also live here.
- **css/styles.css**: Colours — edit the `:root` block at the top.  
Then add a commit message and click **Commit changes**.

### 4. Making the site Google searchable and visible on Maps

**Already in the site (no extra work):**

- **Structured data** — The page includes local-business markup (JSON-LD) so Google can understand the business and show it in search and on Maps.
- **NZ-only signals** — The page declares it’s for New Zealand: `hreflang="en-NZ"`, `geo.region`, and `areaServed` (New Plymouth, Bell Block, Inglewood, Oakura). This helps Google show the site to NZ searchers rather than internationally, and to surface it for "near me" searches in the listed suburbs.
- **Canonical URL and meta tags** — So search engines know the main URL and how to describe the site.
- **`robots.txt`** — Tells crawlers they can index the site and where the sitemap is.
- **`sitemap.xml`** — Tells Google which page(s) exist so it can crawl them.

**What you need to do in Google’s tools:**

1. **Google Search Console** (free)  
   - Go to [search.google.com/search-console](https://search.google.com/search-console).  
   - Add a property with your site URL (the same URL as the live site, e.g. `https://atdautomotive.co.nz/`).  
   - Prove you own the site (e.g. add the HTML tag they give you into the `<head>` of `index.html`, or use the DNS method if you have a custom domain).  
   - Submit your sitemap: `https://atdautomotive.co.nz/sitemap.xml`.  
   - **NZ targeting:** Search Console no longer has an "International targeting" setting (Google removed it in 2022). The `.co.nz` domain, `hreflang="en-NZ"` and the NZ address in the structured data are what tell Google the site is for New Zealand.  
   - Google will then crawl and can show the site in search (especially to NZ users).

2. **Google Business Profile** (free) — so the business appears on Google Maps and in local search:  
   - Go to [business.google.com](https://business.google.com).  
   - Create or claim the business (e.g. “ATD Mobile Automotive”, New Plymouth) as a **service-area business**, with the street address **hidden** from customers.  
   - Add your **website URL** (the same as above).  
   - Add phone, area served (e.g. New Plymouth / Taranaki), and “By appointment”.  
   - Complete verification (usually by postcard to the business address).  
   Once verified, Google can link your website to the map listing; the structured data in the page helps with that.

**Custom domain (atdautomotive.co.nz):**  
The site is served at `atdautomotive.co.nz`. The `CNAME` file in this repo tells GitHub Pages which domain to serve. DNS is managed at the domain registrar, and `info@atdautomotive.co.nz` is a domain-level email forwarder that delivers to the business’s main inbox. If the domain or forwarder ever changes, the places to update in this repo are: the `CNAME` file, the `rel="canonical"` and `og:url` tags + the `url` and `email` fields in the JSON-LD inside `index.html`, the `Sitemap:` line in `robots.txt`, and the `<loc>` in `sitemap.xml`.

---

### 5. What not to change

- Change only **text and numbers**. Do not delete or alter symbols like `<`, `>`, `"`, `'`, or `=` or the page can break.
- **The word "Mobile" must stay** in the business name and copy (H1, page title, schema `name`, about copy). ATD is registered with IRD as a mobile business; describing it as a fixed-location business would create a tax-status problem.
- **Never publish the home/workshop address.** No street, suburb (e.g. Ferndale), GPS coordinates or map pin of the property, on the site or in the structured data. Customers were turning up unannounced; the business is mobile and by appointment only. Only list the service area.
- If the site breaks after an edit, the repo owner can revert that commit from the GitHub history.
