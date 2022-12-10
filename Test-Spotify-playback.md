This container uses a hacked / early prerelease version of mopidy-spotify from [kingosticks](https://github.com/kingosticks) to read content from [Spotify](https://www.spotify.com/). It's based on [GStreamer](https://gstreamer.freedesktop.org/) plugin "gst-plugins-spotify", which replaces the deprecated [libspotify](https://github.com/mopidy/mopidy-spotify/issues/110#top) implementation.

If you have problems playing songs from Spotify, you can independently check if this plugin works in your container:
1. Get a bash shell in the container:
```
docker exec -it -u 0 [CONTAINER_NAME] bash
```
2. Try to play a specific song from Spotify:
```
gst-launch-1.0 playbin3 uri=spotify:track:3i3P1mGpV9eRlfKccjDjwi?username=[$USERNAME]\&password=[$PASSWORD]
```
_Note: Replace **[$USERNAME]** and **[$PASSWORD]** with your own Spotify credentials._


***

You can also cache your credentials for further testing by simply adding the "cache-" properties: 
```
gst-launch-1.0 playbin3 uri=spotify:track:3i3P1mGpV9eRlfKccjDjwi?username=[$USERNAME]\&password=[$PASSWORD]\&cache-credentials=cache\&cache-files=cache
```
- By default, the credentials are stored in a subfolder where gst-launch-1.0 was run: `./cache/credentials.json`.
- When a Spotify song is played through mopidy, the credentials are stored in `/var/lib/mopidy/.cache/mopidy/spotify/credentials.json`.

### Important note (2022-12-10)
There seems to be a problem in gst-plugins-spotify where new credentials are not updated in cache.
So if your Spotify login has changed or you get authentication errors like this, please just delete these files until the problem is fixed:
```
...
Pipeline is PREROLLING ...
ERROR: from element /GstPlayBin3:playbin3-0/GstURIDecodeBin3:uridecodebin3-0/GstURISourceBin:urisourcebin0/GstSpotifyAudioSrc:source: Could not get/set settings from/on resource.
Additional debug info:
audio/spotify/src/spotifyaudiosrc/imp.rs(313): gstspotify::spotifyaudiosrc::imp (): /GstPlayBin3:playbin3-0/GstURIDecodeBin3:uridecodebin3-0/GstURISourceBin:urisourcebin0/GstSpotifyAudioSrc:source:
Login failed with reason: Bad credentials
...
```
``` rm /var/lib/mopidy/.cache/mopidy/spotify/credentials.json```