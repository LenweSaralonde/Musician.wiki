## Play music with the WoW API
The basic principle of Musician consists in playing audio recordings of instrument notes in time with a musical score or manually by the player using the computer keyboard.

The inspiration was taken from the [Mellotron](https://en.wikipedia.org/wiki/Mellotron), an electro-mechanical keyboard instrument from the 1960’s on which each key plays a magnetic tape of the recorded note. This instrument and it’s very distinctive sound was made popular by artists such as The Beatles and David Bowie.

Musician relies on 2 core functions of the WoW API: [PlaySoundFile](https://wow.gamepedia.com/API_PlaySoundFile) and [StopSound](https://wow.gamepedia.com/API_StopSound).

```lua
willPlay, soundHandle = PlaySoundFile(soundFile, channel)
```
[PlaySoundFile](https://wow.gamepedia.com/API_PlaySoundFile) accepts a path to an OGG file and a game audio channel. In our case, sounds are always played through the `SFX` channel so they are affected by the environmental audio effects (i.e. reverb when inside the Stormwind Cathedral etc.) which provides a more immersive experience.

The note keeps playing until [StopSound](https://wow.gamepedia.com/API_StopSound) is called or when the note exceeds the actual sound file duration.

```lua
StopSound(soundHandle, fadeoutTime)
```
[StopSound](https://wow.gamepedia.com/API_StopSound) accepts as parameter the sound handle provided by [PlaySoundFile](https://wow.gamepedia.com/API_PlaySoundFile), but also a `fadeoutTime`. The fade out is essential in the case of playing musical notes to simulate the decay of the instrument and avoiding the note to end abruptly which would not sound natural at all.

Unfortunately, there is nothing more we can do with the WoW API. There is no way to change the volume, the panning, to set loop points or an envelope (except for the decay as explained above). Everything has to be pre-recorded in a sound file with a limited duration.

## Creating a sample library
To be able to play music, we first need to create a sample library, with as much sound files as there are notes and instruments.

This can be achieved by recording each individual note of each instrument but since it requires the help of an actual musician, a full recording setup and a lot of time, the easy way is to generate the samples out of virtual instruments using a DAW such as FL Studio.

The maximum duration of each note is set to 6 seconds which covers 99% of the needs, without taking too much disk space. The note range start from the MIDI C0 (12 @ 16.3515 Hz) to C8 (108 @ 4186 Hz).

A [MIDI file](https://github.com/LenweSaralonde/MusicianTools/blob/master/instrument-template/6-second-C0-C8.mid) containing all the notes is rendered using the virtual instrument we want to use in WoW into a single WAV file, that is then splitted into individual OGG files using [a Node.js script](https://github.com/LenweSaralonde/MusicianTools/tree/master/slicer) and [FFmpeg](https://www.ffmpeg.org/).

The slicer script also performs some normalization for each individual note sample file to ensure each instrument has a constant volume level, is loud enough to be properly heard in game among the other instruments and avoid clipping when many simultaneous notes are playing.

The normalization settings usually applied are :
* -10dB peak normalization for plucked instruments (harp, guitar etc.)
* -20dB RMS normalization for continuous instruments (violin, flute, voice etc.)
* -4dB peak normalization for drums (they need to be louder to preserve the dynamics)

## File caching
Musician plays OGG files in time with the music using [PlaySoundFile](https://wow.gamepedia.com/API_PlaySoundFile). The main limitation of this function is it's synchronous: the entire WoW client process has to wait for the sound file to be loaded to continue.

Loading a single sample file takes approximately 5 ms from an SSD but can take up to 30 ms from a 5400 RPM HDD. To avoid situations such as the game freezing while playing music, especially on computers running WoW from an HDD, the samples files should be preloaded in RAM.

Operating systems such as Windows and macOS keep a copy of frequently accessed files in the unused portion of RAM: the [page cache](https://en.wikipedia.org/wiki/Page_cache). Loading a sample file that present in the page cache only takes a few microseconds which does not affect game performance at all.

To ensure the sample files are already present the page cache while playing music, the [Preloader](../blob/master/core/Musician.Preloader.lua) first loads all the ~2000 samples when the player logs into the game (it just calls [PlaySoundFile](https://wow.gamepedia.com/API_PlaySoundFile) then [StopSound](https://wow.gamepedia.com/API_StopSound) right away so the sample file is loaded but is not actually played). The loading rate is calculated in real time to avoid FPS drop while loading for the first time after a cold start. If music starts playing during the process, the samples that have not been loaded yet will not play.

When all the samples are loaded, the process starts again and keeps running over and over at a slower rate to ensure the OS keeps them inside the page cache.

On computers having less RAM than recommended by Blizzard for WoW, some issues may occur if there is no enough free RAM to keep all the samples in page cache.

## MIDI converter
The WoW UI does not allow to open files except assets that belong to the add-on or the game itself. The only way to import an external file is to copy-paste its contents as text in a text field.

MIDI files, aka "SMF" format is quite complex and it's a binary format. They can't safely be opened in a text editor and copy-pasted. The only way to import a MIDI file in a WoW add-on is to convert it into text.

The idea of a basic web application that converts MIDI files into text quickly appeared to be the most obvious solution. The web page can be [hosted online](https://musician.lenwe.io/import) and accessed from a shortened easy-to-remember URL. In addition, it can be bundled with the add-on as it runs entirely on client side in the browser.

The converter was initially made from a forked version of the web [MIDI to JSON converter](https://github.com/Tonejs/Midi) from [Tonejs](https://github.com/Tonejs). It was then rewritten using [midi-file](https://github.com/carter-thaxton/midi-file) to work at a lower level, closer to the initial MIDI format.

Some processing has to be made to the song prior to importing it into the add-on. The note-on / note-off events are adjusted accordingly to sustain pedal events. In addition, due to the fact that WoW's sound API doesn't allow pitch variation, the notes affected by pitch-bend events are sliced to the closest semitone, as an autotune would do.

Finally, a new binary music file is generated in a format that is designed for Musician. The binary file is then converted into text using base64 encoding so it can be copy-pasted in WoW.

## Song import
## Registry
## Communication
## Live play
## Visual feedback