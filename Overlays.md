# Overlays

Overlays draw badges straight onto the posters on your media servers: whether a show is airing, its score, its age rating, where it streams, its resolution, its audio and its edition.

![Overlays](images/overlays.png)

## How it works

- Badges are drawn from the poster files in your destination folder and sent to the media server. **Your files on disk stay clean.**
- Badges go on whenever [Asset Upload](Asset-Upload) sends a poster: in the Workflow, on a webhook, or on a single upload.
- A badge that has gone stale (a show that started airing, a score that changed) is refreshed by the next upload run, by a schedule, or by **Apply Changes**.
- Turning overlays off and removing them uploads the clean posters again.
- An item with no PosterFlow poster is left alone, unless **Badge items with no Posterflow poster** is on. Then the badge is drawn on the poster the server already has, and removing overlays puts the server's own poster back.

A TMDB API key (on [Settings](Settings) → General) is needed for airing status, streaming and the TMDB score.

## The top of the page

| Control | What it does |
|---|---|
| Overlays are ON | The master switch. |
| Libraries | Which libraries get badges at all. |
| Badge items with no Posterflow poster | See above. |
| Clean up Plex uploads after badging | After a badge goes up, removes the superseded uploads from the item in Plex. Needs the Plex Metadata folder set on [Tools](Tools). |

| Button | What it does |
|---|---|
| Apply Changes | Badges new items and re-badges any whose status, score or poster changed. Items that are current are skipped. Changed settings re-badge everything. |
| Rebuild All | Draws and uploads every badge again, even when nothing changed, and asks TMDB again for every title. Use it when posters were changed on the server behind PosterFlow's back. |
| Remove All | Uploads the clean poster again for every badged item. |
| Clean Up Plex | Runs the Clean up Plex uploads tool for posters. |
| Reset Posters | Puts every poster in every enabled library back to the server's own. |

Runs use the saved settings, so Save first.

## Overlay types

Each type in the **Overlay Types** row has its own switch. Click a type to edit it.

Every type shares the same editor:

| Section | What it sets |
|---|---|
| Overlays of this type | A type can hold several overlays, each for different libraries. **Add Overlay** makes another; an overlay with no libraries named applies to every library that no other overlay of the type names. |
| Preview | A sample poster with the badge as it will look. Pick which sample case to show, or open **Larger Preview**. **Use my border settings** adds your border to the sample. |
| Position | Which side and edge the badge is measured from, and the offset in pixels of a 1000×1500 poster. You can also drag the badge on the preview, nudge it with the arrow keys (Shift for 10 px), and hold Alt to skip the snap lines. |
| Text or Badge | Font, weight, size, spacing, color and outline for text badges; size and style for image badges. Your own `.ttf` or `.otf` fonts go in `config/artwork/fonts`. |
| Backdrop | An optional box or edge band behind the badge: color, opacity, padding, corner radius and outline. |
| Custom badges | For image badges: replace a bundled badge with your own image. |
| Seasons | Whether season posters get the badge too. |

In the pictures below each type is switched on by itself, so the sample poster shows only that badge.

### Airing Status

![Airing Status](images/overlays-airing.png)

AIRING, RETURNING, ENDED and CANCELED badges from TMDB, plus NEW and UPCOMING with air dates.

| Section | What it sets |
|---|---|
| Timing | How long a title counts as new, the window around an air date that counts as airing or returning, and how long a finale is shown. |
| Dates | Whether dates are shown, their format, and what today reads as. |
| Statuses | Each status can be switched off and given its own text, text with a date, and colors. |

### Rating

![Rating](images/overlays-rating.png)

The score as a number on a colored box.

| Section | What it sets |
|---|---|
| Source | Which score to show: one your media server holds, with TMDB as a fallback when the server has none. |
| Number | Decimals (8.4 or 8), and a score below which no badge is drawn. |
| Tiers | Top, High, Mid and Low: the lowest score for each tier and its color. |

### Content Rating

![Content Rating](images/overlays-content-rating.png)

The age rating as a badge: G, PG, PG-13, R, TV-MA and so on.

- **Badge** picks a filled box in the rating's color, or an outline version.
- **Badge unrated items** gives items with no rating the NR badge.
- **Movie ratings** and **TV ratings** map whatever your servers hold to a badge. The first row whose values list the server's rating wins, so regional ratings can be pointed at the badge you want.

### Streaming

![Streaming](images/overlays-streaming.png)

The logo of the service that streams the title, from TMDB's listings.

| Section | What it sets |
|---|---|
| Logo | White logos or the services' own colors, plain or with an outline, and the width. |
| Availability | The two-letter region to check (US, GB, CA, AU), which kinds of listing count (subscription, free, with ads, rent, buy), and what a title on no service gets. |
| Services | Which services are used and their priority when a title is on several. |

### Resolution

![Resolution](images/overlays-resolution.png)

Resolution with HDR and Dolby Vision: 4K DV HDR, 1080p and so on.

| Section | What it sets |
|---|---|
| Badge | **Color** keeps the HDR logos in color and **White** draws them all in white, both sized in percent. **Lettering** (pictured) is white lettering sized by its height, with an optional dot between the resolution and the format. |
| Episode share | A show or season gets a Dolby Vision badge when at least this share of its episodes has it. |
| Read from | The server knows resolution, HDR and Dolby Vision. The file name can also name HDR10+, HLG and the Dolby Vision mixes when it follows TRaSH naming. |
| Badges | Switch single badges off. An item then gets the next badge that fits. |

### Audio

![Audio](images/overlays-audio.png)

The audio format: Dolby Atmos, DTS:X, TrueHD, AAC and so on.

- **Compact** keeps every badge on one line, **Standard** stacks the Atmos ones on two, **Lettering** (pictured) is white lettering sized by its height.
- Each codec is looked for in the audio track titles and in the file name. When several are found, the one with the highest priority in the **Codecs** table is the badge.

### Edition

![Edition](images/overlays-edition.png)

Movies only: Director's Cut, Extended, IMAX and so on, read from the `{edition-...}` tag in the file name. When several are named, the highest priority in the **Editions** table wins.

## Scheduling

Add a schedule with the task **Overlays** in [Settings](Settings) → Scheduling to keep airing badges current between uploads.
