Sampler engine

- [Functions](#functions)
  * [Musician.Sampler.Init](#musiciansamplerinit)
  * [Musician.Sampler.NoteName](#musiciansamplernotename)
  * [Musician.Sampler.NoteKey](#musiciansamplernotekey)
  * [Musician.Sampler.GetInstrumentName](#musiciansamplergetinstrumentname)
  * [Musician.Sampler.GetLocalizedMIDIInstrumentName](#musiciansamplergetlocalizedmidiinstrumentname)
  * [Musician.Sampler.GetInstrumentData](#musiciansamplergetinstrumentdata)
  * [Musician.Sampler.GetSoundFile](#musiciansamplergetsoundfile)
  * [Musician.Sampler.GetReleaseSoundFile](#musiciansamplergetreleasesoundfile)
  * [Musician.Sampler.IsInstrumentPlucked](#musiciansamplerisinstrumentplucked)
  * [Musician.Sampler.PlaySoundFile](#musiciansamplerplaysoundfile)
  * [Musician.Sampler.PlayNote](#musiciansamplerplaynote)
  * [Musician.Sampler.StopNote](#musiciansamplerstopnote)
  * [Musician.Sampler.OnUpdate](#musiciansampleronupdate)
  * [Musician.Sampler.StopOldestNote](#musiciansamplerstopoldestnote)
  * [Musician.Sampler.GetSampleId](#musiciansamplergetsampleid)
  * [Musician.Sampler.SetMuted](#musiciansamplersetmuted)
  * [Musician.Sampler.GetMuted](#musiciansamplergetmuted)

# Functions
## Musician.Sampler.Init
Init sampler engine
```lua
Musician.Sampler.Init()
```

## Musician.Sampler.NoteName
Return the note name corresponding its MIDI key
```lua
name = Musician.Sampler.NoteName(key)
```
**Arguments**
* **key** _(int)_ MIDI key index

**Returns**
* **name** _(string)_ from Musician.NOTE_NAMES

## Musician.Sampler.NoteKey
Return the MIDI key of the note name
```lua
key = Musician.Sampler.NoteKey(noteName)
```
**Arguments**
* **noteName** _(string)_ from Musician.NOTE_NAMES

**Returns**
* **key** _(int)_

## Musician.Sampler.GetInstrumentName
Return instrument name from its MIDI ID and key number
```lua
instrumentName = Musician.Sampler.GetInstrumentName(instrument, key)
```
**Arguments**
* **instrument** _(int)_ MIDI instrument ID
* **key** _(int)_ Only needed to get the final instrument name for traditional percussions _(optional)_

**Returns**
* **instrumentName** _(string)_ used as key in Musician.INSTRUMENTS

## Musician.Sampler.GetLocalizedMIDIInstrumentName
Return localized General MIDI instrument name
```lua
localizedInstrumentName = Musician.Sampler.GetLocalizedMIDIInstrumentName(instrument)
```
**Arguments**
* **instrument** _(int)_

**Returns**
* **localizedInstrumentName** _(string)_

## Musician.Sampler.GetInstrumentData
Return instrument data for given MIDI key number
```lua
instrumentData = Musician.Sampler.GetInstrumentData(instrumentName, key)
```
**Arguments**
* **instrumentName** _(string)_
* **key** _(int)_ MIDI key number

**Returns**
* **instrumentData** _(table)_ from Musician.INSTRUMENTS

## Musician.Sampler.GetSoundFile
Get the path to a sound file for an instrument and a key.

Also returns the instrument data from Musician.INSTRUMENTS

and all other suitable sound file paths for randomization.
```lua
soundFile, instrumentData, soundFiles = Musician.Sampler.GetSoundFile(instrument, key)
```
**Arguments**
* **instrument** _(int|string|table)_ MIDI instrument index, instrument name or instrument data
* **key** _(int)_ MIDI key

**Returns**
* **soundFile** _(string|nil)_ file path to be played
* **instrumentData** _(table|nil)_ from Musician.INSTRUMENTS
* **soundFiles** _(table|nil)_ all possible file paths for this instrument and note, when applicable

## Musician.Sampler.GetReleaseSoundFile
Get the release sound file, if applicable
```lua
releaseSoundFile = Musician.Sampler.GetReleaseSoundFile(instrumentData, key)
```
**Arguments**
* **instrumentData** _(table)_
* **key** _(int)_ MIDI key

**Returns**
* **releaseSoundFile** _(string|nil)_

## Musician.Sampler.IsInstrumentPlucked
Returns true if the provided instrument is "plucked".
```lua
isPlucked = Musician.Sampler.IsInstrumentPlucked(instrument)
```
**Arguments**
* **instrument** _(int)_ MIDI instrument ID

**Returns**
* **isPlucked** _(boolean)_

## Musician.Sampler.PlaySoundFile
Play a sound file using the first available sound channel.
```lua
willPlay, soundHandle, channel = Musician.Sampler.PlaySoundFile(soundFile)
```
**Arguments**
* **soundFile** _(string)_ Path to the sound file

**Returns**
* **willPlay** _(boolean|nil)_
* **soundHandle** _(int|nil)_
* **channel** _(string|nil)_

## Musician.Sampler.PlayNote
Start playing a note
```lua
handle, willPlay = Musician.Sampler.PlayNote(instrument, key, loopNote, track, player)
```
**Arguments**
* **instrument** _(int|string|table)_ MIDI instrument index, instrument name or instrument data
* **key** _(int)_ Note MIDI key
* **loopNote** _(boolean)_ The note sample should be looped (long note or live note)
* **track** _(table)_ The track the note comes from _(optional)_
* **player** _(string)_ The normalized name of the player who plays the note _(optional)_

**Returns**
* **handle** _(int)_
* **willPlay** _(boolean)_

## Musician.Sampler.StopNote
Stop playing note
```lua
Musician.Sampler.StopNote(handle, decay)
```
**Arguments**
* **handle** _(int)_ The note handle returned by PlayNote()
* **decay** _(number)_ Override instrument decay _(optional)_

## Musician.Sampler.OnUpdate
Main on frame update function
```lua
Musician.Sampler.OnUpdate()
```

## Musician.Sampler.StopOldestNote
Stop playing the oldest note to release a polyphony slot
```lua
Musician.Sampler.StopOldestNote()
```

## Musician.Sampler.GetSampleId
Return sample ID for note and instrument data
```lua
sampleId = Musician.Sampler.GetSampleId(instrumentData, key)
```
**Arguments**
* **instrumentData** _(table)_ as returned by Musician.Sampler.GetInstrumentData()
* **key** _(int)_ MIDI key number

**Returns**
* **sampleId** _(string)_

## Musician.Sampler.SetMuted
Set global mute state
```lua
Musician.Sampler.SetMuted(isMuted)
```
**Arguments**
* **isMuted** _(boolean)_

## Musician.Sampler.GetMuted
Return global mute state
```lua
isMuted = Musician.Sampler.GetMuted()
```

**Returns**
* **isMuted** _(boolean)_

