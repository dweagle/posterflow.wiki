# Overview

A big thank you to ***Hedsick*** for the assist on creating the wiki docs!

PosterFlow is a self-hosted poster management application for Plex/Kometa homelabs. It pulls poster artwork from community-maintained Google Drive folders, matches each poster to the corresponding movie, show, season or collection in your Radarr/Sonarr/Plex libraries, normalizes the filenames into Kometa-compatible structure, optionally re-borders the artwork, and writes the result into your Kometa assets directory. It can also upload the matched posters directly to Plex for use without Kometa.

The project is heavily inspired by [DAPS](https://github.com/Drazzilb08/daps) and reimplements a large portion of its workflow inside a single Docker container with a web UI, a job queue, a scheduler, a websocket-driven live status panel, and Discord notifications.

## Dashboard
![dashboard](https://github.com/user-attachments/assets/91a834b3-0652-440d-bc11-6535eb9c627c)
*The dashboard is the top landing spot when accessing the app. The sidebar exposes every top-level surface.*

### Customizable Sidebar
![dashboard2](https://github.com/user-attachments/assets/dc43f1b3-ea8b-4469-ab2d-2afe497135c1)
*The Dashboard sidebar can be customized to meet user needs.  Quick action buttons across the page perform useful jobs or lead to useful lower level tools.*

## Beyond the dashboard
### Poster Manager
![Poster Manager](https://github.com/user-attachments/assets/8b58bf21-4b21-40f3-8e0c-45447ced775b)
*The Poster Manager tabs feature PosterFlow's most important features.*

### Gdrives
![Gdrives](https://github.com/user-attachments/assets/7a5bcca7-1a17-4a88-97d9-2b5e5758e1f5)
*The Gdrives page allows users to subscribe and sync community drives containing their favorite posters.*

### Poster Search
![Poster Search](https://github.com/user-attachments/assets/59927533-859a-42ce-b848-b6e1d7e3d5f4)
*Search community drives to view and check for availability.*

### Plex Upload
![Plex Upload](https://github.com/user-attachments/assets/0182ca97-7bb3-4dcb-8b67-7a51ff69b708)
*Use Plex Upload to send posters directly to Plex using the API.*

### Community Requests
![Requests](https://github.com/user-attachments/assets/6520bdae-1073-4ea9-97b2-ee2e310e8db4)
*Connect Discord using safe OAuth to make and fulfill poster requests.*

### IDarr
![IDarr](https://github.com/user-attachments/assets/83e9533e-2b7d-40e9-a54b-cb3e12228ffc)
*Poster makers can use the built in IDarr tool to properly sync to Gdrives and rename posters using community standards.*

### Maker Tools
![Maker Tools](https://github.com/user-attachments/assets/ba3ea1d1-da19-450c-9d1a-5c7109849557)
*TMDB movie, shows, and poster/logo searches are directly built in along with new season and release monitoring.*

### Logging
![Logs](https://github.com/user-attachments/assets/ba9f5ce0-e24c-48f2-b019-785476ddf1d5)
*Easily view system and job logging.*

### Settings
![Settings](https://github.com/user-attachments/assets/232785b0-6e4e-40a1-83f0-85c4f12a8255)
*A central location for media server instances, security, rclone/gdrive configuration, etc.*

