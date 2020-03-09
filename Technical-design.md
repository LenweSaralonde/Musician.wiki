## Play music with the WoW API
The basic principle of Musician consists in playing audio recordings of instrument notes in time with a musical score or manually by the player using the computer keyboard. 

The inspiration was taken from the [Mellotron](https://en.wikipedia.org/wiki/Mellotron), an electro-mechanical keyboard instrument from the 1960’s on which each key plays a magnetic tape of the recorded note. This instrument and it’s very distinctive sound was made popular by artists such as The Beatles and David Bowie.

Musician relies on 2 core functions of the WoW API: [PlaySoundFile](https://wow.gamepedia.com/API_PlaySoundFile) and [StopSound](https://wow.gamepedia.com/API_StopSound).

```lua
willPlay, soundHandle = PlaySoundFile(soundFile, channel)
```
[PlaySoundFile](https://wow.gamepedia.com/API_PlaySoundFile) accepts a path to an OGG  file and a game sound channel. In our case, sounds are always played through the `SFX` channel so they are affected by the environmental audio effects (i.e. reverb when inside the Stormwind Cathedral etc.) which provides a more immersive experience.

The note keeps playing until [StopSound](https://wow.gamepedia.com/API_StopSound) is called or when the note exceeds the actual sound file duration.

```lua
StopSound(soundHandle, fadeoutTime)
```
[StopSound](https://wow.gamepedia.com/API_StopSound) accepts as parameter the sound handle provided by [PlaySoundFile](https://wow.gamepedia.com/API_PlaySoundFile), but also a `fadeoutTime`. The fade out is essential in the case of playing musical notes to simulate the decay of the instrument and avoiding the note to end abruptly which would not sound natural at all.

Unfortunately, there is nothing more we can do with the WoW API. There is no way to change the volume, the panning, to set loop points or an envelope (except for the decay as explained above). Everything has to be pre-recorded in a sound file with a limited duration.

## Creating a sample library
## File caching
## MIDI converter
## Song import
## Registry
## Communication
## Live play
## Visual feedback