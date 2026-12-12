# Stage Timer

A single-page count-up speech timer. Black screen, then green, amber and red at
times you set, with a distinct sound at each and a repeating alarm at red (one
burst, about 10 seconds of quiet, then two bursts, then three, and so on) until
you silence it. No accounts, no network calls, no data leaves the device.

A "Count down instead of up" switch flips it to a countdown: set the speech
length, and how much time should be left at green and at amber. Red comes at
zero, and the clock keeps counting overtime past it (−0:05).

"Demo the cues" opens the timer screen with your settings and a Show next
button, for explaining the signals to a group. Each tap jumps the clock to the
next signal (green, amber, red) with its color, flash and sound, and the clock
keeps running from there. After red only Close (and Silence) remain.

## Files

- `index.html` — the whole app: markup, styles, logic, sounds
- `manifest.webmanifest` — name, icons, standalone display
- `sw.js` — service worker, caches the app so it runs with no signal
- `icons/` — 192, 512, 512 maskable, and the Apple touch icon

## Put it on GitHub Pages

1. Create a repo, e.g. `stage-timer`, and push these files at the root.

   ```
   git init
   git add .
   git commit -m "Stage timer"
   git branch -M main
   git remote add origin git@github.com:YOURNAME/stage-timer.git
   git push -u origin main
   ```

2. Repo, Settings, Pages. Source: Deploy from a branch. Branch: `main`, folder `/ (root)`. Save.
3. Wait a minute, then open `https://YOURNAME.github.io/stage-timer/`.

Paths are all relative, so the subdirectory URL works without changes. Pages
serves over HTTPS, which the screen wake lock requires.

## Deploy to Cloudflare Pages

The live site is https://stage-timer-9ml.pages.dev/ (project `stage-timer`,
direct upload, production branch `main`). Wrangler needs a one-time login:

```
npx wrangler@latest login
```

On Windows PowerShell, call `npx.cmd` instead of `npx` if script execution is
disabled. Then deploy from this folder:

```
npx wrangler@latest pages deploy . --project-name stage-timer --branch main --commit-dirty=true
```

## Install on the iPhone

Open the Pages URL in Safari, tap Share, then Add to Home Screen. It launches
full-screen with no address bar, and the service worker means it opens with the
phone in airplane mode too.

## Shipping a change

Push to `main`. The GitHub Actions workflow in `.github/workflows/deploy.yml`
deploys to Cloudflare Pages, stamps the cache version in `sw.js` with the
commit, so installed phones pick up the new copy, and writes the publish date
and time (Pacific) into the version line at the bottom of the page. It needs two repo secrets,
`CLOUDFLARE_API_TOKEN` (Account, Cloudflare Pages, Edit) and
`CLOUDFLARE_ACCOUNT_ID`; without them the workflow skips the deploy. You can
also rerun it by hand from the Actions tab.

After a deploy, open the app twice: the first launch fetches the new worker,
the second runs it.

## Known limits

- On iOS 17 and later the app asks for the "playback" audio session, so the
  cues play when the device is muted. Older iOS mutes them: ringer on, volume up.
- Safari can release the wake lock on low battery or in Low Power Mode. Set
  Auto-Lock to Never for anything that matters, and keep the phone plugged in.
- Wake lock needs iOS 16.4 or later, and in home-screen apps specifically it was
  broken by an Apple bug until iOS 18.4.
- If the screen does sleep, the clock stays correct because it reads wall time,
  but cues may not fire until the screen wakes.
- The display font comes from Google Fonts and is cached after the first online
  load. Offline before that, it falls back to the system font. Everything else
  works regardless.
