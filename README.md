# Wayne County EMA Website

Modern redesign of the Wayne County Emergency Management Agency site. Built by Cornerstone Web Solutions.

## Links

- GitHub Pages copy: https://mattjake1997-lab.github.io/EMA-WAYCO/
- Cloudflare copy: find the address on the project's **Deployments** tab in Cloudflare

## How it works

- Single file: `index.html`
- Events, members, guides, announcement and contact info are edited in a Google Sheet (shared as "Anyone with the link: Viewer")
- Contact form sends through a Google Apps Script to the director's email

## Suspend the site (non-payment)

The real site stays safe on `main`. The `suspended` branch holds a "Temporarily Unavailable" page.

**Cloudflare:** Project → Settings → Build → Branch control → pencil → set Production branch to `suspended` → save.
**GitHub Pages:** Repo → Settings → Pages → switch branch to `suspended`.

## Restore the site

Set the production branch back to `main` in the same place. Live again in about a minute.

Do not click **Disconnect** in Cloudflare. It freezes the site instead of turning it off.

## Current status: SUSPENDED

`index.html` on `main` is currently the suspended notice. The full site is saved on the `live-backup` branch.
To restore: `git checkout live-backup -- index.html`, commit, and push to `main`.
