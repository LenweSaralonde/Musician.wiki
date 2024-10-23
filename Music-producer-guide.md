- [Create music for Musician](#create-music-for-musician)
  * [General MIDI support](#general-midi-support)
  * [Limitations](#limitations)
  * [Use Musician's instruments in music software](#use-musicians-instruments-in-music-software)
  * [Play MIDI on Windows using Musician's instruments](#play-midi-on-windows-using-musicians-instruments)
- [Play live](#play-live)
- [Available instruments](#available-instruments)
  * [Melodic instruments](#melodic-instruments)
  * [Percussions](#percussions)

# Create music for Musician
You can compose your own music for Musician using any MIDI software / hardware able to produce a standard MIDI file.

## General MIDI support
* All notes from C0 (12) to C8 (108) will play (others are just ignored).
* General MIDI instruments that are not implemented in the add-on (see the list below) will be substituted by another one. For example, the lute substitutes to guitars etc. Check [Musician.MidiMapping.lua](https://github.com/LenweSaralonde/Musician/blob/master/constants/Musician.MidiMapping.lua) to learn more.
* Tracks with program (instrument) change events will be splitted into one separate track per instrument.
* The sustain pedal control change is supported.

## Limitations
There are some limitations to take into account :
* Max note duration is approx 5 seconds. Longer notes will repeat.
* All notes play at the same volume level, regardless to the velocity, panning and channel volume information.
* The polyphony is very limited, avoid playing more than 12 notes simultaneously.
* No pitch bend. Pitch control changes will be converted into slided "autotuned" notes by the add-on.

## Use Musician's instruments in music software
All Musician instruments consist in OGG files, with one file per note. Each instrument has a soundfont version in SFZ format, located under Musician's `soundfonts` folder that you can use in your music production software.

SFZ soundfonts can be played using the free [Sforzando VST plugin](https://www.plogue.com/products/sforzando.html). Just drag and drop the .sfz file of the instrument you want to play into Sforzando and you're ready to go.

Don't move or copy the .sfz files out of the add-on's `soundfonts` folder because they directly point to the .ogg files located in the `instruments` folder.

## Play MIDI on Windows using Musician's instruments

[VirtualMIDISynth](https://coolsoft.altervista.org/en/virtualmidisynth) is a software MIDI synthesizer implemented as a Windows multimedia user driver, accessible as a standard MIDI Out device. It can be used by any MIDI software such as Windows Media Player and [MidiEditor](https://www.midieditor.org/) in place of the standard Windows MIDI Mapper.

1. Install [VirtualMIDISynth](https://coolsoft.altervista.org/en/virtualmidisynth). Make sure you have at least version 2.10.2.
2. Launch VirtualMIDISynth.
3. Under the **Soundfonts** tab, click the **Import soundfonts list from file** button then select the `Musician_GM_soundfonts.vmssf` file located inside the `soundfonts` folder of the add-on.<br>
![Soundfont list import button](img/virtual-midi-synth-soundfont-import-button.png)
5. Click **Apply** (saving will take some time).
6. Under the **MIDI Mapper** tab, you can now change the **Default MIDI Out device** and **Windows Media Player default device** to **VirtualMIDISynth #1**.

You may also need to explicitly select **VirtualMIDISynth #1** as **MIDI Out** device in your MIDI software.

If you have installed a plugin to provide additional instruments such as [MusicianExtended](https://www.curseforge.com/wow/addons/musician-extended) and wish to use them in VirtualMIDISynth, you will have to use the `.vmssf` file included in the add-on's `soundfonts` folder.

Don't copy/move the .sfz/.ogg files out of the add-on folders. Always use the original files within the add-on since those can have updates in the future.

Keep in mind that even if your music sounds very close to as it would do in-game, some of the [limitations](#limitations) do not apply with VirtualMIDISynth and should be taken in consideration while composing your MIDI sequence.

# Play live
You can play live using your computer keyboard like a piano. However, it's not the most convenient way to play.

If you own a MIDI keyboard, you can use it to play live. Check out the [Musician MIDI add-on](https://musician.lenwe.io/midi) to learn how to achieve this.

# Available instruments
In this document, MIDI programs are indexed from 0 to 127.

## Melodic instruments
* **Lute** _(24 Acoustic nylon guitar)_ - Renaissance lute. Plays nice for medieval songs but also for classical guitar pieces.
* **Recorder** _(74 Recorder)_ - Set of 4 renaissance recorders: bass, tenor, alto and soprano.
* **Celtic harp** _(46 Orchestral Harp)_
* **Piano** _(0 Grand Piano)_
* **Hammered dulcimer** _(15 Dulcimer)_ - Ancestor of the piano.
* **Bagpipe** _(109 Bagpipe)_
* **Accordion** _(21 Accordion)_
* **Fiddle** _(110 Fiddle)_ - Cheap 19<sup>th</sup> century violin [bought in the street](https://www.youtube.com/watch?v=xxhOi1TTc54). Sounds closer to a street musician / tavern instrument than a concert one.
* **Viola da gamba** _(42 Cello)_ - The Viola da gamba is an ancient cello from the Renaissance era. The sound is more resonant but lacks vibrato due to the presence of frets on the neck of the instrument.
* **Female voice** _(53 Voice Oohs)_ - Very soft and breathy voice. Great for traditional and pop songs.
* **Male voice** _(52 Choir Aahs)_ - Medieval tenor voice, made for Gregorian chant and opera but suits for pop songs as well. High-pitched notes sound like a kid's voice while the low-pitched ones would suit well for a large creature such as an orc or a tauren.
* **Trumpet** _(56 Trumpet)_
* **Sackbut** _(57 Trombone)_ - Ancient trombone from the Renaissance era.
* **War horn** _(60 French horn)_ - The actual instrument is a shofar, an ancient middle-eastern instrument typically made of a ram's horn.
* **Clarinet** _(71 Clarinet)_
* **Bassoon** _(70 Bassoon)_
* **Metal guitar** _(29 Overdriven Guitar)_
* **Clean Guitar** _(27 Electric Guitar Clean)_
* **Bass guitar** _(33 Electric Fingered Bass)_

## Percussions
* **Traditional "bardcore" percussion set** _(0 Standard kit / Acoustic Grand Piano on MIDI channel 10)_ - Collection of traditional percussions including frame drums (bodhrán), tambourines (riq), shakers, djembe etc. Check the key mapping [here](https://github.com/LenweSaralonde/Musician/blob/master/constants/Musician.MidiMapping.lua#L187).
* **Standard drum set** _(16 Power kit / Drawbar Organ on MIDI channel 10)_ - The typical General MIDI standard drum kit. Suitable for pop and heavy metal songs.
* **War drums** _(47 Timpani)_ - Single octave frame drum (bodhrán). Notes are repeated among octaves.
* **Woodblock** _(115 Woodblock)_
* **Tambourine shake** _(119 Reverse Cymbal)_
