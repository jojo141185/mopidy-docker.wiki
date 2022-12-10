If you are using alsa audio output in mopidy and you see the following error message in the mopidy log, the default alsa device in the Docker container is probably misconfigured for your setup.
```
AL lib: (EE) ALCplaybackAlsa_open: Could not open playback device 'default': No such file or directory
```
## Check Playback
To check and probably solve this issue, you can try the following steps:

1. Get a bash shell in the container:
```
docker exec -it -u 0 [CONTAINER_NAME] bash
```
2. Install relevant packages for the following steps:
```
apt update && apt install nano alsa-utils -y
```
3. Try to play some sound
```
aplay /usr/share/sounds/alsa/Front_Center.wav
```
_You will probably receive an error such like:_ 
```
> ALSA lib pcm_dmix.c:1075:(snd_pcm_dmix_open) unable to open slave
> aplay: main:830: audio open error: No such file or directory
```
This could be due to the setting of an incorrect default alsa device.

## Setup default ALSA-Device
- To list your available alsa sound devices run:
```
aplay -l
```
- Check which card and device number you want to set as default. In this example the default hdmi output is on card 0, device 3.
```
**** List of PLAYBACK Hardware Devices ****
card 0: HDMI [HDA ATI HDMI], device 3: HDMI 0 [HDMI 0]
```
1. Create a config file to set the default device:
```
nano /etc/asound.conf
```
2. Copy and paste the following, changing the card number according to your default sound device. 
In this example you will configure card 0, device 3 as the default:
```
pcm.!default {
        type plug
        slave {
                pcm "hw:0,3"
        }
}

ctl.!default {
        type hw
        card 0
}
```
3. To check your new config run the following command again:
```
aplay /usr/share/sounds/alsa/Front_Center.wav
```
_You should see that the file starts playing:_ 
```
> Playing WAVE '/usr/share/sounds/alsa/Front_Center.wav' : Signed 16 bit Little Endian, Rate 48000 Hz, Mono
```