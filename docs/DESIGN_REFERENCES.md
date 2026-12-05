# Design references

Musik Apel uses the visual language of Apple Music on iOS 18 as a reference while retaining original project components and artwork.

## Official iOS 18 behavior

1. [Apple Music for Artists — What's new in iOS 18](https://artists.apple.com/support/5487-ios-18-whats-new) documents the personalized New tab (renamed from Browse), editorial discovery, personalized mixes, and natural-language search.
2. [Apple Support — Use the music player controls on iPhone](https://support.apple.com/guide/iphone/use-the-music-player-controls-iph676daac9b/ios) documents the MiniPlayer, Now Playing, track scrubbing, artist and album navigation, lyrics, playback destinations, and Playing Next.
3. [Apple Support — Listen to radio stations in Music on iPhone](https://support.apple.com/guide/iphone/listen-to-radio-stations-iph0fc7cdac1/ios) documents Radio discovery and stations.

## 25-screenshot audit

The supplied images are the current app screen inventory, not Apple reference screenshots. They cover:

- Listen Now Home, Top Picks, recent mixes, and the dedicated Top Picks list.
- Voice recognition and recording state.
- Now Playing, volume, video player, and full-screen lyrics.
- Sleep timer and queue / Up Next.
- Artist profile, artist context menu, album details, and New.
- Radio, Library, Search entry, search results, and filters.
- Account menu, listening statistics, integrations, Settings, and Appearance.

## iOS 18 comparison checklist

- Five destinations: Listen Now, New, Radio, Library, and Search.
- Large primary titles and a music-first content hierarchy.
- Personalized Top Picks and Recently Played rows.
- A translucent floating bottom dock with the MiniPlayer clearly separated above it.
- A rounded-square album-art MiniPlayer that opens full Now Playing.
- A clean Now Playing layout with artwork, timeline, transport controls, lyrics, and Playing Next.
- Synced lyrics retain their timing and word-level highlighting.
- New and Radio retain live content and existing item interactions.

## Implementation constraints

- Keep the existing playback service, queue model, caches, search state, and lyric timing engine.
- Change presentation and navigation labels, not underlying playback contracts.
- Do not bundle Apple-owned logos or artwork. Musik Apel uses its own mark and stream/user artwork.
- Retain GPL-3.0 and required third-party notices in the repository.
