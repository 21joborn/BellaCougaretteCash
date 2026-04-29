# Bella Cash – Summer 2026 Cougarette Schedule

An interactive, editable calendar covering May–August 2026 for dance coaching, Cougarette camps, Synergy dates, travel, and paid gigs.

## Live Site

Once you enable GitHub Pages, your calendar will be live at:
```
https://<your-username>.github.io/<your-repo-name>/
```

## Features

- **Month navigation** — flip between May, June, July, and August
- **Color-coded events** by category (drill, rehearsal, travel, Synergy, camp, vacation, paid gig, practice)
- **Click any day** to add a new lead or appointment
- **Click any event** to edit or delete it
- Per-month notices for travel and blocked periods
- Summary bar showing event counts per month

## How to Upload to GitHub

### Option A — Upload via GitHub.com (easiest)

1. Go to [github.com](https://github.com) and sign in
2. Click **+** → **New repository**
3. Name it (e.g. `bella-summer-2026`), set it to **Public**, click **Create repository**
4. On the next screen click **uploading an existing file**
5. Drag and drop both `index.html` and `README.md` into the upload area
6. Click **Commit changes**

### Option B — Enable GitHub Pages (makes it a live website)

After uploading:
1. Go to your repo → **Settings** → **Pages**
2. Under **Source**, select **Deploy from a branch**
3. Choose **main** branch, **/ (root)** folder → click **Save**
4. Your calendar will be live at the URL shown within ~60 seconds

### Option C — Git command line

```bash
git init
git add index.html README.md
git commit -m "Summer 2026 schedule"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

## Updating the Calendar

New leads and appointments added in the browser are **session-only** — they reset on page reload. To permanently save new events, edit the `events` array near the bottom of `index.html` and re-upload the file to GitHub.

## Categories

| Color | Category |
|-------|----------|
| Pink | Drill / Dance |
| Yellow | Rehearsal |
| Purple | Travel |
| Green | Synergy |
| Orange | Cougarette Camp |
| Blue | Vacation |
| Bright green | Paid Gig |
| Light red | Practice |
