# peter-allen.co.uk

Plain HTML and CSS. There is no build step: GitHub Pages serves these files as they are.

## Pages
- `index.html`: About (home)
- `books/`: both books
- `research/`: CV link and publications
- `contact/`
- `book/`, `how-to-think-about-politics/`: redirects from the old WordPress addresses, so existing links keep working
- `assets/css/site.css`: all styling (colours and fonts are at the top)
- `assets/img/`, `assets/papers/`: images and the PDFs that used to be hosted on WordPress
- `assets/cv/Peter-Allen-CV.pdf`: your CV. To update it, replace this file with the new version, keeping the same name

## Editing
Open the page's `index.html` in any text editor, change the text, then commit and push. To add a publication, copy one `<li>…</li>` line in `research/index.html`.

## Publishing on GitHub Pages
1. Create a repository called `<your-username>.github.io` and upload the contents of this folder.
2. In the repository, open Settings → Pages and set the source to "Deploy from a branch", branch `main`, folder `/ (root)`.
3. The site appears at `https://<your-username>.github.io/` within a minute or two.

## Keeping www.peter-allen.co.uk
1. In Settings → Pages → Custom domain, enter `www.peter-allen.co.uk`. This adds a `CNAME` file.
2. At your domain registrar, add a CNAME record for `www` pointing to `<your-username>.github.io`, plus the four A records for the bare domain that GitHub lists in its docs.
3. Once the domain is verified, tick "Enforce HTTPS".

Note: the domain registration is separate from WordPress hosting. Make sure you keep paying for the domain itself, or move it to another registrar, before the WordPress plan ends.
