# Orbital Crash — Privacy Policy

The published privacy policy for **Orbital Crash** (iOS, `com.orbitalcrash.game`), bilingual
English / 한국어. Live at:

**https://kdman98.github.io/orbital-crash-privacy/**

That URL is registered with Apple. Nothing else in this repo matters.

## Why this is its own repo

It used to live beside the game, at `kdman98.github.io/orbital-crash/privacy.html`. On
2026-08-24 the game's repo was made private — which does not just unpublish its GitHub Pages
site, it **deletes the site configuration** — and the policy URL 404'd along with the game.
Pages cannot serve a private repo without a paid plan.

Apple requires the policy URL to be publicly reachable with no login and no redirect. Holding it
here means that requirement no longer depends on whether the game's source happens to be public.
**Do not fold this back into the game repo.**

## Keep in mind

- ⚠️ **`index.html` makes a claim about the game's CSP** — that `connect-src` is `'self'`. That
  directive has flip-flopped `'none' → 'self' → 'none' → 'self'` in the game's history, and this
  sentence is coupled to it across a repo boundary with nothing checking the link. If you change
  the CSP in the game, change the wording here.
- The page is deliberately **one self-contained file**: no external fonts, scripts, or images, so
  it cannot fail to render for an App Review reader on an unknown network.
- Changing the policy means bumping the effective date in `index.html`, as the "Changes to this
  policy" section promises.
- `.nojekyll` is present so Pages serves the files verbatim rather than running them through Jekyll.
