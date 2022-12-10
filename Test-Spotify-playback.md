This container uses a hacked / early prerelease version of mopidy-spotify from [kingosticks](https://github.com/kingosticks) to read content from [Spotify](https://www.spotify.com/). It's based on [GStreamer](https://gstreamer.freedesktop.org/) plugin "gst-plugins-spotify", which replaces the deprecated [libspotify](https://github.com/mopidy/mopidy-spotify/issues/110#top) implementation.

If you have problems playing songs from Spotify, you can independently check if this plugin works in your container:
1. Get a bash shell in the container:
```
docker exec -it -u 0 [CONTAINER_NAME] bash
```
2. Try to play a specific song from Spotify:
```
gst-launch-1.0 playbin3 uri=spotify:track:3i3P1mGpV9eRlfKccjDjwi?username=[$USERNAME]\&password=[$PASSWORD]\&cache-credentials=cache\&cache-files=cache
```
_Note: Replace **[$USERNAME]** and **[$PASSWORD]** with your own Spotify credentials._