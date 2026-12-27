# Data Fossa

A minimalist pixel-art blog about data engineering, Salesforce and AI, built with Jekyll and hosted on GitHub Pages.

## Write a new post

1. Create a file in `_posts/` named `YYYY-MM-DD-short-title.md`, for example `_posts/2027-01-05-cdc-into-salesforce.md`.
2. Start it with front matter:

   ```yaml
   ---
   title: "Streaming CDC events into Salesforce"
   date: 2027-01-05
   tags: [data, salesforce]     # any of: data, salesforce, ai
   excerpt: "One-line summary shown on the home page."
   ---
   ```

3. Write the article in Markdown below it. Code blocks get syntax colours, for example ```` ```sql ````, ```` ```python ```` or ```` ```apex ````.
4. Put images in `assets/img/` and reference them as `![alt text](/assets/img/diagram.png)`.
5. Commit and push. The site rebuilds in about a minute.

Posts dated in the future are not published until that date.

## Change things

| What | Where |
|---|---|
| Site title, tagline, URL, footer links | `_config.yml` |
| Topics (tag key and display name) | `topics:` in `_config.yml`, plus a colour in `assets/css/main.css` and an icon in `_includes/tag-icon.html` |
| Colours and fonts | `:root` at the top of `assets/css/main.css` |
| About page | `about.md` |
| Logo / favicon | `_includes/shovel.svg`, `assets/favicon.svg` |

## First deploy to GitHub Pages

1. On GitHub, create a **public** repository named exactly `<your-username>.github.io`.
2. In `_config.yml`, set `url: "https://<your-username>.github.io"` and, optionally, `github_username`.
3. From this folder:

   ```sh
   git init -b main
   git add .
   git commit -m "Initial Data Fossa site"
   git remote add origin https://github.com/<your-username>/<your-username>.github.io.git
   git push -u origin main
   ```

4. In the repository, open **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
5. Watch the **Actions** tab. When "pages build and deployment" turns green, the site is live at `https://<your-username>.github.io`.

## Optional: preview locally

You need Ruby for this. GitHub builds the site without it.

```sh
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.
