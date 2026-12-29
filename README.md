# pedaalemmer.github.io

The public website of Lazy Pharaoh, Mosaic Blast: Egypt, Gem Tiles and Strait Face, served by GitHub Pages at
<https://pedaalemmer.github.io/>. Plain HTML, no build step: push to `main` and it is live within a minute.

| Page | English | Dutch |
|---|---|---|
| Home | `index.html` | `nl/index.html` |
| Privacy policy (store link) | `privacy.html` | `nl/privacy.html` |
| Support (store link) | `support.html` | `nl/support.html` |
| Gem Tiles home | `gem-tiles/index.html` | `nl/gem-tiles/index.html` |
| Gem Tiles privacy policy (store link) | `gem-tiles/privacy.html` | `nl/gem-tiles/privacy.html` |
| Gem Tiles support (store link) | `gem-tiles/support.html` | `nl/gem-tiles/support.html` |
| Strait Face home | `strait-face/index.html` | `nl/strait-face/index.html` |
| Strait Face privacy policy (linked in the game) | `strait-face/privacy.html` | `nl/strait-face/privacy.html` |
| Strait Face terms of use (linked in the game) | `strait-face/terms.html` | `nl/strait-face/terms.html` |
| Strait Face support | `strait-face/support.html` | `nl/strait-face/support.html` |

The Mosaic Blast pages stay where they are: their addresses may already be in its store listings.
The Gem Tiles game opens `gem-tiles/` (or `nl/gem-tiles/` in Dutch) from its credits screen.

`app-ads.txt` must stay at the root. AdMob reads it from the developer website in the store listing. One AdMob
account serves all our games, so one line covers them all.

## Fill in before the store listings

- The contact address is lazypharao@gmail.com.
- The KvK number: the three makers are registering Lazy Pharaoh at the KvK. Once it has a number, add it to the
  "Who is responsible" part of every privacy page (`privacy.html`, `nl/privacy.html` and the two in
  `gem-tiles/`; a comment shows where) and to the footer of
  every page, and change the date at the top of both privacy pages.
- `app-ads.txt`: the line from AdMob, without the `#` in front.

## Keep in step with the game

Strait Face has no ads, purchases or network use yet, and its pages say so. Change them and their dates before that changes.

Each privacy policy describes its game as planned in `docs/release-checklist.md` of the game repo: local saves only,
AdMob interstitials with a consent message, a "Remove ads" purchase, no back-end. If the game starts collecting
anything else (Firebase, an account, a server), change the policy and the date at the top **before** releasing that
version. The menu names used here ("Settings > Privacy settings", "Restore purchases") must match the game.

This is not legal advice. Have the privacy policy checked if unsure.
