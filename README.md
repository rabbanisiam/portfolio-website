# A K M Golam Rabbani — Portfolio Website

Dark premium portfolio (Graphic Design & Video Editing) with a 5-colour theme
switcher (Blue, Purple, **Light Green** default, Yellow, Orange).
Hosted free on **Vercel**, edited through **Pages CMS** — no code needed
for day-to-day content changes.

Repository: `rabbanisiam/portfolio-website`

## How the site works

| File / folder | Purpose |
|---|---|
| `index.html` | The page design + rendering code. Contains a static fallback copy of the content. |
| `content.json` | **All editable content** — profile, hero, about, stats, projects, services, skills, certificates, FAQ, contact, default theme colour. The page loads this file and renders from it. |
| `assets/` | Images used by the site (portrait + work thumbnails). |
| `assets/uploads/` | New images uploaded through Pages CMS land here. |
| `.pages.yml` | Pages CMS admin configuration (the editing forms). |
| `vercel.json` | Hosting settings (caching). `content.json` is never stale-cached, so edits show up right after deploy. |

If `content.json` ever fails to load, the page falls back to the static
content built into `index.html`, so the site never appears blank.

## Edit the site yourself (Pages CMS)

1. Go to **https://app.pagescms.org** and sign in with your **GitHub** account
   (the same account that owns this repository: `rabbanisiam`).
2. If asked, install/authorize the **Pages CMS** GitHub app and give it access
   to the **`portfolio-website`** repository.
3. Open the **`rabbanisiam/portfolio-website`** repository (branch: `main`).
4. Click **Portfolio Content**. You will see sections: Theme, Profile, Hero,
   About, Selected Work, Services, Skills, Certificates, FAQ, Contact.
5. Edit any text, price, percentage, link, or list item. Use the **+** buttons
   to add projects/services/FAQs, drag to reorder, and the trash icon to remove.
6. To change an image, click the image field and either pick an existing upload
   or **upload a new image** (it is saved into `assets/uploads/`).
   - For project thumbnails, also update **Image width / height** with the new
     image's real pixel size so the thumbnail keeps its true shape, fully visible.
7. Click **Save** (top right). Pages CMS commits the change to GitHub for you.
8. Wait about 30–60 seconds. Vercel detects the commit and redeploys the live
   site automatically — then refresh your portfolio URL to see the update.

That Save click is your publish button. There is no separate deploy step.

### Tips

- **Default theme colour:** Theme → Default theme colour. Visitors can still
  switch colours themselves with the gear (Settings) button on the site.
- **Line breaks** in headings: press Enter in the field where the line should break.
- **WhatsApp number:** digits only with country code, e.g. `8801518924889`.
  Every "Start a Project" / service button uses this number automatically.
- **Project categories** must stay one of: Social Media Creative, Book Cover,
  Brand Design, Presentation, Canva Design — they power the All Work filters.
- Made a mistake? Every save is a GitHub commit, so any earlier version can be
  restored from the repository history.

## Deployment (Vercel)

- The Vercel project is connected to this GitHub repository.
- Every commit to `main` (including Pages CMS saves) triggers a production
  deployment automatically. No build command is needed — it is a static site.
- The live URL is shown in the Vercel dashboard under the project
  (e.g. `https://portfolio-website-....vercel.app`). A custom domain can be
  added later in Vercel → Project → Settings → Domains.

## What is NOT editable in Pages CMS

- Page layout, colours of the 5 themes, fonts, animations (in `index.html`).
- Navigation menu items (About / Work / Services / Skills / Certificates / Contact).
- Contact form labels (the form opens the visitor's email app, addressed to the
  email set in Contact settings).

Ask Muse (Angel Sokhina) for design/layout changes — she will update the code
and push it; your content edits in Pages CMS are preserved.

## Local preview (optional)

```bash
python3 -m http.server 8000
# open http://localhost:8000
```
