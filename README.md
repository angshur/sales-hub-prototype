# Sales Hub Prototype (Static)

This is a lightweight, shareable prototype built from your original HTML.
It adds:
- Click-any-card interactions
- A right-side "Tool Drawer" with mock inputs + mock generated output
- Copy-to-clipboard for the output
- Recent runs stored locally in the browser
- A "Send feedback" link (you can plug in a Google Form / Tally / Typeform)

## Quick Start (local)
Option A (simplest): just open `index.html` in your browser.

Option B (recommended): run a local static server (avoids some browser restrictions).
### Python
```bash
cd sales-hub-prototype
python3 -m http.server 8080
# open http://localhost:8080
```

## Deploy (pick one)

### 1) Vercel (fastest)
1. Create a new GitHub repo and add these files.
2. In Vercel: **New Project → Import Git Repository**
3. Framework preset: **Other**
4. Build command: *(leave empty)*
5. Output directory: *(leave empty)*
6. Deploy

### 2) Netlify
1. Drag-and-drop this folder into Netlify (Sites → Add new site → Deploy manually)
2. Or connect a GitHub repo (no build command needed)

### 3) GitHub Pages
1. Push to GitHub
2. Settings → Pages
3. Branch: `main` (or `master`), folder: `/root`
4. Save → you get a public URL

## Add a feedback link
In `index.html`, search for:
`https://forms.gle/REPLACE_ME`

Replace it with your form URL.

You can also pass a feedback URL dynamically:
- `?feedback=<ENCODED_URL>`

Example:
`/index.html?feedback=https%3A%2F%2Ftally.so%2Fr%2FYOUR_FORM`

## Optional: prefill the Account field
- `?account=Acme%20Dental%20SF`

## What’s next (if you want it to feel more "real")
- Add a tiny fake dataset per client (JSON) and switch the output based on selected client
- Add "Export to PDF / Deck" mock screens
- Add basic analytics (page views + tool clicks)
- Add a serverless endpoint to capture feedback (Airtable / Google Sheets / Supabase)
