# Changelog

## 1.3.0 — 2026-12-11

First public release for **Deezer 9.0.28.3**. Consolidates the port and subsequent fixes tested locally. The local development labels 1.3.0–1.3.2 were not separate public releases.

### Compatibility

- Targets the original Deezer **9.0.28.3 APKM**, Android **10 or newer** (minSdk 29).
- Updates obfuscated classes, methods, fields and resource IDs used by the nine public patches.
- Keeps **Install alongside official Deezer** enabled by default, using the optional `.morphe` package suffix.
- Older Deezer versions require their matching older bundles; this release does not add compatibility with arbitrary newer versions.

### Fixes

- **Mix playback and button state:** starting a mix from the playing track keeps its playback position and pause/play state. The native mix header and **Track mix launched ✓** indicator now update and survive queue reloads and a complete app restart. Selecting an album track again restores the normal launch button.
- **Home and Library offers:** hides the remaining **Try for free** marketing cards through the native Braze Content Cards gates and filters the Home/Library conversion banners.
- **Lyrics:** restores available lyrics through Deezer's authenticated native `lyrics.getData` reader when the newer GraphQL path produces no usable value. Adapts plain text, synchronized lines, copyright and writer metadata to the native player screen. Missing or invalid timing data falls back to plain text.
- **Queue menus:** restores **Add to queue** and **Play Next** by targeting the updated queue-edit check in track menus.
- **Offline collections:** the download patch now includes the shared collection-selection and restoration components needed to play downloaded albums and playlists without a network connection.
- **Playlist search and sorting:** updates the native search-header renderer, search label and sorting targets for the new app build.
- Ports track selection, player navigation, seeking, ads, startup offers, profile counters and package-provider references to 9.0.28.3.

### Validation and limitations

- The nine public patches were tested individually and together on the Android 16 ARM64 emulator. A combined build without the optional suffix was also rebuilt and signed.
- Runtime checks covered playback, queue editing, searching/sorting playlists, seeking, offline playback, available lyrics, marketing cards and the native mix indicator. DEX comparison found no newly unresolved app-owned references in the audited outputs.
- Lyrics remain dependent on the title and country. The test session received explicit server-side US-country availability errors for **Mon monde** and **Perdre la raison**, even after choosing France in the recommendation-country selector. This release does not resolve that server restriction or guarantee lyrics for every song. Synchronization requires timestamps supplied by Deezer.
- Audio quality remains governed by Deezer's native permissions and server response. This release does not add HQ/HiFi choices or establish higher-quality streams.
- Physical phones, other CPU architectures, Android Auto/Cast hardware and every account/region/ad format have not been validated. Emulator keyboard configuration changes are not part of this bundle.

See [technical diagnostics](morphe/DIAGNOSTIC.md) for the individual checks and their limits.

## Earlier published changes since Deezer 9.0.27.3

### 1.2.4 — 2026-11-25

- Ports the patches to Deezer 9.0.27.4.
- Removes obsolete PairIP startup restoration code, since that app build starts directly with `DZMidlet`.
- Removes the extra audio-quality-choice patch and retains native account quality choices.

### 1.2.3 — 2026-11-25

- Removes the Basic choice from the experimental quality picker. This picker was subsequently removed in 1.2.4.

### 1.2.2 — 2026-11-25

- Restores Deezer's original user-session persistence by removing the preventive empty-user save guard introduced in 1.2.1.

### 1.2.1 — 2026-11-25

- Selects the requested search/history track through the native playback action.
- Preserves the current track when starting its mix and restores on-demand playback after a cold start.
- Updates provider references for the optional package suffix and suppresses the local mandatory welcome-offer redirect.
- Adds a temporary user-save guard and experimental quality choices, later removed as described above.

### 1.2.0 — 2026-11-19

- Adds support for Deezer 9.0.27.3 and restores its protected startup.
