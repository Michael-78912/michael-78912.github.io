# Releases Database Guide

## Overview

The releases/songs database is a single JSON file located at:
**`/assets/data/releases-trial.json`**

This file is read by two JavaScript files:
- `/assets/js/music.js` — Populates the Music page (`/music/`)
- `/assets/js/releases.js` — Populates individual release pages (`/releases/?release=KEY`)

---

## Top-Level Structure

```json
{
    "featuredReleaseKey": "release-key",
    "releases": {
        "release-key": { ... }
    }
}
```

- **`featuredReleaseKey`**: The key of the release to feature prominently on the Music page (usually your latest single or EP)
- **`releases`**: Object containing all releases, keyed by a unique identifier

---

## Adding a New Single

To add a new single, add a new entry inside the `releases` object:

```json
"your-single-key": {
    "title": "YOUR SINGLE TITLE",
    "type": "single",
    "cover": "/assets/images/cover-image.jpg",
    "description": "Optional description text for the music page card",
    "platforms": {
        "spot": "https://open.spotify.com/track/...",
        "apple": "https://music.apple.com/...",
        "ytm": "https://music.youtube.com/...",
        "tidal": "https://tidal.com/...",
        "qobuz": "https://www.qobuz.com/...",
        "deezer": "https://link.deezer.com/...",
        "amz": "https://music.amazon.ca/...",
        "band": "https://futurevoid.bandcamp.com/track/...",
        "yt": "https://youtu.be/..."
    }
}
```

### Platform Key Reference

| Key   | Platform        |
|-------|----------------|
| spot  | Spotify         |
| apple | Apple Music     |
| ytm   | YouTube Music   |
| yt    | YouTube (video) |
| tidal | Tidal           |
| qobuz | Qobuz           |
| deezer| Deezer          |
| amz   | Amazon Music    |
| band  | Bandcamp        |

All platform URLs are optional — only include platforms where the track is available.

### To Feature a New Single

Change the `featuredReleaseKey` at the top of the file to the key of your new single.

---

## Adding a New EP or Album

For EPs and albums, use `"type": "ep"` or `"type": "album"`, and include a `tracks` object:

```json
"your-ep-key": {
    "title": "EP TITLE",
    "type": "ep",
    "cover": "/assets/images/ep-cover.jpg",
    "description": "Optional description",
    "platforms": {
        "spot": "https://open.spotify.com/album/...",
        "apple": "https://music.apple.com/album/...",
        "tidal": "https://tidal.com/album/...",
        "qobuz": "https://www.qobuz.com/...",
        "deezer": "https://link.deezer.com/...",
        "band": "https://futurevoid.bandcamp.com/album/...",
        "yt": "https://www.youtube.com/playlist?list=..."
    },
    "tracks": {
        "track-1-key": {
            "title": "Track 1 Title",
            "platforms": {
                "spot": "https://open.spotify.com/track/...",
                "apple": "https://music.apple.com/...",
                "tidal": "https://tidal.com/...",
                "qobuz": "https://www.qobuz.com/...",
                "deezer": "https://link.deezer.com/...",
                "band": "https://futurevoid.bandcamp.com/track/...",
                "yt": "https://youtu.be/..."
            }
        },
        "track-2-key": { ... }
    }
}
```

### How Tracks Work

- Each track has its own key, title, and platform URLs
- On the Music page, EPs/albums show a "Show Tracks" button that reveals individual track links
- Clicking a track link goes to `/releases/?release=EP-KEY&track=TRACK-KEY`
- Each track can have its own set of platform URLs (different from the EP-level ones)

---

## Quick Update Checklist

When releasing a new single or EP:

1. **Add cover art** to `/assets/images/` (reference it with a relative path like `/assets/images/cover.jpg`)
2. **Add the release** to `/assets/data/releases-trial.json`
3. **Update `featuredReleaseKey`** if this is your latest release
4. **Test** by visiting `/music/` and `/releases/?release=YOUR-KEY`

---

## Current Releases (as of this doc)

| Key | Title | Type |
|-----|-------|------|
| hope-in-heaven | HOPE IN HEAVEN | single |
| feel-something | FEEL SOMETHING | single |
| satiated | SATIATED | single |
| cyanide | CYANIDE | single |
| big-jamo | BIG JAMO | single |
| in-vitro-ep | In Vitro (E.P.) | ep (5 tracks) |