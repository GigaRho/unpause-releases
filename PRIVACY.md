# Privacy

Unpause works offline, and it never sends your library, play time, saves or settings anywhere. It has no telemetry and
no account. A bug report leaves your computer only when you send it, after you have read every line of it.

## What goes online

Every address Unpause reaches, what it fetches, when, and what stops it. Every request names itself as
`Unpause/<version> (+https://github.com/GigaRho/unpause-releases)`. The table is generated from the app's own list, and
the build fails when the code reaches an address that is not in it.

<!-- online:begin -->
| Address | What Unpause fetches | When | What stops it |
|---|---|---|---|
| `github.com` | Whether a new version of Unpause is out, and the new version itself | 30 seconds after Unpause starts, then every 6 hours; Check in Settings › Updates and privacy | Pause updates, or turn Unpause updates off (Settings › Updates and privacy) |
| `github.com`, `mednafen.github.io`, `purei.org`, `redream.io` | The release pages of the emulators Unpause can install, to tell you when one has a new version | Once a day, the first time 30 seconds after Unpause starts; Check feeds now | Pause updates, or turn Emulator updates off (Settings › Updates and privacy) |
| `github.com`, `buildbot.libretro.com` | An emulator you chose to install | When you press Install | Nothing is fetched unless you press it |
| `buildbot.libretro.com` | The RetroArch core a game needs, when RetroArch does not have it | When you press Play on that game | Pause updates |
| `objects.githubusercontent.com`, `release-assets.githubusercontent.com` | Where GitHub serves the downloads above from | With the downloads above | As above |
| `thumbnails.libretro.com` | Covers and screenshots, looked up by each game's title | After a scan, on by default | Pictures source: off (Settings › Pictures and details) |
| `api.screenscraper.fr`, `*.screenscraper.fr` | Covers and screenshots from ScreenScraper | After a scan, only with your ScreenScraper credentials connected | Pictures source: off, or disconnect ScreenScraper |
| `raw.githubusercontent.com` | Year, developer, publisher and genre from libretro-database | After a scan, on by default | Details source: off (Settings › Pictures and details) |
| `query.wikidata.org`, `en.wikipedia.org`, `fr.wikipedia.org`, `de.wikipedia.org`, `es.wikipedia.org`, `it.wikipedia.org`, `pt.wikipedia.org`, `ja.wikipedia.org`, `nl.wikipedia.org` | A game's other platforms and review scores from Wikidata, and its Wikipedia summary. A Steam game is asked by its Steam app id; any other game whose system Wikidata has a platform for is asked by its title and that platform. Either query also carries your Language of descriptions (en, de, fr, es, it, pt, ja or nl; Automatic follows this PC's language), which Wikidata uses to find the article in that language. Wikipedia is asked, by the article's title and from that language's host (English's when there is none), only when Wikidata names an article | When you select a game in the Library or Home features one (once the selection rests), or open its page: at most once a month per game (every three days when nothing was found), and sooner when your Language of descriptions changes or the last try failed, on by default | Details source: off (Settings › Pictures and details) |
| `id.twitch.tv`, `api.igdb.com`, `images.igdb.com` | Details, a synopsis and covers from IGDB | After a scan, and when you search for a match, only with your Twitch application connected | Details source: off, or disconnect IGDB |
| `cdn.cloudflare.steamstatic.com` | A Steam game's own library art and cover from Steam's image servers, by its app id | After a scan, once per game, on by default | Pictures source: off (Settings › Pictures and details) |
| `api.steampowered.com` | The Steam games your account owns, with your own Steam Web API key, to show the ones this PC has not installed | At each scan, only with your key added | Remove the key (Settings › Pictures and details) |
| `api.steampowered.com` | A Steam game's newest news (its app id only, no account or key); Unpause keeps what Steam answers on your PC to show it offline | When you open a Steam game's page, at most every 12 hours per game, on by default | Details source: off (Settings › Pictures and details) |
| `www.steamgriddb.com`, `cdn2.steamgriddb.com` | Box art for store games, PC games and apps | After a scan, only with your SteamGridDB key added | Remove the key (Settings › Pictures and details) |
| `api.itch.io` | The games your itch.io account owns, to show the ones this PC has not installed (itch.io support is experimental) | Only after you sign in to itch.io | Nothing is fetched unless you sign in to itch.io |
| `itch.io`, `img.itch.zone` | The top web games on itch for Find web games, from itch's public feed, with a picture of each | At most once a day, on by default | Pictures source: off (Settings › Pictures and details) |
| `retroachievements.org` | What you unlocked during a session, from RetroAchievements, with your own username and Web API key | When a session ends, only with your account added and its unlocks switched on | Turn off Show unlocks on the session card, or remove the account (Settings › Play and saves) |
| `api.github.com` | The ideas people asked for on Unpause's feedback board | When you open Help & feedback | Nothing is fetched unless you open it |
<!-- online:end -->

Looking up pictures and details is on from the start and uses free services that need no account. What they get is each
game's title. Turn it off in Settings › Pictures and details, and nothing more is asked. Services that need an account
(IGDB, ScreenScraper, SteamGridDB) are used only if you connect one.

Links Unpause shows you (an emulator's home page, a driver download, a sign-up page) open in your browser; Unpause itself
fetches nothing from them.

## Passwords and keys

Credentials for artwork and details services are kept in your system's credential store, never in Unpause's settings or
logs, and are sent only to the service they belong to.

Unpause is not affiliated with or endorsed by Valve, Microsoft, Sony, Nintendo, Sega, Epic Games, GOG or any other company
whose stores, consoles or services it works with.
