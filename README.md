# Phosphor

**Your library, on the air.** Phosphor turns your Jellyfin library into live TV: channels that play your shows and movies on a schedule, a classic program guide, commercial breaks, station IDs and promos, a local weather channel and music stations.

It comes in two parts, and you need both:

- **The Jellyfin plugin**: builds your channels and runs the schedule on your server.
- **The Roku app**: the TV side, with the guide and the channels. *Coming soon to the Roku Streaming Store.*

**Website:** https://phosphorplugin.github.io/phosphor/

## Install the plugin

Works with **Jellyfin 10.10 or later**, including 12.

1. In Jellyfin, open the **Dashboard**, go to **Plugins**, then **Repositories**.
2. Add a repository named **Phosphor** with this address:

   ```
   https://phosphorplugin.github.io/phosphor/manifest.json
   ```

3. Go to the plugin **Catalog**, find **Phosphor** (under Live TV) and choose **Install**.
4. Restart Jellyfin. **Phosphor** then shows up in the dashboard menu. That's where you build your channels.

Jellyfin will let you know when there's an update.

## Help

- Common questions: https://phosphorplugin.github.io/phosphor/support.html
- Email: phosphorplugin@proton.me

## About this repository

This repository holds Phosphor's website and the plugin releases that Jellyfin downloads (`manifest.json` and the `phosphor_*.zip` files).

Phosphor doesn't include any shows, movies or music. It plays what's on your own server. Phosphor is an independent project and is not affiliated with Jellyfin or Roku.
