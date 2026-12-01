# Surfin' Dogs

A 16-bit surfing game in a single HTML file. It works on desktop and mobile: players choose **DESKTOP** or **MOBILE** on the title screen.

© BK&SOFT 1996

## What's in this repo

| File | What it does |
|---|---|
| `index.html` | The whole game: art, music and code in one file |
| `_headers` | Only lets the game be embedded on your own sites (see **Allowed sites**) |
| `netlify.toml` | Tells Netlify there's nothing to build and to serve this folder as-is |
| `.gitignore` | Keeps junk files like `.DS_Store` out of the repo |

---

## 1. Put the files on GitHub

1. Go to **github.com** and click **New** (top-left, next to Repositories), or the **+** menu → **New repository**.
2. Name it something like `surfin-dogs`, choose **Private** or **Public**, and click **Create repository**.
3. On the new repo's page, click **uploading an existing file**, or **Add file → Upload files**.
4. Drag in the **contents** of this folder: `index.html`, `_headers`, `netlify.toml`, `README.md` and `.gitignore`. Drag the files themselves, not the folder that holds them, so they sit at the top of the repo.
   - If `.gitignore` doesn't show in your file browser, that's fine. Files starting with a dot are hidden on Mac. Press **Cmd + Shift + .** to show them, or skip it.
5. Click **Commit changes**.

`index.html` is about 16MB. That's under GitHub's 25MB upload limit, so it uploads fine.

---

## 2. Deploy it on Netlify

**New site:**

1. Go to **app.netlify.com** → **Add new site** (or **Add new project**) → **Import an existing project**.
2. Choose **GitHub**, allow access if asked, and pick the `surfin-dogs` repo.
3. Leave the build settings empty. `netlify.toml` already says there's no build command and that the publish directory is the top of the repo.
4. Click **Deploy**. When it finishes you'll get an address like `https://something.netlify.app`. You can rename it under **Site configuration → Change site name**, e.g. `surfindogs`.

**Or connect it to your existing `surfindogs` site** to keep its address:

1. Open the site in Netlify → **Site configuration → Build & deploy → Continuous deployment**.
2. Choose **Link repository**, pick GitHub and the `surfin-dogs` repo, and leave the build settings empty.

**Updating the game later:** upload the new `index.html` to the repo, replacing the old one, and commit. Netlify redeploys automatically within a minute. Every deploy stays in the **Deploys** tab, so you can roll back to an earlier one with **Publish deploy**.

---

## 3. Embed it in a page

Use an iframe pointing at your Netlify address. Swap in your site's name:

```html
<iframe src="https://surfindogs.netlify.app/" title="Surfin' Dogs"
  allow="autoplay; fullscreen" allowfullscreen
  style="display:block; width:100%; max-width:960px; aspect-ratio:16/9; margin:0 auto; border:0; background:#000;"></iframe>
```

- **`allow="autoplay; fullscreen" allowfullscreen`** is needed for sound and for phones going full-screen.
- **16:9 and up to 960px wide** matches the game's own size, so there's no black border.
- **Desktop:** players click the game first so the arrow keys and Space go to the game, not the page.
- **Android:** choosing MOBILE goes full-screen.
- **iPhone:** it plays inside the box, because iPhones don't let web pages go full-screen. Turning the phone sideways makes the box bigger.

---

## Allowed sites (`_headers`)

The game only loads inside iframes on these sites:

- the game's own site
- bryceschneider.com (with and without `www`)
- Cargo sites (`*.cargo.site`, for previewing in the Cargo editor)
- ideatown.netlify.app

On any other site it shows up blank. To allow another site, add its address to the end of the line in `_headers`, separated by a space, then commit:

```
/*
  Content-Security-Policy: frame-ancestors 'self' https://bryceschneider.com https://www.bryceschneider.com https://*.cargo.site https://ideatown.netlify.app https://another-site.com
```

This controls where the game can be **embedded**. Anyone with the direct link can still open it on its own.

---

## High scores (Firebase)

Scores are saved worldwide in the Firebase project `surfin-dogs`. The connection details are inside `index.html`, so nothing needs setting up on Netlify.

- **Score limit:** in the Firebase console, open **Firestore Database → Rules** and make sure the limit reads `request.resource.data.score <= 999999999`.
- **Removing junk scores:** open **Firestore Database → Data → scores** and delete the entries.
- **Offline:** if Firebase can't be reached, the high score screen shows the scores saved on that device instead.

---

## Controls

| Action | Desktop | Mobile |
|---|---|---|
| Shred (move) | Arrow keys | Arrow buttons (right) |
| Trick | Space | SPACE button (left) |
| Aerial (beats enemies & bosses, uses stamina) | Up + Space | Hold Up + tap SPACE |
| Menus | Space / Enter | Tap the screen or SPACE |
