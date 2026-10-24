# andrewyxliang.com — setup & editing

## One-time setup

1. **Create the repo.** On GitHub, create an empty **public** repo named `mokuroh54.github.io`. Don't add a README.
2. **Push this folder:**
   ```bash
   cd ~/Documents/Personal/projects/mokuroh54.github.io
   git push -u origin main
   ```
3. **Wait for the build.** The "Deploy site" workflow runs under the **Actions** tab, takes about 3–5 minutes, and creates a `gh-pages` branch. If it fails with a permissions error, go to **Settings → Actions → General → Workflow permissions**, choose **Read and write**, and re-run it.
4. **Turn on Pages.** In **Settings → Pages**, set **Source** to *Deploy from a branch*, then pick **gh-pages** and **/ (root)**. Under **Custom domain**, enter `andrewyxliang.com`.
5. **Set up DNS in Porkbun.** Go to Domain Management, click **DNS** next to andrewyxliang.com, and first **delete** the default `ALIAS`/`CNAME` records that point to `pixie.porkbun.com`. Then add:

   | Type  | Host | Answer              |
   |-------|------|---------------------|
   | A     | (blank) | 185.199.108.153  |
   | A     | (blank) | 185.199.109.153  |
   | A     | (blank) | 185.199.110.153  |
   | A     | (blank) | 185.199.111.153  |
   | CNAME | www  | mokuroh54.github.io |

6. **Enable HTTPS.** Once the DNS check in Settings → Pages turns green (anywhere from minutes to an hour), tick **Enforce HTTPS**.
7. **Verify the domain (optional).** Under your *account* **Settings → Pages → Add a domain**, verify the domain so no one else can claim it.

## Editing

| What | File |
|---|---|
| Bio | `_pages/about.md` |
| Photo | save it as `assets/img/prof_pic.jpg`, then uncomment `image:` in `_pages/about.md` |
| Email / GitHub / LinkedIn / Scholar / CV link | `_data/socials.yml` |
| Publications | `_bibliography/papers.bib` (`selected = {true}` shows a paper on the home page) |
| Projects | `_projects/*.md` (`category` and `importance` control grouping and order) |
| News items | add files to `_news/` and set `announcements.enabled: true` in `about.md` |
| Blog posts / writeups | add `_posts/YYYY-MM-DD-title.md` and set `nav: true` in `_pages/blog.md` |

Commit and push, and the site redeploys automatically in a few minutes.

**Preview locally (optional):** run `bundle install`, then `bundle exec jekyll serve`, then open http://localhost:4000.
