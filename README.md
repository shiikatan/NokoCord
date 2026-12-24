# NokoCord

NokoCord is an unofficial Discord app for Mac. It keeps one Discord Web session
open in a WebKit view. You can also add optional local page tweaks called Tans.
It is not made by, or affiliated with, Discord.

Maintainer contact: [shiikatan@proton.me](mailto:shiikatan@proton.me).

> **Status:** No updates will occur until Discord Phoenix is out for web.

## Editions

This branch is **Maomao**, the main edition. Shiikatan makes it, and it is the
one they recommend.

[Chiaki](https://github.com/shiikatan/NokoCord/tree/chiaki) is an older
alternative edition maintained by Millx. It was vibe-coded with DeepSeek and
last updated in September 2026. It is rougher around the edges and less
polished, so Maomao is the better choice for most people.

Both editions are named NokoCord, but they are separate apps. Each has its own
bundle ID, data folder, settings, Tans, and Discord login. Changes in one do
not show up in the other.

Downloads and checksums for both editions are on the
[Releases page](https://github.com/shiikatan/NokoCord/releases).

## Install and update

The current Maomao release is M2.6.1. You need an Apple Silicon Mac running
macOS 26.6 or later.

Each release has a ZIP, a DMG, and SHA-256 checksums. The ZIP contains
`NokoCord.app` and works with the built-in updater. If you want, Noko-Fetch can
download the latest stable Maomao ZIP from GitHub when you ask it to. It checks
the published checksum, then uses that same updater. The app does not check for
updates in the background.

The build is ad hoc signed, not notarized by Apple. After you have a copy you
trust, macOS may still ask you to go to **System Settings → Privacy & Security →
Open Anyway**. [Apple explains that step here](https://support.apple.com/en-us/102445).
Saying Open Anyway does not mean Apple checked the app for malware.

## MaoList

MaoList ML2.5.0 is an optional AniList workspace built into Maomao. Turn it on
in Settings, then connect your AniList account if you want libraries, progress
tracking, list editing, and other account features. You can still browse titles
and details without an account.

Your own ratings use whatever score format you set on AniList. Community
averages stay as percentages. Home can use a Rows or Covers layout. Title pages
include relations, people, recommendations, and reviews.

To switch workspaces, click the MaoList logo in Discord, the NokoCord logo in
MaoList, or press Control-Command-M. When you come back, your place and loaded
pages are still there. Control-Command-N shows or hides NokoBar.

The Discord header button usually opens MaoList. Under Settings → Discord →
Navigation, you can point it at Home / Tans instead, even if NokoBar is hidden.

**Prepare MaoList at launch** is optional and off by default. It warns you that
it uses extra resources. If you turn it on, it loads the main sections and
library pages once, within API and cache limits. It does not keep refreshing in
the background. Turning preparation off cancels it. Turning MaoList off stops
its network work and frees its memory, but keeps your saved login. Refresh
fetches newer data. Data you already loaded can still be used offline, with a
note that it may be stale. Failed edits are not queued. Disconnecting clears
saved credentials and account caches. It does not delete your lists on AniList.

## Apple Music, appearance, and other extras

Optional Apple Music Presence can show what you are listening to on Discord,
including the text, artwork, and timing you pick. Under Settings → Apple Music
→ Customize Rich Presence, you can edit all three lines, the member-list
showcase, the album cover, the artist photo badge, and what happens when a
track is paused. The heading stays "Listening to Apple Music." You can use
`{song}`, `{artist}`, and `{album}` in the custom text.

The editor's sample card uses Eclipse by Pink Floyd. That is only a preview. It
never replaces what is actually playing. The nameplate preview does not read
your Discord profile. Changes save on their own.

Artwork lookup first asks Apple's iTunes Search, using the track, artist, and
album. If that misses, it asks Deezer for album and artist, then song and
artist, to match another release of the same song. Optional artist photos send
only the artist name to Deezer. These requests use no API key and no account.
Results are cached and rate limited. The app does not scrobble, and it does not
use MusicKit.

Home can show an optional music card. It reuses the Presence samples and does
not poll Apple Music on its own. Hiding the card leaves Discord activity on.
Disabling the Tan stops the lookups and clears the activity.

Under General → App icon, you can use the native NokoCord icon or the MaoList
icon. Changing it uses a verified signed icon file and relaunches the app. Your
data stays put. You only need to install one ZIP or DMG. The icon files and
checksums are downloaded from the matching GitHub release when needed. Release
maintainers should attach the `Icons.nokoicons` file and include it in
`SHA256SUMS`. Only the current version's icon-switch files are cached, not a
second copy of the app.

NokoGlass is an optional look for the Discord workspace. Turn it on under
Settings → Discord → Use NokoGlass. You can pick the original **NokoGlass** or
**NokoGlassv2**. v2 uses different materials for navigation, reading areas, and
menus. Both follow your Discord theme, and the change applies right away. Turn
the toggle off to get Discord's normal look back. Safe Mode also turns this
off.

Screen-share resolution and frame-rate controls are built in. You do not need a
Tan for them. They still follow Discord's normal account limits, and the actual
output depends on WebKit, your Mac, and the other person's connection.

## Tans and FakeNitro

Tans can change Discord's pages. Only install Tans you trust.

**FakeNitro** is optional. Install it from Home's Noko-Tans, then reload
Discord. Its settings are under **Home → Tans → FakeNitro**. It turns custom
emoji and stickers that Discord will not send natively into media links, shows
those links locally, and prepares animated stickers as GIF upload previews.
Things Discord already allows keep working as usual. It can also add local
Discord themes, in-app home icons, and extra stream-quality options, using
limited client hooks. If a Discord update breaks a hook, that feature just
stays off.

This does not give you Nitro, boosts, bigger uploads, or any server perks.
Other people may see a link or a GIF instead of a native emoji or sticker.
Settings and local themes stay on your Mac. The Tan does not read login tokens
and does not send its own authenticated message requests. Media conversion
happens locally, with limits, and the final send still uses Discord's normal
upload preview.

FakeNitro is based on
[Vencord FakeNitro](https://github.com/Vendicated/Vencord/tree/main/src/plugins/fakeNitro).
Source, build steps, and license notes are in `Tools/FakeNitro` and
`NokoCord/Resources/FakeNitro-NOTICE.txt`.

## Privacy

Discord handles sign-in and messages in the WebView. Optional Social SDK login
is separate. It uses PKCE and stores credentials in the macOS Keychain, keyed
by application ID. AniList credentials use a different Keychain service. The
app has no analytics or telemetry.

MaoList talks to AniList's public GraphQL API and caches responses and artwork,
with size limits. Hidden screens usually stop reading. If you prepare MaoList
at launch, it tries to read the Keychain without a prompt, and waits until the
app is in front if the Keychain is locked.

Generated apps, browser profiles, caches, credentials, and diagnostic captures
are kept out of Git.

## Build and verify

You need Xcode with macOS 26.6 support, and the `NokoCord` scheme. Get Discord
Social SDK **1.10.19337** from Discord and install the macOS package locally:

```sh
./scripts/install-discord-social-sdk.sh /path/to/discord_social_sdk
xcodebuild -project NokoCord.xcodeproj -scheme NokoCord -configuration Release \
  -destination 'platform=macOS' -derivedDataPath /tmp/NokoCord-build \
  CODE_SIGN_IDENTITY=- build
python3 scripts/build-icon-variants.py \
  /tmp/NokoCord-build/Build/Products/Release/NokoCord.app /tmp/NokoCord-icons
```

For a release, use the signed app variants and the small icon-switch package
from that output folder. Put both updater ZIPs and the icon package in the
release's SHA-256 checksum list.

The SDK is not in Git. It must include arm64 and x86_64 slices. Public Discord
and AniList client IDs live in `Config/Edition.xcconfig`. There is no client
secret. The redirects are `http://127.0.0.1/callback` and
`nokocord-maolist://oauth`. Private overrides go in `Config/Local.xcconfig`,
which is gitignored, and must not be included in published source. Artwork
lookup does not need a private API key.

Local builds are ad hoc signed. The app is allowed to load the bundled Discord
SDK (a library-validation exception). The translator and updater helpers do not
get that exception.

If you edit the translator engine, install the pinned TypeScript dependency in
`Tools/TanTranslator` and run:

```sh
node Tools/TanTranslator/build-jsc.mjs NokoCord/Resources/TanTranslatorRuntime.js
```

## License and credits

NokoCord's own code, and any artwork rights we can license, are
[GPL-3.0-only](LICENSE). Other dependency notices are in `NokoCord/Resources`.
See [BRANDING.md](BRANDING.md) for artwork rights and the non-affiliation
notes.
