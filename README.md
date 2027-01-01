# SLE Network website

Static site for Stellar Lion Entertainment Network, with the SLE Markets football statistics page.

| File | What it is |
| --- | --- |
| `index.html` | SLE Network home page |
| `markets.html` | SLE Markets (opens inside the home page) |
| `404.html` | Page shown for unknown addresses |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

Keep `index.html` and `markets.html` in the same folder.

## Publish on GitHub Pages

1. Sign in at github.com and click **New repository**. Name it (for example `sle-network`), keep it **Public**, and create it.
2. Click **uploading an existing file**, drag in every file from this folder (including `.nojekyll`), and click **Commit changes**.
3. Open **Settings > Pages**. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose branch **main** and folder **/ (root)**, then **Save**.
4. After a minute or two your site is live at `https://YOUR-USERNAME.github.io/sle-network/`.

## Show it in Google Sites

1. Edit your Google Site and choose **Insert > Embed > By URL**.
2. Paste the GitHub Pages address (it must start with `https://`) and click **Insert**.
3. Drag the block's corners to make it full width and about 900 px tall, then publish.

## Updating the football data

Edit the data in `markets.html` (the `LG` block near the top of the script), commit the change on GitHub, and the site refreshes in a minute or two.

## Notes

- The site loads Tailwind CSS, Lucide icons and IBM Plex Mono from public CDNs, so visitors need an internet connection.
- Football statistics are for information and entertainment only and are not betting or financial advice.
