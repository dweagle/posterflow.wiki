# Overlays

Overlays draw badges straight onto the posters on your media servers: whether a show is airing, its score, its age rating, where it streams, its resolution, its audio, its languages and its edition. Some types can also badge [episode cards](#episode-cards).

![Overlays](images/overlays.png)

## How it works

- Badges are drawn from the poster files in your destination folder and sent to the media server. **Your files on disk stay clean.**
- Badges go on whenever [Asset Upload](Asset-Upload) sends a poster: in the Workflow, on a webhook, or on a single upload.
- A badge that has gone stale (a show that started airing, a score that changed) is refreshed by the next upload run, by a schedule, or by **Apply Changes**.
- Turning overlays off and removing them uploads the clean posters again.
- An item with no PosterFlow poster is left alone, unless **Badge items with no Posterflow poster** is on. Then the badge is drawn on the poster the server already has, and removing overlays puts the server's own poster back. This happens on **Apply Changes**, on a schedule, at the end of a full Asset Upload run, and when a webhook brings the title in.

A TMDB API key (on [Settings](Settings) → General) is needed for airing status, streaming and the TMDB score.

## The top of the page

| Control | What it does |
|---|---|
| Overlays are ON | The master switch. |
| Libraries | Which libraries get badges at all. |
| Badge items with no Posterflow poster | See above. |
| Badge episodes with no Posterflow card | The same choice for episode cards. See [Episode cards](#episode-cards). |
| Badge video frames too | Also badges an episode that only shows a frame from the video. Grayed out while the switch before it is off. See [Episode cards](#episode-cards). |
| Clean up Plex uploads after badging | After a badge goes up, removes the superseded uploads from the item in Plex. Needs the Plex Metadata folder set on [Tools](Tools). |

| Button | What it does |
|---|---|
| Apply Changes | Badges new items and re-badges any whose status, score or poster changed. Items that are current are skipped. Changed settings re-badge everything. |
| Rebuild All | Draws and uploads every badge again, even when nothing changed, and asks TMDB again for every title. Use it when posters were changed on the server behind PosterFlow's back. |
| Remove All | Uploads the clean poster again for every badged item. |
| Clean Up Plex | Runs the Clean up Plex uploads tool for posters and episode cards. |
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
| Source | Which score to show: one your media server holds (Plex, Jellyfin or Tofa), with TMDB as a fallback when the server has none. |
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
| Availability | The two-letter region to check (US, GB, CA, AU), which kinds of listing count (subscription, free, with ads, rent, buy), and what a title on no service gets: nothing, the logo of the media server it is on, or always the Plex, Jellyfin or Tofa logo. |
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

### Languages

![Languages](images/overlays-languages.png)

A flag and a code for each language a title has audio in: EN, JA and so on. It can read the subtitles instead.

| Section | What it sets |
|---|---|
| Text | **Language code** writes the code to the right of the flag, to the left of it, or hides it so the flags stand alone. **Lowercase** writes `en` instead of `EN`. The font, size and color are the code's. |
| Flags | **Style** picks the look: Round is round flags in a rounded box, Square is square flags in a square box, Half is square flags in a rounded box. **Flag height** sizes the flags, **Most shown** is how many languages one badge can hold, and **Layout** stacks them or puts them side by side. |
| Read from | Audio tracks or subtitles. The languages are the ones your media server reports for the file's tracks. A track with no language set draws nothing. |
| Share (%) | A show or season gets a language when at least this share of its episodes has it. |
| Backdrop | The box behind each flag and its code. **Min** is the width of every box, so the badges line up from poster to poster. A code too wide for it gets a wider box. |
| Custom flags | Replace a bundled flag with your own image. Round and Square each have their own flags. Half draws the square ones. |
| Languages | One row per language: a switch, the code that is written, the country whose flag it gets, and a priority. |

- A new overlay starts with six languages switched on: English, German, French, Spanish, Portuguese and Japanese. The **Languages** table holds 79 more to switch on.
- The languages found are drawn highest priority first. When a title has more than **Most shown**, the ones with the highest priority are kept.
- Any language can take another country's flag (the United Kingdom's for English, Brazil's for Portuguese) and another code.
- To show audio and subtitles on the same poster, add a second Languages overlay, set its **Read from** to Subtitles and move it to another corner. Every Languages overlay that covers a library draws its own badge there.

### Edition

![Edition](images/overlays-edition.png)

Movies only: Director's Cut, Extended, IMAX and so on, read from the `{edition-...}` tag in the file name. When several are named, the highest priority in the **Editions** table wins.

## Episode cards

An episode card is the image a media server shows for one episode. A card overlay draws badges on it.

**Which types.** Rating, Resolution, Audio, Languages, Custom and Episode Info can badge cards. In one of those types, **Add Card Overlay** adds an overlay for cards. It gets its own tab, marked **Cards**, with its own position, look and TV libraries. A poster overlay and a card overlay of the same type do not affect each other.

| A card overlay | How it differs from a poster overlay |
|---|---|
| Libraries | TV libraries only. |
| Position | Offsets are pixels on a 1920×1080 card. |
| Border link | None. Cards get no border. |
| Seasons | Not offered. A card belongs to one episode. |

**Episode Info** is a type for cards only. It writes the season and episode number on each card, with the air date and the episode's name if you want them. The name can come in a second language too. You pick the badge from choices, in four boxes:

![Episode Info](images/overlays-episode-info.png)

| Box | Setting | What it does |
|---|---|---|
| Episode number | Format | How the number is written: `S02E05`, `S2E5`, `2x05`, `Season 2 · Episode 5`, `Episode 5`, `E05`, or no number. Each one can carry the air date beside it (`S02E05 + air date`), and **Air date** shows the date in the number's place. |
| Episode number | Date style | How the air date is written: `Jul 19, 2024`, `19 Jul 2024`, or in numbers as `07/19/2024`, `19/07/2024`, `07-19-2024`, `19-07-2024` or `2024-07-19`. Each style in numbers is also offered without leading zeros, for example `7/5/2024`. An episode with no air date on the server gets its number alone. |
| Episode number | Between them | What stands between the number and the air date. |
| Episode number | Custom wording | Swaps the format for a text box where you type the badge yourself. The name's settings are grayed out while it is on. |
| Episode name | Position | Not shown, after the number, before it, or on a line of its own above or below it. The name is the one your server has now, so an episode it has not named yet shows what the server calls it, like `Episode 5` or `TBA`. A later run redraws the card when the server has a new name. With the number written as `Episode 5` too, it is written once. |
| Episode name | Between them | What stands between the number and the name on one line: a dot, a dash, a colon, a bar or a space. |
| Episode name | Split at | A name longer than this many characters goes over two rows, broken at a word so the rows come out even. The default is 30. 0 never splits a name. A Japanese, Korean or Chinese character counts as two. |
| Episode name | Cut at | A name longer than this many characters is cut short. 0, the default, keeps every name whole. A name is cut first and split after. |
| Episode name | Spacing | Moves the number and the name further apart, in px of a 1920×1080 card. A negative number brings them closer. On one line it widens the space on each side of the separator. With the name above or below, it widens the space between the number and the name. The rows of a split name keep their own spacing. |
| Episode name | Size | The name's own text size, in px of a 1920×1080 card. 0 gives it the number's size, the one the Text box sets. |
| Second language | Position | Writes the episode's name in a second language: not shown, below the name, above the name, or in place of the name. It follows the name, so the name has to be shown. Needs a TMDB API key. |
| Second language | Language | **Original language** is the one each show was made in: Japanese for an anime, Korean for a Korean drama. Or pick one of 28 languages. The ones most shows are made in come first. |
| Second language | Size | The second name's own text size, when it sits above or below the name. 0 gives it the name's size. |
| Episodes | Specials too | Whether the Specials season gets the badge. |
| Episodes | Posterflow cards too | Whether an episode that has a PosterFlow card gets the badge. Switch it off when your cards already carry the episode's number or name. Other overlays still badge those cards. |
| Text | All capitals | Writes the whole badge in capitals: the number, the air date and the name. It sits in the Text box, beside the text color. |

A badge with the name above or below the number, or with a split name, has more than one row. The rows line up on the side the badge is anchored to, or in the middle when it is centered.

A name too wide for the card gets smaller, so the badge stays at least 35 px in from the card's sides. Only the name shrinks: the number and the air date keep their size. The badge is measured in the font you picked, so it works the same for any font. A badge anchored to one side keeps the far side 35 px in and stays at its own offset on the near side. A name written with `<<title>>` in custom wording shrinks the same way.

On a Jellyfin server the name gets smaller until the badge is 35 px inside the dotted lines of the preview instead, unless the overlay's **Move badges inside the dotted lines on Jellyfin** box is unticked. See **Jellyfin's episode list** below.

**The second language.** The second name comes from TMDB.

- An episode TMDB has no name for in that language keeps the name it has.
- When the second language is the one your library is already in, no second name is added. An English show in an English library stays as it is.
- A second name that reads the same as the name is left out.
- Japanese, Korean and Chinese are written in each language's own character shapes.
- Arabic, Hebrew, Thai and Indian scripts are not written.
- A second name too wide for the card gets smaller by itself, the same way the name does.

With **Custom wording** on, the text takes variables that are filled in for each episode. An episode missing one of them gets no badge.

| Variable | Filled in with |
|---|---|
| `<<season_number>>`, `<<episode_number>>` | The numbers. Add `0` for two digits (`<<episode_number0>>`), `W` for words. |
| `<<title>>` | The episode's name. |
| `<<show_title>>` | The show's name. |
| `<<runtime>>` | Minutes. `<<runtimeH>>` and `<<runtimeM>>` give hours and the minutes left over. |
| `<<originally_available[%b %d, %Y]>>` | The air date, in the format between the brackets. |
| `<<audience_rating>>` | The server's audience score. |

**Custom badges on cards.** A Custom card overlay picks episodes with conditions. On a card, each condition reads either the episode or its show:

- A condition marked **(show)** reads the episode's show: its labels, genre, collections, Sonarr tag, and everything from TMDB and the lists. Every episode of a matching show gets the badge.
- Every other condition reads the episode itself: its title, air date, ratings, file, video and audio.
- Conditions that only fit a movie (Radarr tag, Edition, Has an edition, TMDB collection) are not offered.

Four conditions exist for cards only:

| Condition | What it reads |
|---|---|
| Label or tag | A Plex label or a Jellyfin tag on the episode itself. Plex has no box for an episode's labels, so they are set by other tools. Jellyfin copies a tag you add to a show onto all of its episodes. Tofa has no labels or tags, so this never matches there. |
| Finale (Sonarr) | Whether the episode is a season finale, a mid-season finale or a series finale. The marks come from Sonarr (version 4). For a show Sonarr does not have they come from TheTVDB, when a TheTVDB API Key is set on [Settings](Settings). An episode with no mark is not a finale. |
| Season number | The episode's season. Specials are season 0. |
| Episode number | The episode's number in its season. |

**What gets badged.**

- An episode whose card [Asset Upload](Asset-Upload) sent is badged on that card. Your file on disk stays clean.
- Any other episode is left alone, unless **Badge episodes with no Posterflow card** is on. Then the badge is drawn on the card the server already has. That covers an episode with a card file in your destination folder that was never uploaded, for example while episode card uploads are off. Switching it off again gives those episodes the server's own card back on the next run.
- Some episodes have no real card on the server, only a frame it cut from the video. With **Badge video frames too** on, such an episode is badged on the frame, and the badge moves to a real card when the server gets one. Episodes that aired in the last 30 days are checked every run, older ones once a week. With it off, the episode waits for a real card. This works on Plex and Tofa. A frame Jellyfin grabbed is left alone: the episode is badged once Jellyfin's providers have a card for it.
- An episode the server has no image for at all is left alone until it has one.
- A webhook for a new episode badges it the same way, once the media server has scanned the episode in. The job waits for that, using **Retry attempts** and **Retry delay** on [Asset Upload](Asset-Upload).
- When a card for an episode reaches your drives later, the next upload sends it with the badges drawn on it. From then on the episode is badged on your card, not on the server's.
- A card is kept up to date like a poster: a changed badge, a changed card file, or a card replaced on the server is drawn and sent again.

**Edge band on a card.** With the Backdrop style set to Edge band, a card overlay has an **Edge** setting: Top or Bottom. From the bottom the band fades upward, the mirror of the top one, and its offset is counted from the bottom. A card gets one band per edge, even when several overlays ask for one. On posters the band is always at the top.

**Jellyfin's episode list.** Jellyfin's episode list shows only the middle of a card. It cuts 150 px off each side, and 218 px on phones and narrow windows. Its other views show the whole card. The card preview draws both limits as lines when the overlay reaches a Jellyfin library: dashed for 150 px, dotted for 218 px.

You do not have to place badges inside the lines yourself. Under the preview, each card overlay that reaches a Jellyfin library has a **Move badges inside the dotted lines on Jellyfin** box, ticked by default. Ticked: on a Jellyfin server PosterFlow moves the overlay's badges in so they stay 35 px inside the dotted lines, and a long episode name gets smaller to fit there. A badge already inside stays where you put it. Unticked: the overlay's badges stay where you put them on Jellyfin too, and the episode list cuts off whatever is outside the lines. The box is per overlay, so a corner badge can stay in its corner while the episode name is kept in view. Changing it redraws that overlay's Jellyfin cards on the next run.

Plex shows the whole card, and so does Tofa's web app, so there a badge stays at its own spot either way. One overlay can cover both servers: the same episode's card is then drawn for each, and the two can differ. The preview shows the badge where you put it, which is how Plex shows it.

**Removing and resetting.** **Remove All** also puts back the cards that were badged. **Clean Up Plex** at the top of this page tidies old card uploads along with the posters. **Reset Posters** works on posters only. To reset episode cards use **Reset Plex images**, **Reset Jellyfin images** or **Reset Tofa images** on the [Tools](Tools) page, with **Episode cards** ticked.

## Scheduling

Add a schedule with the task **Overlays** in [Settings](Settings) → Scheduling to keep airing badges current between uploads.

## Credits

The Resolution, Audio and Streaming badges, the Credits Scenes icon and the Languages flags include [Kometa](https://github.com/Kometa-Team/Kometa)'s default overlay images. They were created by Yozora, Bullmoose20 and Sohjiro, with Cpt Kuesel on the flags and base images by Magic815.

The Streaming badge's Tofa logo is drawn from [Tofa](https://tofa.tv)'s own logo, with its name set in Inter, and is used with Tofa's permission.

The other badges were made for PosterFlow.
