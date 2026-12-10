# Asset Upload

Asset Upload sends posters and artwork from your destination folder straight to Plex, Jellyfin and Tofa. It can react to webhooks as new media arrives, or run on demand. It has three sections, chosen with the buttons at the top. **Setup Walkthrough** explains the webhook setup step by step.

## Webhook / Upload Settings

![Webhook and upload settings](images/asset-upload-webhook.png)

With webhooks, Radarr, Sonarr or your media server tell PosterFlow when something new arrives, and its artwork is uploaded a moment later.

**Webhook Settings**

| Setting | What it does |
|---|---|
| Endpoint | The URL to paste into Radarr, Sonarr, Plex, Jellyfin or Tofa. Each Radarr and Sonarr instance has its own URL, so an upload goes to the right libraries. If the app has a password, the URL carries a token. |
| Enable webhook processing | The master switch. |
| Remove Overlay label after upload | Takes Kometa's Overlay label off the item, so Kometa applies its overlays again. |
| Upload artwork alongside posters | Also sends logos, backgrounds and square art. |
| Upload episode cards | Also sends the episode cards of the imported show, each to its own episode. See [Episode cards](#episode-cards). |
| Rename posters before upload | Runs the renamer for the item first, so a brand new item finds its poster on the first try. With Episode Cards switched on in the Asset Renamer, the imported season's cards are placed from your artwork drives at the same time, following the drive and the cards you picked for the show in Drive Usage. |
| Adopt existing processed posters | Skips that rename when the destination already has the poster. |
| Retry attempts, Retry delay | How often and how long to wait for the media server to show a new item. |
| Upload delay | A pause between uploads, in milliseconds. |

Events that never mean new media, such as renames, grabs, health checks and deletes, are ignored.

**Where the URL goes.** Each sender has its own URL in the Setup Walkthrough, with a Copy button. A URL copied from an older version, with `plex-upload` in it, keeps working.

![Setup Walkthrough](images/asset-upload-walkthrough.png)

| Sender | Where to set it up |
|---|---|
| Radarr | Settings → Connect → Webhook. Method POST. Tick On File Import and On File Upgrade only. |
| Sonarr | Settings → Connect → Webhook. Method POST. Tick On Import Complete only. |
| Plex | Account → Webhooks → Add Webhook. Needs Plex Pass. |
| Jellyfin | The Webhook plugin → Add Generic Destination. Tick Item Added, the Movies, Series, Seasons and Episodes item types, and Send All Properties. |
| Tofa | Server → Notifications → Add destination → Any URL. Tick New movies and New episodes only, keep When to send on As it happens, and leave the JSON body empty. |

Radarr and Sonarr are the usual senders. A media server can send the webhook itself, which also works without Radarr and Sonarr.

Tofa sends a title a minute or two after its files land, and a show's new episodes as one message. A whole library import names no title, so it is ignored. Tofa's Test button counts under Test events in Webhook Stats.

**Upload Settings** are used by manual runs, scheduled runs and the Workflow's Asset Upload step. Webhook uploads use Webhook Settings instead.

| Setting | What it does |
|---|---|
| Remove Overlay label after upload | As above. |
| Upload artwork alongside posters | As above. |
| Upload episode cards | As above, for every show. |
| Upload delay | A pause between uploads, in milliseconds. |

**Library Targeting** chooses which media server libraries uploads go to: one global choice, or a choice per Radarr and Sonarr instance. **Configure libraries** opens the editor.

## Manual Uploads

![Manual uploads](images/asset-upload-uploads.png)

**Manual Run Options** only affect the two runs on this tab.

| Option | What it does |
|---|---|
| Dry run | Nothing is uploaded; the log says what would be. |
| Reapply | Clears the upload cache first, so everything is sent again. |
| Sync drives before upload | Full uploads only. |
| Rename posters before upload | Runs the renamer first. |
| Replace borders before upload | Runs the Border Replacer first. |

**Manual Upload (All Posters)** queues an upload of everything in the destination folder. Full runs handle four items at a time. **Latest Job** shows how the last one went.

**Single Poster Upload** searches your media server for one movie, show or collection and uploads just that. It uses the options above and the Upload Settings on the first tab.

## Activity / Cache

![Activity and cache](images/asset-upload-activity.png)

Nothing here is a setting. It shows what has happened.

- **Webhook Stats** counts events received, queued, skipped and failed, with the last error.
- **Clear Single Duplicate Lock** releases one item when a duplicate webhook is holding it back. Duplicate events are suppressed for a short time by design.
- **Upload Cache** is the record of what has already been uploaded, which is how unchanged files are skipped. **Browse Cache** looks through it, **Export JSON** saves it, and **Clear All Cache** forgets everything, so the next run uploads it all again.

## Episode cards

An episode card is the image a media server shows for one episode. PosterFlow reads them from the destination folder under the names Kometa uses: `S01E01.jpg` inside the show's folder, or `Show (2020)_S01E01.jpg` in a flat destination.

Both **Upload episode cards** switches are off to begin with. While they are off, card files are ignored: they are never uploaded, and never mistaken for a poster.

With a switch on:

- Each card is uploaded to the episode its name gives, on every media server that has the show.
- A card whose episode is not on the server yet waits and is counted as awaiting a library scan.
- On a Sonarr webhook, the card of the episode that was just imported is waited for: the job checks again, using **Retry attempts** and **Retry delay**, until every media server that has the show has scanned the episode. Cards of episodes you do not have yet are not waited for.
- A show with cards and no poster in the destination still gets its cards uploaded.
- A show matched by its folder name alone, with no ids on the server item, gets no cards, because its episode numbering cannot be checked. Season posters follow the same rule.
- A card is checked like a poster. It is sent once, and goes up again when its file changes, when its overlay badge changes, or when the server no longer shows it, for example after **Reset images** on the [Tools](Tools) page.

If Kometa also uploads cards from the same folder, leave these switches off, or two tools will keep replacing each other's upload.

Cards can be placed in the destination by hand, or come from an artwork drive through the Asset Renamer. See [Asset Manager](Asset-Manager) → Asset Renamer → Episode Cards.

## How it fits with Overlays

When [Overlays](Overlays) are on, badges are drawn onto each poster as it is uploaded. Your files on disk stay clean.
