This fork builds on [ryanbr/TwitchAdSolutions](https://github.com/ryanbr/TwitchAdSolutions), the maintained continuation of [pixeltris/TwitchAdSolutions](https://github.com/pixeltris/TwitchAdSolutions) (archived). It follows ryanbr's scripts and adds its own fixes on top, listed in [CHANGELOG.md](CHANGELOG.md). Fork releases add a fourth number to ryanbr's version, e.g. vaft `68.5.59.1`. Install from the links below to get this fork's updates, and report problems in this repository's issues.

# TwitchAdSolutions

This repo aims to provide multiple solutions for blocking Twitch ads.

**Don't combine Twitch specific ad blockers.** That includes two copies of the same script: your userscript manager treats this fork's scripts and ryanbr's as different scripts, so remove the old one when you switch.

## Recommendations

Proxies are the most reliable way of avoiding ads ([buffering / downtime info](full-list.md#proxy-issues)).

- `TTV LOL PRO` - [chrome](https://chrome.google.com/webstore/detail/ttv-lol-pro/bpaoeijjlplfjbagceilcgbkcdjbomjd) / [firefox](https://addons.mozilla.org/addon/ttv-lol-pro/) / [code](https://github.com/younesaassila/ttv-lol-pro)

Alternatively:

- `Twitch Turbo` - https://www.twitch.tv/turbo
- `Alternate Player for Twitch.tv` - [chrome](https://chrome.google.com/webstore/detail/alternate-player-for-twit/bhplkbgoehhhddaoolmakpocnenplmhf) / [firefox](https://addons.mozilla.org/en-US/firefox/addon/twitch_5/)
- `AdGuard Extra` - [chrome](https://chrome.google.com/webstore/detail/adguard-extra-beta/mglpocjcjbekdckiahfhagndealpkpbj) / [firefox](https://github.com/AdguardTeam/AdGuardExtra/#firefox) / [userscript](https://userscripts.adtidy.org/release/adguard-extra/1.0/adguard-extra.user.js)
- `vaft` - see below

[Read this for a full list and descriptions.](full-list.md)

[Also see this list maintained by @zGato.](https://github.com/zGato/ScrewTwitchAds)

## Scripts

**There are better / easier to use methods in the above recommendations.**

- vaft - [userscript](https://github.com/Aravind-Sidharthan/TwitchAdSolutions/raw/master/vaft/vaft.user.js) / [ublock](https://raw.githubusercontent.com/Aravind-Sidharthan/TwitchAdSolutions/master/vaft/vaft-ublock-origin.js) / [ublock (permalink)](https://raw.githubusercontent.com/Aravind-Sidharthan/TwitchAdSolutions/9204362074792fe3f554723f31b63aedc60db54d/vaft/vaft-ublock-origin.js)
  - Attempts to get a clean stream as fast as it can
  - If it fails to get a clean stream it removes ad segments (no playback until ad-free stream is found)
- video-swap-new - [userscript](https://github.com/Aravind-Sidharthan/TwitchAdSolutions/raw/master/video-swap-new/video-swap-new.user.js) / [ublock](https://raw.githubusercontent.com/Aravind-Sidharthan/TwitchAdSolutions/master/video-swap-new/video-swap-new-ublock-origin.js) / [ublock (permalink)](https://raw.githubusercontent.com/Aravind-Sidharthan/TwitchAdSolutions/9204362074792fe3f554723f31b63aedc60db54d/video-swap-new/video-swap-new-ublock-origin.js)
  - Attempts to get a clean stream
  - If it fails to get a clean stream it removes ad segments (no playback until ad-free stream is found)
  - Not recommended, `vaft` is a better script

## Applying a script (uBlock Origin)

*uBlock Origin needs Manifest V2. Chrome no longer runs it, and uBlock Origin Lite has no `userResourcesLocation` setting, so on Chrome (and other browsers that have dropped Manifest V2) use the userscript instead. Firefox is unaffected.*

- Navigate to the uBlock Origin Dashboard (the extension options)
- Under the `My filters` tab add `twitch.tv##+js(twitch-videoad)`.
- Under the `Settings` tab, enable `I am an advanced user`, then click the cog that appears. Modify the value of `userResourcesLocation` from `unset` to the full url of the solution you wish to use (if a url is already in use, add a space after the existing url). e.g. `userResourcesLocation https://raw.githubusercontent.com/Aravind-Sidharthan/TwitchAdSolutions/master/vaft/vaft-ublock-origin.js` 
- To ensure uBlock Origin loads the script I recommend that you disable/enable the uBlock Origin extension (or restart your browser).

To stop using a script remove the filter and make the url `unset`.

*For the sake of security it's recommended to use a permalink when using uBlock Origin (permalinks do not auto update).*

*The scripts __may randomly stop being applied by uBlock Origin__ for unknown reasons ([#200](https://github.com/pixeltris/TwitchAdSolutions/issues/200)). It's recommended to use the userscript versions instead.*

## Applying a script (userscript)

Viewing one of the userscript files should prompt the given script to be added when you have a userscript manager installed.

Userscript managers:

- https://violentmonkey.github.io/
- https://www.tampermonkey.net/
- https://apps.apple.com/us/app/userscripts/id1463298887

*Greasemonkey doesn't work with the scripts.*

## Configuration

The scripts read their settings from `localStorage` when the page loads. Set a value in the browser console on twitch.tv, then refresh the page. Values are strings, and a setting that is not set uses its default. vaft reads every setting below; video-swap-new reads the first six; strip reads only `twitchAdSolutions_playerType`.

**`twitchAdSolutions_reloadPlayerAfterAd`** (default: `true`; vaft, video-swap-new)
- `true` - full player reload after ads (slower, more reliable)
- `false` - pause/play after ads (faster, less reliable)
- Not set - uses default (`true`)

**`twitchAdSolutions_playerType`** (default: `popout`; strip's default is `site`)
- Changes the player type used for access token requests
- `popout` - popout player context, tends to receive fewer ads (default)
- `embed` - embedded player context, used for third-party sites
- `site` - normal site player, standard Twitch experience (most ads)
- `autoplay` - autoplay context, lower quality (360p)
- Not set - uses default (`popout`)

**`twitchAdSolutions_hideAdOverlay`** (default: not set; vaft, video-swap-new)
- `true` - hide the "Blocking ads" banner overlay on the video player
- Not set - banner is visible during ad blocking (default)

**`twitchAdSolutions_pinBackupPlayerType`** (default: `true` in vaft, `false` in video-swap-new)
- `true` - remember which backup player type worked and try it first on next ad break (saves backup search time)
- `false` - always iterate through backup types fresh
- ⚠ **Quality caveat**: if the pinned type is `autoplay`, backups during ad breaks stay at 360p even when a source-quality backup would have worked. Set `false` if you prefer backup quality over a faster switch.

**`twitchAdSolutions_reloadCooldownSeconds`** (default: `30`; vaft, video-swap-new)
- Minimum seconds between player reloads after ad breaks
- Prevents CSAI (client-side ad insertion) cascades where a reload triggers Twitch to serve another ad
- Set to `0` to disable cooldown

**`twitchAdSolutions_earlyReloadPollThreshold`** (default: `3` in vaft, `5` in video-swap-new)
- How many playlist polls in a row (about 2s each) may be entirely ad segments before the player is reloaded early, instead of sitting on a frozen frame
- Set to `0` to disable early reloads

**`twitchAdSolutions_disableReloadCap`** (default: not set; vaft only)
- `true` - buffer monitor reloads unlimited times (pre-v47 behavior, risk of reload loops)
- Not set - buffer monitor reloads at most once per recovery window (default)
- Only enable if you're seeing genuinely stuck playback that a single reload doesn't fix

**`twitchAdSolutions_preferLowQualityBackup`** (default: `true`, vaft only)
- Hybrid safety net for SSAI-heavy ad breaks. Adds `autoplay` (360p) as a last-resort backup when all Source types (site/popout/mobile_web/embed) are ad-laden. Also enables the sticky escape hatch (~8s stuck → fall through to backup search) when `twitchAdSolutions_backupSwapFirst=false`.
- Set to `false` to disable the autoplay fallback and escape hatch
- ⚠ **Quality caveat**: autoplay only commits when every Source backup is also ad-laden — rare, but the 360p hit is the tradeoff for avoiding long freezes on SSAI-heavy channels

**`twitchAdSolutions_backupSwapFirst`** (default: `true`, vaft only)
- **Default ad-blocking path** (as of v63.0.0). On ad detect, immediately swap to a backup player-type m3u8 (site → popout → mobile_web → embed, first clean wins). Avoids the MediaSource mixing that the legacy strip+BLANK_MP4+recovery path produces — fewer loading circles and no A/V desync accumulation.
- Set to `false` to revert to the legacy sticky CSAI strip-first path. Use this if you're on a channel/network where backup fetches are unreliable and stripping native is preferable.
- ⚠ **Bandwidth tradeoff**: extra token fetch on every ad break (~400ms first time per session, much less after `BackupEncodingsM3U8Cache` warms up).

More vaft settings. Most exist to switch one recovery off while tracking down a playback problem:

| Setting | Default | Effect |
|---|---|---|
| `twitchAdSolutions_liveMarkerBreakEnd` | not set | `true` ends a break about 3 polls after Twitch marks the playlist live again, instead of waiting ~15 more polls for the leftover ad markers to age out. Experimental. |
| `twitchAdSolutions_fastAutoplayFirstTry` | `true` | After a break that ended on the 360p `autoplay` backup, try `autoplay` first next time; this resets once a source-quality backup works again. `false` always tries source quality first. |
| `twitchAdSolutions_driftCorrectionRate` | `1.1` | Playback speed used to catch up to live after a reload. `0` turns it off. |
| `twitchAdSolutions_recoverFromSilentMute` | `true` | Unmutes after a hard reload if Twitch re-muted the player. `false` keeps a mute you set yourself across reloads. |
| `twitchAdSolutions_iosSoftReload` | `true` | iPhone and iPad only: reload softly so playback resumes without a tap. `false` allows hard reloads there. |
| `twitchAdSolutions_disableVodAdBlock` | not set | `true` stops blocking client-side ad requests on replay (VOD) pages. Live pages are never affected. |
| `twitchAdSolutions_disableInAdGapSeek` | not set | `true` stops seeking past a frozen gap in the buffer during a break. |
| `twitchAdSolutions_disablePostBreakWedge` | not set | `true` stops the recovery for video frozen with audio still playing after a break. |
| `twitchAdSolutions_disableOfflineGuard` | not set | `true` lets stall fixes run even while the browser reports it is offline. |
| `twitchAdSolutions_capturePlaylists` | not set | `true` records playlists around the next ad break for a bug report. See [DEBUG.md](DEBUG.md). |

```js
// Faster post-ad transition
localStorage.setItem('twitchAdSolutions_reloadPlayerAfterAd', 'false');

// Change player type
localStorage.setItem('twitchAdSolutions_playerType', 'embed');

// Hide ad blocking banner
localStorage.setItem('twitchAdSolutions_hideAdOverlay', 'true');

// Restore every default
Object.keys(localStorage).filter((k) => k.startsWith('twitchAdSolutions_')).forEach((k) => localStorage.removeItem(k));
```

## Known Extension Conflicts

- **7TV** — may cause black screen / infinite buffering ([#17](https://github.com/ryanbr/TwitchAdSolutions/issues/17))
- **TwitchNoSub** — handled automatically via workerStringReinsert, but older versions may conflict
- **TTV-AB** — running both simultaneously may cause duplicate ad blocking and errors. Use one or the other.
- **Purple AdBlock** — may conflict if both are active. Disable one.
- **AdGuard Extra** — operates at a different layer, can be used alongside without conflict

## Issues with the scripts

If the script doesn't work or you're experiencing freezing / buffering issues see [issues.md](issues.md)
