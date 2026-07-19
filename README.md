# Soumen Banerjee — academic website

This is a plain static website prepared for `banerjee-soumen.github.io`. The permanent working copy is `C:\Users\Soumen\OneDrive\Code\Website`. It has no database, build step, analytics, cookies, trackers, third-party fonts, or runtime JavaScript.

The site is published at `https://banerjee-soumen.github.io/`. The files in this folder are the local working copy for reviewed updates.

## Preview locally

The most reliable preview uses a small local web server:

1. Open PowerShell or a terminal in this folder.
2. Run:

   ```text
   python -m http.server 8000
   ```

3. Visit `http://localhost:8000/` in a browser.
4. Stop the preview with `Ctrl+C`.

You can also open `index.html` directly, but a local server more closely matches GitHub Pages and makes it easier to test the 404 page and relative links.

## Update text

Edit the corresponding HTML file in a text editor:

- `index.html` — the complete one-page academic résumé, including appointments, education, research, abstracts, teaching, talk, and photography links;
- `research.html` — paper titles, coauthors, statuses, abstracts, and paper buttons;
- `teaching.html` — courses, teaching experience, and student feedback;
- `more.html` — talk, video link, photography copy, and Flickr links;
- `404.html` — custom not-found page.

The shared page design is in `assets/css/styles.css`. The LaTeX-style one-page CV treatment for the Home page is in `assets/css/resume.css`. Images are in `assets/images/`.

Keep factual changes synchronized where the same paper appears on both `index.html` and `research.html`. Do not change a publication or review status in only one place unless the difference is intentional.

## Add or update a publication

1. In `research.html`, copy an existing `<article class="paper-card">…</article>` block within the appropriate section.
2. Replace the title, coauthors, status, abstract, and Paper URL.
3. Use an `https://` URL for each external link.
4. If the work should also appear on the Home page, update the matching card in `index.html`.
5. Preview the page at both a wide and narrow browser width.
6. Re-run the external-link check before publishing.

## Deploy updates with GitHub Pages

1. Copy the contents of this folder into the root of the `banerjee-soumen.github.io` repository.
2. Review the changed files, then commit and push them to the repository’s default branch.
3. On GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select the default branch and `/(root)`, then save.

Because this site is already static, it needs no build workflow. The `.nojekyll` file tells GitHub Pages to serve the files directly. GitHub’s current instructions are in [Configuring a publishing source for your GitHub Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Connect a custom domain

Do this only after the GitHub Pages version works at `https://banerjee-soumen.github.io/`:

1. Verify the domain in your GitHub account settings to reduce takeover risk.
2. In the repository, open **Settings → Pages**, enter the custom domain, and save it before changing DNS.
3. For a `www` domain, create a DNS `CNAME` record pointing `www` to `banerjee-soumen.github.io`.
4. For an apex domain such as `example.com`, use the `A`, `ALIAS`, or `ANAME` records specified in GitHub’s current documentation. GitHub currently lists these IPv4 addresses:

   ```text
   185.199.108.153
   185.199.109.153
   185.199.110.153
   185.199.111.153
   ```

5. Avoid wildcard DNS records. Wait for DNS propagation, then enable **Enforce HTTPS** in the Pages settings when it becomes available.
6. Replace the `banerjee-soumen.github.io` URLs in canonical, Open Graph, `robots.txt`, and `sitemap.xml` metadata with the chosen custom domain.

See GitHub’s current guides to [managing a custom domain](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site) and [verifying a custom domain](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages).

## Pre-deployment checklist

- Review `CONTENT_REVIEW.md` and approve or reject each proposed factual correction.
- Review `LINK_REPORT.md`.
- Confirm the CV file is the intended public version.
- Confirm the email address and all publication statuses.
- Test Home, Research, Teaching, More, and a nonexistent URL.
- Upload or push the update only after final approval.
