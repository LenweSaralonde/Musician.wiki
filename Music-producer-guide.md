- [Create music for Musician](#create-music-for-musician)
  * [General MIDI support](#general-midi-support)
  * [Limitations](#limitations)
  * [Use Musician's instruments in music software](#use-musician-s-instruments-in-music-software)
- [Play live](#play-live)
- [Available instruments](#available-instruments)
  * [Melodic instruments](#melodic-instruments)
  * [Percussions](#percussions)

# Create music for Musician
You can compose your own music for Musician using any MIDI software / hardware able to produce a standard MIDI file. 

## General MIDI support
* All notes from C0 (12) to C8 (108) will play (others are just ignored).
* General MIDI instruments that are not implemented in the add-on (see the list below) will be substituted by another one. For example, the hammered dulcimer substitutes to piano, lute to guitars etc. Check [Musician.MidiMapping.lua](https://github.com/LenweSaralonde/Musician/blob/master/constants/Musician.MidiMapping.lua) to learn more.
* Tracks with program (instrument) change events will be splitted into one separate track per instrument.
* The sustain pedal control change is supported.

## Limitations
There are some limitations to take into account :
* Max note duration is approx 5 seconds. Longer notes will just stop playing.
* All notes play with the same volume, regardless to the velocity, panning and channel volume information.
* The polyphony is very limited, avoid playing more than 12 notes simultaneously.
* No pitch bend. Pitch control changes will be converted into slided "autotuned" notes by the add-on.

## Use Musician's instruments in music software
All Musician instruments consists in OGG files, with one file per note. Each instrument has a soundfont version in SFZ format, located under Musician's `soundfonts` folder that you can use in your music production software.

SFZ soundfonts can be played using the free [Sforzando VST plugin](https://www.plogue.com/products/sforzando.html). Just drag and drop the .sfz file of the instrument you want to play into Sforzando and you're ready to go. 

Don't move or copy the .sfz files out of the add-on's `soundfonts` folder because they directly point to the .ogg files located in the `instruments` folder.

# Play live
You can play live using your computer keyboard like a piano. However, it's not the most convenient way to play. 

If you own a MIDI keyboard, you can use it to play live. Check out the [Musician MIDI add-on](https://musician.lenwe.io/midi) to learn how to achieve this.

# Available instruments

## Melodic instruments
* **Lute** _(24 Acoustic guitar)_ - Renaissance lute. Plays nice for medieval songs but also for classical guitar pieces.
* **Recorder** _(74)_ - Set of 4 renaissance recorders: bass, tenor, alto and soprano.
* **Celtic harp** _(46)_
* **Hammered dulcimer** _(15)_ - Ancestor of the piano.
* **Bagpipe** _(109)_
* **Accordion** _(22)_
* **Fiddle** _(110)_ - Cheap 19<sup>th</sup> century violin [bought in the street](https://www.youtube.com/watch?v=xxhOi1TTc54). Sounds closer to a street musician / tavern instrument than a concert one.
* **Viola da gamba** _(42)_ - The Viola da gamba is an ancient cello from the Renaissance era. The sound is more resonant but lacks vibrato due to the presence of frets on the neck of the instrument.
* **Female voice** _(53 Voice Oohs)_ - Very soft and breathy voice. Great for traditional and pop songs.
* **Male voice** _(52 Choir Aahs)_ - Medieval tenor voice, made for Gregorian chant and opera but suits for pop songs as well. High-pitched notes sound like a kid's voice while the low-pitched ones would suit well for a large creature such as an orc or a tauren.
* **Trumpet** _(56)_
* **Sackbut** _(57)_ - Ancient trombone from the Renaissance era.
* **War horn** _(60 French horn)_ - The actual instrument is a shofar, an ancient middle-eastern instrument typically made of a ram's horn.
* **Clarinet** _(71)_
* **Bassoon** _(70)_
* **Metal guitar** _(29)_
* **Clean Guitar** _(27)_
* **Bass guitar** _(33 Fingered bass)_

## Percussions
* **Traditional percussion set** _(drum kit 0)_ - Collection of traditional percussions including frame drums (bodhrán), tambourines (riq), shakers, djembe etc.
* **Standard drum set** _(drum kit 16)_ - The typical General MIDI standard drum kit. Suitable for pop and heavy metal songs.
* **War drums** _(47 Timpani)_ - Single octave frame drum (bodhrán). Notes are repeated among octaves.
* **Woodblock** _(115)_
* **Tambourine shake** _(119)_
