# pedaalemmer.github.io

The public website of Lazy Pharaoh and Mosaic Blast: Egypt, served by GitHub Pages at
<https://pedaalemmer.github.io/>. Plain HTML, no build step: push to `main` and it is live within a minute.

| Page | English | Dutch |
|---|---|---|
| Home | `index.html` | `nl/index.html` |
| Privacy policy (store link) | `privacy.html` | `nl/privacy.html` |
| Support (store link) | `support.html` | `nl/support.html` |

`app-ads.txt` must stay at the root. AdMob reads it from the developer website in the store listing.

## Fill in before the store listings

- The contact address is lazypharao@gmail.com.
- The KvK number: the three makers are registering Lazy Pharaoh at the KvK. Once it has a number, add it to the
  "Who is responsible" part of `privacy.html` and `nl/privacy.html` (a comment shows where) and to the footer of
  every page, and change the date at the top of both privacy pages.
- `app-ads.txt`: the line from AdMob, without the `#` in front.

## Keep in step with the game

The privacy policy describes the game as planned in `docs/release-checklist.md` of the game repo: local saves only,
AdMob interstitials with a consent message, a "Remove ads" purchase, no back-end. If the game starts collecting
anything else (Firebase, an account, a server), change the policy and the date at the top **before** releasing that
version. The menu names used here ("Settings > Privacy settings", "Restore purchases") must match the game.

This is not legal advice. Have the privacy policy checked if unsure.
