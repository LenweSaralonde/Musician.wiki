Live play module

- [Functions](#functions)
  * [Musician.Live.Init](#musicianliveinit)
  * [Musician.Live.EnableLive](#musicianliveenablelive)
  * [Musician.Live.IsLiveEnabled](#musicianliveisliveenabled)
  * [Musician.Live.IsPlaying](#musicianliveisplaying)
  * [Musician.Live.IsStreaming](#musicianliveisstreaming)
  * [Musician.Live.CanStream](#musicianlivecanstream)
  * [Musician.Live.CreateLiveSong](#musicianlivecreatelivesong)
  * [Musician.Live.InsertNote](#musicianliveinsertnote)
  * [Musician.Live.SetSustain](#musicianlivesetsustain)
  * [Musician.Live.NoteOn](#musicianlivenoteon)
  * [Musician.Live.NoteOff](#musicianlivenoteoff)
  * [Musician.Live.BandNote](#musicianlivebandnote)
  * [Musician.Live.AllNotesOff](#musicianliveallnotesoff)
  * [Musician.Live.IsBandSyncMode](#musicianliveisbandsyncmode)
  * [Musician.Live.IsPlayerSynced](#musicianliveisplayersynced)
  * [Musician.Live.GetSyncedBandPlayers](#musicianlivegetsyncedbandplayers)
  * [Musician.Live.ToggleBandSyncMode](#musicianlivetogglebandsyncmode)
  * [Musician.Live.SetBandSyncMode](#musicianlivesetbandsyncmode)
  * [Musician.Live.OnBandSync](#musicianliveonbandsync)
  * [Musician.Live.OnGroupJoined](#musicianliveongroupjoined)
  * [Musician.Live.OnBandSyncQuery](#musicianliveonbandsyncquery)
  * [Musician.Live.OnGroupLeft](#musicianliveongroupleft)
  * [Musician.Live.OnRosterUpdate](#musicianliveonrosterupdate)
  * [Musician.Live.OnSongStop](#musicianliveonsongstop)
  * [Musician.Live.OnLiveNote](#musicianliveonlivenote)

# Functions
## Musician.Live.Init
Init live mode
```lua
Musician.Live.Init()
```

## Musician.Live.EnableLive
Enable or disable live mode
```lua
Musician.Live.EnableLive(enabled)
```
**Arguments**
* **enabled** _(boolean)_

## Musician.Live.IsLiveEnabled
Indicate whenever the live mode is enabled
```lua
isLiveEnabled = Musician.Live.IsLiveEnabled()
```

**Returns**
* **isLiveEnabled** _(boolean)_

## Musician.Live.IsPlaying
Indicate whenever the player is playing live music, regardless if in solo or live mode
```lua
isPlaying = Musician.Live.IsPlaying()
```

**Returns**
* **isPlaying** _(boolean)_

## Musician.Live.IsStreaming
Indicate whenever the player is streaming live music
```lua
isStreaming = Musician.Live.IsStreaming()
```

**Returns**
* **isStreaming** _(boolean)_

## Musician.Live.CanStream
Indicate whenever the live mode can stream
```lua
canStream = Musician.Live.CanStream()
```

**Returns**
* **canStream** _(boolean)_

## Musician.Live.CreateLiveSong
Create the live song for streaming, if needed

and assign it to Musician.streamingSong
```lua
Musician.Live.CreateLiveSong()
```

## Musician.Live.InsertNote
Send note
```lua
Musician.Live.InsertNote(noteOn, key, layer, instrument)
```
**Arguments**
* **noteOn** _(boolean)_ Note on/off
* **key** _(int)_ MIDI key index
* **layer** _(int)_
* **instrument** _(int)_

## Musician.Live.SetSustain
Set sustain state for the layer
```lua
Musician.Live.SetSustain(enable, layer)
```
**Arguments**
* **enable** _(boolean)_
* **layer** _(int)_

## Musician.Live.NoteOn
Send note on
```lua
Musician.Live.NoteOn(key, layer, instrument, isChordNote, source)
```
**Arguments**
* **key** _(int)_ MIDI key index
* **layer** _(int)_
* **instrument** _(int)_
* **isChordNote** _(boolean)_ _(default=false)_
* **source** _(table)_ UI component triggering the note _(optional)_

## Musician.Live.NoteOff
Send note off
```lua
Musician.Live.NoteOff(key, layer, instrument, isChordNote, sustainedNote)
```
**Arguments**
* **key** _(int)_ MIDI key index
* **layer** _(int)_
* **instrument** _(int)_
* **isChordNote** _(boolean)_ _(default=false)_
* **sustainedNote** _(table)_ Stop this previously sustained note instead of the note on _(default=false)_

## Musician.Live.BandNote
Send note event in band mode
```lua
Musician.Live.BandNote(noteOn, key, layer, instrument)
```
**Arguments**
* **noteOn** _(boolean)_
* **key** _(int)_ MIDI key index
* **layer** _(int)_
* **instrument** _(int)_

## Musician.Live.AllNotesOff
Set all notes to off
```lua
Musician.Live.AllNotesOff(onlyForLayer)
```
**Arguments**
* **onlyForLayer** _(int)_

## Musician.Live.IsBandSyncMode
Indicate if the player in band sync mode
```lua
isBandSyncMode = Musician.Live.IsBandSyncMode()
```

**Returns**
* **isBandSyncMode** _(boolean)_

## Musician.Live.IsPlayerSynced
Indicate if the provided player is in band sync mode
```lua
isPlayerSynced = Musician.Live.IsPlayerSynced(player)
```
**Arguments**
* **player** _(string)_

**Returns**
* **isPlayerSynced** _(boolean)_

## Musician.Live.GetSyncedBandPlayers
Return the list of synced band players
```lua
readyPlayers = Musician.Live.GetSyncedBandPlayers()
```

**Returns**
* **readyPlayers** _(table)_

## Musician.Live.ToggleBandSyncMode
Set sync mode
```lua
Musician.Live.ToggleBandSyncMode(enabled)
```
**Arguments**
* **enabled** _(boolean)_

## Musician.Live.SetBandSyncMode
Set band sync mode
```lua
success = Musician.Live.SetBandSyncMode(enabled)
```
**Arguments**
* **enabled** _(boolean)_

**Returns**
* **success** _(boolean)_

## Musician.Live.OnBandSync
Receive band sync mode message
```lua
Musician.Live.OnBandSync()
```

## Musician.Live.OnGroupJoined
OnGroupJoined
```lua
Musician.Live.OnGroupJoined()
```

## Musician.Live.OnBandSyncQuery
OnBandSyncQuery
```lua
Musician.Live.OnBandSyncQuery()
```

## Musician.Live.OnGroupLeft
OnGroupLeft
```lua
Musician.Live.OnGroupLeft()
```

## Musician.Live.OnRosterUpdate
OnRosterUpdate
```lua
Musician.Live.OnRosterUpdate()
```

## Musician.Live.OnSongStop
OnSongStop
```lua
Musician.Live.OnSongStop(event, song)
```
**Arguments**
* **event** _(string)_
* **song** _(Musician.song)_

## Musician.Live.OnLiveNote
OnLiveNote
```lua
Musician.Live.OnLiveNote()
```

