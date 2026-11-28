# Ozen Homoeopathic Clinic — website

Website of **Dr. Bhargav Bhanabhagwanwala (B.H.M.S.)**, Consulting Homoeopath
G-2, Corner Point, Opp. Sejal Apt., Beside Petrol Pump, Near Science Centre, Citylight, Surat 395007
Mobile / WhatsApp: +91 98244 35554

A single-page website that also installs as an app on phones (Add to Home Screen).

## Put it live on GitHub Pages

1. On GitHub, create a new **public** repository (for example `ozen`).
2. Click **Add file → Upload files**, drag in **everything inside this folder** (all the files — there are no folders), then **Commit changes**.
   `index.html` must sit at the top of the repository, not inside another folder.
3. Go to **Settings → Pages**. Under *Build and deployment* choose **Deploy from a branch**, branch **main**, folder **/ (root)**, and **Save**.
4. After 1–2 minutes the site is live at `https://<your-username>.github.io/ozen/`.

## Making changes

| What | Where |
|---|---|
| WhatsApp / phone number | `index.html` — search for `919824435554` |
| Clinic hours | `index.html` — search for `Clinic hours` (also the time slots in the script: `slots`) |
| Doctor bio | `index.html` — section `id="doctor"` |
| Conditions list | `index.html` — the `conds` list in the script |
| Doctor photo | replace `dr-bhargav.jpg` (keep the same name) |

After any change, open `sw.js` and change `ozen-v2` to `ozen-v3` (and so on) so phones load the new version.

## Own domain (optional)

Buy a domain (e.g. `ozenhomoeopathy.in`), add it in **Settings → Pages → Custom domain**, and point the domain's DNS to GitHub Pages as GitHub explains on that page.
