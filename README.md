# J.A.R.V.I.S. — Galaxy S22 Ultra PWA Bundle

Unzip this folder and deploy it in ~2 minutes so your API key, GitHub PAT, voice settings, and Smart Memory Engine persist permanently on your phone.

## 1. Upload to GitHub
1. Create a **public** (or private with GitHub Pro) repository on GitHub, e.g. `jarvis-s22`.
2. Click **Add file → Upload files** and drag all 4 app files (`index.html`, `manifest.json`, `sw.js`, `icon.svg`) into the root of the repo.
3. Commit the files to `main`.

## 2. Enable GitHub Pages
1. Go to **Settings → Pages** in your repo.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Choose branch **`main`** and folder **`/ (root)`**, then click **Save**.
4. Wait ~1 minute and copy your live URL: `https://<your-username>.github.io/jarvis-s22/`.

## 3. Install on Your Galaxy S22 Ultra
1. Open your GitHub Pages URL in **Chrome** or **Samsung Internet**.
2. Tap the **Menu (⋮)** icon → **Add to Home screen** / **Install app**.
3. Open **J.A.R.V.I.S.** from your new home-screen icon (full-screen, no browser bar).
4. Open **Settings (gear icon)**, enter your Gemini API key once, pick your Gemma 4 model and Neural Voice, and tap **Save Configuration**.

## 4. Optional: Side Button / Back-Tap Trigger
- Open **Samsung Settings → Advanced features → Side button** (or **Good Lock → RegiStar → Back-Tap action**) and set double-press to open **J.A.R.V.I.S.**.
- In the app's **Deploy** tab, enter `<your-username>/jarvis-s22` and path `index.html` to enable **GitHub Self-Upgrade** commit checks.
