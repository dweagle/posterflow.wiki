# Asset Upload

Asset Upload sends posters and artwork from your destination folder straight to Plex and Jellyfin. It can react to webhooks as new media arrives, or run on demand. It has three sections, chosen with the buttons at the top. **Setup Walkthrough** explains the webhook setup step by step.

## Webhook

![Webhook](images/asset-upload-webhook.png)

With webhooks, Radarr, Sonarr or your media server tell PosterFlow when something new arrives, and its artwork is uploaded a moment later.

**Webhook Settings**

| Setting | What it does |
|---|---|
| Endpoint | The URL to paste into Radarr, Sonarr, Plex or Jellyfin. Each Radarr and Sonarr instance has its own URL, so an upload goes to the right libraries. If the app has a password, the URL carries a token. |
| Enable webhook processing | The master switch. |
| Remove Overlay label after upload | Takes Kometa's Overlay label off the item, so Kometa applies its overlays again. |
| Upload artwork alongside posters | Also sends logos, backgrounds and square art. |
| Rename posters before upload | Runs the renamer for the item first, so a brand new item finds its poster on the first try. |
| Adopt existing processed posters | Skips that rename when the destination already has the poster. |
| Retry attempts, Retry delay | How often and how long to wait for the media server to show a new item. |
| Upload delay | A pause between uploads, in milliseconds. |

Events that never mean new media, such as renames, grabs, health checks and deletes, are ignored.

**Library Targeting** chooses which media server libraries uploads go to: one global choice, or a choice per Radarr and Sonarr instance. **Configure libraries** opens the editor.

## Uploads / Options

![Uploads and options](images/asset-upload-uploads.png)

**Upload Options** shape every upload, the Workflow's included.

| Option | What it does |
|---|---|
| Remove Overlay label after upload | As above. |
| Upload artwork alongside posters | As above. |
| Dry run | Nothing is uploaded; the log says what would be. |
| Reapply | Clears the upload cache first, so everything is sent again. |
| Sync drives before upload | Full uploads only. |
| Rename posters before upload | Runs the renamer first. |
| Replace borders before upload | Runs the Border Replacer first. |

**Manual Upload (All Posters)** queues an upload of everything in the destination folder. Full runs handle four items at a time. **Latest Job** shows how the last one went.

**Single Poster Upload** searches your media server for one movie, show or collection and uploads just that.

## Activity / Cache

![Activity and cache](images/asset-upload-activity.png)

Nothing here is a setting. It shows what has happened.

- **Webhook Stats** counts events received, queued, skipped and failed, with the last error.
- **Clear Single Duplicate Lock** releases one item when a duplicate webhook is holding it back. Duplicate events are suppressed for a short time by design.
- **Upload Cache** is the record of what has already been uploaded, which is how unchanged files are skipped. **Browse Cache** looks through it, **Export JSON** saves it, and **Clear All Cache** forgets everything, so the next run uploads it all again.

## How it fits with Overlays

When [Overlays](Overlays) are on, badges are drawn onto each poster as it is uploaded. Your files on disk stay clean.
