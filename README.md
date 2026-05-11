# hmlc-privacy-policy

Static privacy policy site for HMLC, hosted on GitHub Pages.

## Files

- `index.html` — the policy itself. Single page, no build step, no JS framework, no tracking.

## Local preview

Just open `index.html` in a browser. Or, from this directory:

```sh
python -m http.server 8000
# then visit http://localhost:8000
```

## Publishing to GitHub Pages

1. Create a public repo on GitHub (e.g. `hmlc/privacy-policy`).
2. Push this directory to it:
   ```sh
   git init
   git add .
   git commit -m "Initial privacy policy"
   git branch -M main
   git remote add origin git@github.com:<org>/<repo>.git
   git push -u origin main
   ```
3. In the repo on GitHub: **Settings → Pages → Source** = `Deploy from a branch`, **Branch** = `main`, **Folder** = `/ (root)`. Save.
4. After a minute, the site will be available at `https://<org>.github.io/<repo>/`.

For a custom domain (e.g. `privacy.hmlc.example`):

1. Add a `CNAME` file at the repo root containing only the domain name.
2. Point a `CNAME` DNS record for that subdomain at `<org>.github.io`.
3. Enable **Enforce HTTPS** in Pages settings once the certificate is provisioned.

## Things to fill in before publishing

- Replace **HMLC** with the full legal entity name if different.
- Confirm the contact email (currently `labella@timeshifter.com.br`).
- Review the third‑party services list in section 5 and remove anything you do not actually use.
- If you add analytics or in‑game ads later, update sections 3, 5, and 6 before shipping.
