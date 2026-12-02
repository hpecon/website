# henrikpetri.com

A one-page academic website in plain HTML and CSS. There's no build step and no subscription, and you can host it for free on GitHub Pages.

```
index.html      The whole site: About, Working papers, Publications
style.css       All styling (colours, fonts, buttons)
research.html   Redirects the old address /research to index.html#research
pagecv.html     Redirects the old address /pagecv to cv.pdf
CNAME           Tells GitHub Pages to serve the site at www.henrikpetri.com
s/              Paper PDFs (same folder name as on Squarespace, so old PDF links keep working)
cv.pdf          Your CV (add this)
```

## Editing papers

Open `index.html`. Each paper is one `<li class="paper"> … </li>` block.

- **To add a paper,** copy a block and change the text. Numbers update automatically.
- **Buttons:** `<a class="btn" href="…">PDF</a>`. Use any label you like, such as Journal, PDF, SSRN, Slides or Online appendix.
- **Interactive version of a paper:** make it the first button, like this:
  `<a class="btn btn-interactive" href="LINK">Interactive</a>`
  It appears as a filled green button with a small play icon. There's a commented-out example on *Irrational Random Utility Models*. Delete `<!--` and `-->` around it and add the link.
- **PDFs** go in the `s/` folder and are linked as `href="s/FILENAME.pdf"`.

On GitHub you can edit `index.html` in the browser: click the file, then the pencil icon, then **Commit changes**. The site updates within a minute or two.

## 1. Before leaving Squarespace: download your PDFs

Save each of these files into the `s/` folder with exactly the same file name:

- https://www.henrikpetri.com/s/2binaryRUM.pdf
- https://www.henrikpetri.com/s/LexMaj202307.pdf
- https://www.henrikpetri.com/s/binarySCRUM_202211.pdf
- https://www.henrikpetri.com/s/JPErev.pdf
- https://www.henrikpetri.com/s/IRUM2025.pdf
- https://www.henrikpetri.com/s/RSM2025het2.pdf
- https://www.henrikpetri.com/s/CharBF2401.pdf
- https://www.henrikpetri.com/s/Logit_MV2403.pdf
- https://www.henrikpetri.com/s/MismeasuredData.pdf
- https://www.henrikpetri.com/s/MData_online_appendix.pdf

Put your CV in the main folder as `cv.pdf`.

## 2. Put the site on GitHub Pages

1. Sign in at github.com, or create a free account.
2. Click **New repository**, name it `website`, make it **Public**, and create it.
3. Click **uploading an existing file**, drag in everything in this folder (including the `s` folder), then click **Commit changes**.
4. Go to **Settings → Pages**. Choose **Deploy from a branch**, then branch **main** and folder **/ (root)**, and click **Save**.
5. In **Custom domain** on the same page, enter `www.henrikpetri.com` and click **Save**.

## 3. Point the GoDaddy domain at GitHub

In GoDaddy, go to **Domain Portfolio → henrikpetri.com → DNS**. Change these records:

| Type  | Name | Old value (Squarespace)    | New value                  |
|-------|------|----------------------------|----------------------------|
| A     | @    | 198.185.159.144            | 185.199.108.153            |
| A     | @    | 198.185.159.145            | 185.199.109.153            |
| A     | @    | 198.49.23.144              | 185.199.110.153            |
| A     | @    | 198.49.23.145              | 185.199.111.153            |
| CNAME | www  | ext-sq.squarespace.com     | `YOUR-GITHUB-USERNAME.github.io` |

Delete a CNAME pointing to `verify.squarespace.com`, if there is one. **Don't touch** the NS, SOA, MX or TXT records.

DNS changes usually take effect within an hour, but can take up to 48 hours. When **Settings → Pages** on GitHub shows the domain check passing, tick **Enforce HTTPS**.

## 4. Cancel the Squarespace website plan

Only cancel once the new site is live at henrikpetri.com. The domain stays with GoDaddy, so cancelling doesn't affect it.
