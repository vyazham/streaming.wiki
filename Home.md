Welcome to the Streaming wiki! This guide explains how to set up streaming services for movies and TV shows using Real-Debrid, Stremio and Stremio Addons.
## Introduction
#### Real-Debrid
Real-Debrid is a premium service that functions both as a link generator and remote torrent downloader. It converts links from file-hosting sites into direct download links while also fetching torrent content to its servers, allowing users to stream or download that content directly. This eliminates the need for using torrent apps from personal devices and provides access to cached torrents and file for instant streaming. Real-Debrid integrates with applications like Stremio (via addons like Torrentio) to deliver streaming sources with improved speed and privacy, as the service handles the downloading process on its own servers.
> **Note:** While there are a number of debrid services, for the purpose of this guide, I will cover only Real-Debrid.

#### Stremio
Stremio is an open-source media center application that organizes and streams video content from various sources. It functions through a plugin-based system where users install "addons" to access different content libraries.  A single unified app thus provides access to Netflix, Amazon Prime, Hulu, Disney+, HBO Max,Apple TV+ and much more.

#### Torrentio/Comet
Torrentio and Comet are third-party addons for Stremio that scrapes torrent sites and presents the results as streamable content within the Stremio interface. It acts as a bridge between torrent sites and Stremio, allowing users to stream content from torrents without downloading the entire file first. When combined with services like Real-Debrid, they can provide access to higher quality sources.

### Cost
Stremio is free to use. The cost associated with this service is usually from Real-Debrid, which is around 4 Eur for 30 days (cheaper if a 6 month option is chosen).

### Supported Platforms

Stremio is available for Android, Android TV, Windows, Linux, macOS and Raspberry Pi. TVs from Samsung and LG have Stremio available on the app store. It is possible to use Stremio on Fire devices and iOS with some workarounds.

  <br>

## Installation

**Note**  
📌  If you are planning to setup Stremio on a TV, I recommend doing the following steps on a desktop or laptop first. Once the initial configuration is complete, then Stremio can be installed on your TV. All the plugins and configuration will be copied over.

### 1. Sign up for Real-Debrid

Visit [real-debrid.com](http://real-debrid.com/?id=14160056) _(affiliate link; supports me with extra premium time)_ and register for an account.  Once an account is created, choose `Premium Offers` on the top menu and pick a plan. There is no automatic renewal, so you may have to manually set an expiry reminder.

<img src="https://github.com/user-attachments/assets/8d128f78-47b7-408b-8cdc-4bdfc8bac22b" alt="RD Plans" width="800">


### 2. Install Stremio

    Download from [stremio.com](https://www.stremio.com/).

    Create an account and log in.

    Prefer version 4.4 over beta 5 for stability.

    Avoid using [web.stremio.com](https://web.stremio.com/) as it doesn't support external addons.

### 3. Configure Addons

    Access My Addons (puzzle icon).

    Remove all except:

        Cinemeta

        OpenSubtitles

        Local Files




# 4. Install Torrentio

    Go to [torrentio.strem.fun/configure](https://torrentio.strem.fun/configure).

    Select Real-Debrid as your debrid provider.

    Authorize via Real-Debrid's API.
    [Reddit+3Reddit+3Reddit+3](https://www.reddit.com/r/Stremio/comments/z5zj5y/how_to_use_stremio/?utm_source=chatgpt.com)

# 5. Configure Torrentio

Recommended settings:

    Providers: Select all.

    Sorting: By quality, then size.

    Exclude Qualities: Check CAM and Screener.

    Max Results per Quality: Leave blank.

    Show P2P Links for Uncached: Optional; enables direct P2P links.


# 6. Optional: Install Cyberflix

    Visit [cyberflix.strem.fun/configure](https://cyberflix.strem.fun/configure).

    Adds curated categories like Netflix Movies Popular.
    [Reddit](https://www.reddit.com/r/Stremio/comments/16xy59r/stremio_torrentio_debrid_a_howto_guide/?utm_source=chatgpt.com)

# 7. Streaming Tips

    For 4K streaming without buffering, a debrid service is recommended.

    Direct P2P streaming may cause buffering and legal concerns.
    [Reddit+7Reddit+7Reddit+7](https://www.reddit.com/r/Stremio/comments/1i5p22l/4k/?utm_source=chatgpt.com)