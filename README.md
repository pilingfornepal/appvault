# AppVault — free forever app download site

A single static page where you upload app builds and anyone can download them.
No server, no database, no monthly bill — it runs on GitHub Pages.

```
your-repo/
├── index.html        the whole site (UI + logic, no build step)
├── apps.json         the catalog (auto-updated when you publish)
├── apps/             uploaded binaries land here
└── .nojekyll         tells Pages to skip Jekyll
```

---

## 1. Put it online (5 minutes, no tools needed)

1. Create a **public** GitHub repository, e.g. `appvault` (Pages and free downloads need it public).
2. Upload `index.html`, `apps.json`, `.nojekyll` to the root of the repo (drag-and-drop in the browser works).
3. Create an empty folder `apps` in the repo, then add a `.gitkeep` file inside so the folder exists.
4. Go to **Settings → Pages**, Source = *Deploy from a branch*, Branch = `main`, Folder = `/ (root)`, Save.
5. Wait ~1 minute. Your site is live at:

```
https://YOUR-USERNAME.github.io/appvault/
```

Want the short root URL `https://YOUR-USERNAME.github.io/`? Name the repo `YOUR-USERNAME.github.io` instead.

## 2. Connect the admin panel once

1. Open your live site → **Admin → Setup**.
2. GitHub → *Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token*.
   - Repository access: **Only select repositories** → your repo.
   - Permissions: **Contents → Read and write**. Nothing else.
   - Expiration: your choice (90 days is fine; regenerate when it expires).
3. Paste username, repo name, branch (`main`), and the token into Setup → **Save & test**.

The token is saved in that browser's localStorage only. It is sent to `api.github.com` and nowhere else. Don't do this on a shared computer.

## 3. Publish an app

**Admin → Publish** → fill name / version / category / description → pick the file → **Publish app**.

What happens: the file is committed to `apps/`, the catalog `apps.json` is updated, GitHub Pages rebuilds, and the app shows up for every visitor in about a minute. Each app gets a permanent direct link:

```
https://github.com/USER/REPO/raw/main/apps/my-app-v1.0.0.apk
```

## File size limits

| Size | What to do |
| --- | --- |
| under ~45 MB | Upload straight from the panel |
| 45–100 MB | Works via the API but is slow; Releases is better |
| over 100 MB | Not possible in the repo — use GitHub Releases (below) |

**GitHub Releases route (any size):** repo → *Releases → Draft a new release* → attach your `.apk` → publish → copy the asset link (`…/releases/download/v1.0/app.apk`) → in Admin paste it into **"…or paste a download URL"** and publish. The file is hosted by GitHub, the catalog stays in `apps.json`.

## Custom domain (optional, still free)

Buy any cheap domain, add a `CNAME` file at the repo root containing only your domain (e.g. `apps.example.com`), then point a CNAME DNS record at `YOUR-USERNAME.github.io`. Turn on *Enforce HTTPS* in Settings → Pages.

## Editing things by hand

`apps.json` is plain JSON, so you can also edit it in the GitHub web editor:

```json
{
  "apps": [
    {
      "id": "a1b2c3d4",
      "name": "Fleet OPS",
      "version": "1.4.0",
      "category": "Tools",
      "desc": "Multi-site equipment tracking for field teams.",
      "notes": "- Offline sync\n- New dashboard",
      "icon": "🚜",
      "size": "24.5 MB",
      "url": "https://github.com/USER/REPO/raw/main/apps/fleet-ops-v1.4.0.apk",
      "added": "2026-12-15"
    }
  ]
}
```

`icon` accepts an emoji or an image URL. Missing fields are simply skipped.

## Notes

- The page reads `apps.json` from its own folder; if that fails (e.g. opened as a local file), it falls back to the copy stored in your browser.
- Deleting an app removes it from the catalog but leaves the binary in `apps/` — delete the file in GitHub if you want it gone for good.
- Everything here is client-side. There are no visitor accounts, no analytics, and no tracking.
