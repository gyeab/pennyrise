# PennyRise Public Website (GitHub Pages)

This folder contains the static Privacy Policy, Support, and landing pages for **PennyRise**.
Publish **only this folder** to a separate public GitHub repository (`gyeab/pennyrise`) so your iOS app source code stays private.

## Publish Steps

```bash
cd /Users/sweetb0y/Desktop/cost_track/pennyrise-site
git init
git branch -M main
git add .
git commit -m "Add PennyRise landing, privacy policy, and support pages"
git remote add origin https://github.com/gyeab/pennyrise.git
git push -u origin main
```

Then on GitHub:
1. Open `https://github.com/gyeab/pennyrise` → **Settings → Pages**.
2. Under **Build and deployment → Source**, choose **Deploy from a branch**.
3. Select branch **`main`** and folder **`/ (root)`**, then click **Save**.
4. Wait ~1 minute and verify these live URLs:
   - `https://gyeab.github.io/pennyrise/`
   - `https://gyeab.github.io/pennyrise/privacy.html`
   - `https://gyeab.github.io/pennyrise/support.html`
