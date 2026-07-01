# Publishing the LSC Q2 2026 Report on GitHub Pages

This guide walks you through hosting the report at a clean, professional URL that
**anyone with the link can open, but that is hidden from search engines.**

You will end up with a link like:

    https://lsc-connect.github.io/market-update/

(You can choose the exact words — see Step 2 and Step 4 for how they map to the URL.)

--------------------------------------------------------------------------------

## What you are uploading

The folder contains four items. Upload ALL of them:

| File            | What it does                                                        |
|-----------------|---------------------------------------------------------------------|
| `index.html`    | The report itself (logo, styling and content are all built in)      |
| `.nojekyll`     | Tells GitHub to serve the file as-is (no processing). Leave it be.  |
| `robots.txt`    | Asks search engines not to index the page                           |
| `README.md`     | A short internal note describing the repo (not shown to clients)    |

> The report is a single self-contained file — there are no images or style files
> to manage separately. The LSC logo is embedded inside `index.html`.

--------------------------------------------------------------------------------

## A note on the professional URL

GitHub Pages URLs follow this pattern:

    https://<ACCOUNT-NAME>.github.io/<REPOSITORY-NAME>/

So the two words you choose control how professional it looks:

- **Account name** — ideally something like `lsc-connect` or `lscconnect`
  (this is a one-time choice per GitHub account and appears in every link).
- **Repository name** — e.g. `market-update`, `insights`, or `q2-2026`.

Example results:
- `https://lsc-connect.github.io/market-update/`  ← recommended, reusable each quarter
- `https://lscconnect.github.io/insights/`
- `https://lsc-connect.github.io/q2-2026/`

**Tip for reusing each quarter:** if you name the repository something evergreen like
`market-update`, you can simply replace `index.html` each quarter and the link never
changes. If you prefer a fresh link per quarter, name it `q2-2026`, `q3-2026`, etc.

--------------------------------------------------------------------------------

## Step-by-step

### Step 1 — Create a GitHub account (one time only)
1. Go to https://github.com and click **Sign up**.
2. If this is a company account, use a shared address such as marketing@lsc.ie so more
   than one person can manage it.
3. When asked to choose a **username**, pick your public account name carefully — it
   becomes part of every link (e.g. `lsc-connect`). Keep it clean and brand-appropriate.
4. The free plan is all you need. GitHub Pages hosting is free.

### Step 2 — Create a new repository
1. Once logged in, click the **+** icon (top right) → **New repository**.
2. **Repository name:** type `market-update` (or your choice from the list above).
3. **Description** (optional): "LSC quarterly market update — client report."
4. Set visibility to **Public**.
   - *Why public?* GitHub Pages on the free plan only serves from public repos.
     "Public" here refers to the code repository, not to search visibility — the
     report itself stays out of Google because of the noindex settings already built
     into the file. The link is unguessable and unlisted.
5. Tick **Add a README file**.
6. Click **Create repository**.

### Step 3 — Upload the report files
1. On your new repository page, click **Add file** → **Upload files**.
2. Drag in **all four files** from the report folder:
   `index.html`, `.nojekyll`, `robots.txt`, and `README.md`
   (the README will overwrite the placeholder one GitHub created — that's fine).
   - If your computer hides files that start with a dot, `.nojekyll` may not appear
     in the file picker. It is helpful but not essential — the report will still work
     without it. If you can see it, include it.
3. Scroll down and click **Commit changes**.

### Step 4 — Turn on GitHub Pages
1. In the repository, click **Settings** (top menu).
2. In the left sidebar, click **Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Under **Branch**, select **main** and folder **/ (root)**, then click **Save**.
5. Wait 1–2 minutes. Refresh the page. A banner will appear:
   *"Your site is live at https://<account>.github.io/<repo>/"*
6. **That URL is your shareable link.** Click it to confirm the report loads.

### Step 5 — Send it out
- Copy the live URL and send it to clients by email.
- Anyone with the link can open it, on any device, with no login or password.
- It will not appear in Google or other search engines.

--------------------------------------------------------------------------------

## Updating the report next quarter

1. Go to the repository → click `index.html` → click the **pencil (Edit)** icon…
   *or* use **Add file → Upload files** and drop in the new `index.html` to replace it.
2. Commit the change. The live link updates automatically within a minute or two.
3. If you named the repo something evergreen (`market-update`), the link stays the same.

--------------------------------------------------------------------------------

## Important — what "hidden" does and does not mean

- ✅ The page will **not** show up in Google/Bing search results (noindex is built in).
- ✅ The link is long and unguessable; it is not listed anywhere public.
- ⚠️ It is **not** password-protected. Anyone the link is forwarded to can open it.
- ⚠️ Do not put anything on it you would be unwilling to see forwarded.

For a client market briefing this is the normal, accepted trade-off. If a future
quarter is more sensitive and you need a password, that is not possible on free
GitHub Pages — tell us and we will host it a different way (e.g. a password-protected
page on the WordPress site).

--------------------------------------------------------------------------------

## Optional — a custom domain (e.g. reports.lscconnect.com)

If you want the link on your own domain instead of `github.io`, GitHub Pages supports
a custom subdomain. This needs a small DNS change on your side (a CNAME record).
It is straightforward but involves your domain provider — ask us and we will provide
the exact record to add.
