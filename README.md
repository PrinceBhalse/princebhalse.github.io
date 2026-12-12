# Gravity Master — website bundle

Ready to host on GitHub Pages. No build step, no external fonts, no JavaScript.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Public developer / game page |
| `privacy.html` | Privacy policy for Play Console, AdMob UMP and the store listing |
| `app-ads.txt` | AdMob authorised-seller file |
| `README.md` | This guide (can stay in the repo) |

## Recommended: GitHub Pages user site

`app-ads.txt` must live at the **root of the hostname**, not in a project subfolder. The simplest way is a repository named exactly `<username>.github.io`.

1. Create a public GitHub repository named `<username>.github.io` (replace `<username>` with your GitHub username).
2. Upload the contents of this `site/` folder to the **root** of that repository.
3. Repository **Settings → Pages**:
   - Source: **Deploy from a branch**
   - Branch: `main`
   - Folder: `/ (root)`
   - Save.
4. Wait for the Pages deployment, then open:
   - `https://<username>.github.io/`
   - `https://<username>.github.io/privacy.html`
   - `https://<username>.github.io/app-ads.txt`
5. Use these exact values:
   - Play Console **Developer website**: `https://<username>.github.io`
   - Play Console **Privacy policy**: `https://<username>.github.io/privacy.html`
   - AdMob / UMP privacy policy URL: `https://<username>.github.io/privacy.html`
6. In AdMob, after the app is listed with that developer website, wait 24 hours and check **Apps → app-ads.txt → Check for updates**.

> Do **not** put this in a project repository such as `<username>.github.io/gravity-master`. AdMob checks `https://<hostname>/app-ads.txt`, so a file at `/gravity-master/app-ads.txt` will not be found.

## Better long-term: custom domain

A custom domain (for example `gravitymaster.example.com` or `princebhalse.com`) is more reliable for:

- Google Play **organization account** website verification.
- AdMob `app-ads.txt` verification.
- A professional developer website.

To use one:

1. Buy a domain and add it under **Settings → Pages → Custom domain**.
2. Create the DNS records GitHub shows.
3. Put `app-ads.txt` at the domain root, so it is reachable at `https://yourdomain.com/app-ads.txt`.
4. Set the Play Console developer website to `https://yourdomain.com` (not a subfolder), and the privacy URL to `https://yourdomain.com/privacy.html`.
5. If you add a `CNAME` file, it must contain only the domain name.

If GitHub Pages redirects the `github.io` address to your custom domain, use the custom domain everywhere in Play Console and AdMob. Do not mix the two.

## Organization account note

To convert a personal Play Console account to an organization account, Google requires:

- A verified organization website (via Google Search Console).
- An organization payments profile.
- A D-U-N-S number (unless you are a government organization).
- Organization registration documents; for India, a Udyam (MSME) certificate is accepted.

A custom domain is the safest choice for the organization website. A `github.io` page can be verified as a URL-prefix property in Search Console, but if Play Console rejects the association, move to a custom domain. The same domain must be used consistently for the Play listing, Search Console, AdMob and `app-ads.txt`.

## Updating the publisher

The pages currently say **Prince Bhalse** and use **princebhalse92@gmail.com**. When the company is registered, update:

- `privacy.html`: the “Who we are” section, contact block and footer.
- `index.html`: the footer and contact link.
- The effective date in `privacy.html`.

Keep the legal name consistent with the Udyam certificate, D-U-N-S record, Google payments profile and Play developer profile.

## Checks after deployment

- [ ] `https://<host>/app-ads.txt` returns exactly the Google line, as `text/plain`.
- [ ] `privacy.html` loads over HTTPS with no login.
- [ ] All links work while signed out.
- [ ] The privacy URL is pasted into Play Console and AdMob UMP.
- [ ] The developer website is the root host, not a subfolder.
- [ ] AdMob app-ads.txt status shows verified after the crawl.
