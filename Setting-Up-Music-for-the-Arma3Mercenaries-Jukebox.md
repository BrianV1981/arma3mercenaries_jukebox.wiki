/*
# **Setting Up Music for the Arma3Mercenaries Jukebox**

## Overview

The Arma3Mercenaries Jukebox system is designed to provide customizable music playback in your Arma 3 missions. To maintain a clean and organized structure, music tracks are stored in a separate folder within the main mission directory. The following guide explains how to set up your music tracks, including where to place them and how to reference them in the configuration files.

## Music Folder Setup

### Directory Structure

Place your music files in a folder named `music` within your main mission folder. The directory structure should look like this:

```
MainMissionFolder/
│
├── music/
│   ├── bird.ogg
│   ├── black.ogg
│   ├── boots.ogg
│   ├── bully.ogg
│   ├── cisco.ogg
│   ├── fortunate.ogg
│   ├── foxiran1.ogg
│   ├── hush.ogg
│   ├── letter.ogg
│   ├── pompeo1.ogg
│   ├── preacher.ogg
│   ├── shakin.ogg
│   ├── trumpspeach1.ogg
│   ├── silence_60m.ogg
│   ├── silence_45m.ogg
│   ├── silence_30m.ogg
│   ├── silence_15m.ogg
│
└── description.ext

```
### Adding Your Own Tracks

To add your own music, simply place the .ogg files into the music folder. Ensure the files are properly named and referenced in your configuration file.

## Configuration File: arma3mercenaries_jukeboxMusic.hpp

The configuration file arma3mercenaries_jukeboxMusic.hpp defines each track, including its name, file path, and metadata like artist and title. Below is an example of how to structure your tracks:

```
class CfgMusic {
    class myTrack1 {
        name = "myTrack1";
        sound[] = {"music/bird.ogg", db+3, 1};
        titles[] = {};
        tag = "jukeboxRadio";
        duration = 121;
        artist = "The Trashmen";
        title = "Surfing Bird";
    };
    class myTrack2 {
        name = "myTrack2";
        sound[] = {"music/black.ogg", db+3, 1};
        titles[] = {};
        tag = "jukeboxRadio";
        duration = 121;
        artist = "The Rolling Stones";
        title = "Paint It, Black";
    };
    // Add your own tracks here
};
```

### Example Tracks

Three example tracks and four "silent" tracks are provided for copyright purposes. However, you can easily add your own music tracks by following the format above. Be sure to update the sound[], artist, and title fields to match your track information.

### Silent Tracks

Four silent tracks (silence_60m.ogg, silence_45m.ogg, silence_30m.ogg, silence_15m.ogg) are included as a workaround for the mute functionality. These tracks are used when the mute button is pressed, effectively stopping the music for the specified duration.

## Important Notes

- **File Format**: Ensure all music files are in .ogg format, as this is the format supported by Arma 3.
- **Path References**: Always reference the correct path to your music files in the arma3mercenaries_jukeboxMusic.hpp configuration.
- **Customization**: You are free to add as many tracks as you like, just follow the structure outlined above.

## Conclusion

Setting up your own music for the Arma3Mercenaries Jukebox is straightforward. With the correct directory structure and configuration, you can customize your mission’s soundtrack to enhance the gameplay experience. Whether using the provided tracks or adding your own, the system is designed to be flexible and easy to manage.
*/
