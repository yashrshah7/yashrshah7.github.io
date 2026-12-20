# Yash Shah: portfolio

Plain HTML, no build step. Files in this folder:
- `index.html` (the site; photo and icon are embedded)
- `Yash_Shah_Resume.pdf` (opened by "View Résumé", downloaded by "Download Résumé")
- `og.png` (1200×630 image shown when the link is shared on LinkedIn, WhatsApp, etc.)

## Deploy on GitHub Pages (free)
1. On GitHub, create a **public** repo named exactly `yashrshah7.github.io`.
2. Upload all three files to the repo root (Add file → Upload files → Commit).
3. Repo **Settings → Pages → Source: Deploy from a branch → main / (root) → Save**.
4. After 1–2 minutes the site is live at **https://yashrshah7.github.io/** (the canonical and og: tags already point there).

Netlify alternative: drag this folder onto app.netlify.com/drop, then update the three `yashrshah7.github.io` URLs in the `<head>` of `index.html` to your new address.

## Test after it goes live
- [ ] Open the URL on your phone (mobile data) and a laptop.
- [ ] "View Résumé" opens the PDF; "Download Résumé" saves `Yash_Shah_Resume.pdf`.
- [ ] Project links open the right repos.
- [ ] Paste the URL at linkedin.com/post-inspector and click Inspect: you should see the title, description and preview image.
