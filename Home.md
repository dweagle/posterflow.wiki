# Overview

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