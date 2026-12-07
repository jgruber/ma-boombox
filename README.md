# Boombox

An anonymous YouTube Music provider for [Music Assistant](https://music-assistant.io).

Browses, searches and plays the content that any logged-out visitor to
[music.youtube.com](https://music.youtube.com) can access: public catalog, public playlists,
home-feed recommendations, mood categories, and the free audio streams YouTube Music serves
without a subscription.

## What Boombox is

- **Anonymous.** No Google account, no OAuth, no cookies. Boombox reads YouTube Music the way an
  anonymous browser does.
- **Read-only.** No library sync, no favoriting, no playlist editing on YouTube's side. Your
  favorites live in Music Assistant's own library layer.
- **Streaming via yt-dlp.** Playback URLs are resolved on demand by
  [yt-dlp](https://github.com/yt-dlp/yt-dlp), which Boombox pins as a requirement and keeps
  on the latest stable release. yt-dlp ships updates on a regular cadence; staying current
  keeps playback reliable.

## What Boombox is not

- **Not a replacement for YouTube Music Premium.** Boombox plays what the logged-out site plays:
  the free tier. You do not get ad-free guarantees, high-bitrate streams, uploaded personal
  library, or personalized recommendations tied to your account.
- **Not an account-bypass tool.** If you have a YouTube Music Premium subscription, keep the
  official YouTube Music provider installed alongside Boombox and use that for your personal
  library and personalized content.

## Requirements

- Music Assistant 2.11 or later (the server version this release of Boombox is developed
  against is pinned in `pyproject.toml`).
- The **YouTube Music PO Token Generator** Home Assistant add-on, installed and running.
  YouTube's public web client requires a PO (Proof-of-Origin) token to return playable audio
  formats; the add-on runs a sidecar that supplies them. Boombox depends on the Python plugin
  `bgutil-ytdlp-pot-provider` which talks to that sidecar on `http://127.0.0.1:4416`.
  Without the add-on, YouTube only returns image-only formats and playback fails.

## Installing

### Through the Music Assistant community catalog (recommended, once admitted)

Open **Settings &rarr; Marketplace &rarr; Community catalog**, find **Boombox**, click
**Install**. The server downloads the latest version from this repository, installs its
requirements, and registers the provider. Then add it under **Settings &rarr; Music sources**.

### Developer mode (for contributors)

See `AGENTS.md` and the [provider template
docs](https://github.com/music-assistant/community-provider-template) for the dev-container
setup. Boombox follows the standard layout: `ytmusic_anon/` holds the provider, `tests/` holds
the catalog's required file-level checks plus boot tests that load the provider under a real
Music Assistant server.

## Configuration

Added under **Settings &rarr; Music sources &rarr; Boombox**:

| Setting | Meaning |
|---|---|
| **Language** | Two-letter code (e.g. `en`, `de`, `fr`) used for YouTube Music catalog text. |
| **Country** | Two-letter code shaping regional charts and trending (informational; YouTube Music derives the region from the request's IP). |
| **Audio quality** | Ceiling for the picked audio format. Anonymous access caps around 128 kbps opus/m4a regardless; the lower options exist for metered connections. |
| **PO Token server URL** | URL of the bgutil-ytdlp-pot-provider server. Default `http://127.0.0.1:4416` works when the PO Token Generator add-on runs alongside Music Assistant with `host_network`. |
| **Auto-update yt-dlp daily** | When on, Boombox checks PyPI once a day and upgrades `yt-dlp` to the latest stable release during an idle moment, then asks the Supervisor to restart the add-on. Turn off if you ever need to pin to the currently-installed version. |

## Features

- Browse: Home feed, mood & genre categories
- Search: artists, albums, tracks, playlists
- Albums, playlists, artist pages, top tracks, similar-tracks radio
- Streaming playback for every track YouTube Music serves anonymously

## Caveats

- YouTube Music ships new client versions regularly and occasionally changes how its public
  web client signs stream URLs. When that happens, keeping `yt-dlp` current is the fix. The
  **Auto-update yt-dlp daily** option automates that; manual `yt-dlp` upgrades also work.
- YouTube terms of service govern access to music.youtube.com. Boombox does what a browser
  does, with the same limits; what you choose to use it for is your own decision.

## Credits

Boombox is inspired by [noize](https://github.com/anandssm/noize), an anonymous YouTube Music
Flutter app, and uses:

- [ytmusicapi](https://github.com/sigma67/ytmusicapi) for the anonymous InnerTube metadata calls
- [yt-dlp](https://github.com/yt-dlp/yt-dlp) for stream resolution
- [bgutil-ytdlp-pot-provider](https://github.com/Brainicism/bgutil-ytdlp-pot-provider) for PO tokens

## License

Apache-2.0. See [LICENSE](LICENSE).
