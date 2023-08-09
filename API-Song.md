Song class

- [Fields](#fields)
  * [id](#id)
  * [crc32](#crc32)
  * [tracks](#tracks)
  * [duration](#duration)
  * [name](#name)
  * [player](#player)
  * [sender](#sender)
  * [notified](#notified)
  * [playing](#playing)
  * [streaming](#streaming)
  * [importing](#importing)
  * [exporting](#exporting)
  * [chunkDuration](#chunkduration)
  * [mode](#mode)
  * [header](#header)
  * [isLiveStreamingSong](#islivestreamingsong)
  * [cropFrom](#cropfrom)
  * [cropTo](#cropto)
  * [cursor](#cursor)
  * [soloTracks](#solotracks)
  * [polyphony](#polyphony)
  * [drops](#drops)
- [Functions](#functions)
  * [Musician.Song.create](#musiciansongcreate)
  * [Musician.Song:GetId](#musiciansonggetid)
  * [Musician.Song:IsPlaying](#musiciansongisplaying)
  * [Musician.Song:GetProgression](#musiciansonggetprogression)
  * [Musician.Song:GetTrack](#musiciansonggettrack)
  * [Musician.Song:SetTrackMuted](#musiciansongsettrackmuted)
  * [Musician.Song:SetTrackSolo](#musiciansongsettracksolo)
  * [Musician.Song:SetTrackAccent](#musiciansongsettrackaccent)
  * [Musician.Song:SetTrackTranspose](#musiciansongsettracktranspose)
  * [Musician.Song:SetTrackInstrument](#musiciansongsettrackinstrument)
  * [Musician.Song:SetCropFrom](#musiciansongsetcropfrom)
  * [Musician.Song:SetCropTo](#musiciansongsetcropto)
  * [Musician.Song:Play](#musiciansongplay)
  * [Musician.Song:Reset](#musiciansongreset)
  * [Musician.Song:Seek](#musiciansongseek)
  * [Musician.Song:Resume](#musiciansongresume)
  * [Musician.Song:ResumeNotes](#musiciansongresumenotes)
  * [Musician.Song:Stop](#musiciansongstop)
  * [Musician.Song.OnUpdate](#musiciansongonupdate)
  * [Musician.Song:PlayOnFrame](#musiciansongplayonframe)
  * [Musician.Song:IsAudible](#musiciansongisaudible)
  * [Musician.Song:NoteOn](#musiciansongnoteon)
  * [Musician.Song:NoteOff](#musiciansongnoteoff)
  * [Musician.Song:TrackNotesOff](#musiciansongtracknotesoff)
  * [Musician.Song:SongNotesOff](#musiciansongsongnotesoff)
  * [Musician.Song:ImportFromBase64](#musiciansongimportfrombase64)
  * [Musician.Song:ImportCompressed](#musiciansongimportcompressed)
  * [Musician.Song:Import](#musiciansongimport)
  * [Musician.Song:Export](#musiciansongexport)
  * [Musician.Song:ExportCompressed](#musiciansongexportcompressed)
  * [Musician.Song:CancelImport](#musiciansongcancelimport)
  * [Musician.Song:CancelExport](#musiciansongcancelexport)
  * [Musician.Song:OnImportError](#musiciansongonimporterror)
  * [Musician.Song:OnExportError](#musiciansongonexporterror)
  * [Musician.Song:Clone](#musiciansongclone)
  * [Musician.Song:Wipe](#musiciansongwipe)
  * [Musician.Song:Stream](#musiciansongstream)
  * [Musician.Song:StopStreaming](#musiciansongstopstreaming)
  * [Musician.Song:AppendChunk](#musiciansongappendchunk)
  * [Musician.Song:StreamOnFrame](#musiciansongstreamonframe)
  * [Musician.Song:PackChunk](#musiciansongpackchunk)
  * [Musician.Song.UnpackChunkHeader](#musiciansongunpackchunkheader)
  * [Musician.Song.UnpackChunkData](#musiciansongunpackchunkdata)
  * [Musician.Song.GetPlayingSongs](#musiciansonggetplayingsongs)
  * [Musician.Song.GetPlayingSongCount](#musiciansonggetplayingsongcount)
  * [Musician.Song:ConvertToLive](#musiciansongconverttolive)

# Fields
* **id** _(int)_  Song ID, used for streaming
* **crc32** _(int)_  CRC32 of imported song data
* **tracks** _(table)_  Song tracks, including instrument and notes
* **duration** _(int)_  Song duration in seconds
* **name** _(string)_  Song title
* **player** _(string)_  Player name, with realm slug
* **sender** _(string)_  Name of the player who sent the song
* **notified** _(boolean)_  True when the notification for the song playing has been displayed
* **playing** _(boolean)_  True when the song is playing
* **streaming** _(boolean)_  True when the song is streaming
* **importing** _(boolean)_  True when the song is being imported
* **exporting** _(boolean)_  True when the song is being exported
* **chunkDuration** _(number)_  Duration of a streaming chunk, in seconds
* **mode** _(int)_  Song mode
* **header** _(string)_  Song file header that determines the file format
* **isLiveStreamingSong** _(boolean)_  Song is used for, or results from live streaming from the current player
* **cropFrom** _(number)_  Play song from this position
* **cropTo** _(number)_  Play song until this position
* **cursor** _(number)_  Cursor position, in seconds
* **soloTracks** _(int)_  Number of tracks in solo
* **polyphony** _(int)_  Current theoretical polyphony
* **drops** _(int)_  Dropped notes
# Functions
## Musician.Song.create
Song class
```lua
Musician.Song.create()
```

## Musician.Song:GetId
Return song ID
```lua
songId = Musician.Song:GetId()
```

**Returns**
* **songId** _(int)_

## Musician.Song:IsPlaying
Return true if the song is playing or about to be played (preloading).
```lua
isPlaying = Musician.Song:IsPlaying()
```

**Returns**
* **isPlaying** _(boolean)_

## Musician.Song:GetProgression
Return playing progression
```lua
progression = Musician.Song:GetProgression()
```

**Returns**
* **progression** _(number)_

## Musician.Song:GetTrack
Get track by index
```lua
track = Musician.Song:GetTrack(trackIndex)
```
**Arguments**
* **trackIndex** _(int)_

**Returns**
* **track** _(table)_

## Musician.Song:SetTrackMuted
Mute or unmute track
```lua
Musician.Song:SetTrackMuted(track, isMuted)
```
**Arguments**
* **track** _(int|table)_
* **isMuted** _(boolean)_

## Musician.Song:SetTrackSolo
Set/unset track solo
```lua
Musician.Song:SetTrackSolo(track, isSolo)
```
**Arguments**
* **track** _(int|table)_
* **isSolo** _(boolean)_

## Musician.Song:SetTrackAccent
Set/unset track accent
```lua
Musician.Song:SetTrackAccent(track, isAccent)
```
**Arguments**
* **track** _(int|table)_
* **isAccent** _(boolean)_

## Musician.Song:SetTrackTranspose
Set track transposition in semitones
```lua
Musician.Song:SetTrackTranspose(track, semitones)
```
**Arguments**
* **track** _(int|table)_
* **semitones** _(int)_

## Musician.Song:SetTrackInstrument
Set track instrument MIDI ID
```lua
Musician.Song:SetTrackInstrument(track, midiId)
```
**Arguments**
* **track** _(int|table)_
* **midiId** _(int)_

## Musician.Song:SetCropFrom
Set crop from point
```lua
Musician.Song:SetCropFrom(cropFrom)
```
**Arguments**
* **cropFrom** _(number)_

## Musician.Song:SetCropTo
Set crop to point
```lua
Musician.Song:SetCropTo(cropTo)
```
**Arguments**
* **cropTo** _(number)_

## Musician.Song:Play
Play song
```lua
Musician.Song:Play(delay)
```
**Arguments**
* **delay** _(number)_ Delay in seconds to wait before playing the song

## Musician.Song:Reset
Reset song to initial position
```lua
Musician.Song:Reset()
```

## Musician.Song:Seek
Seek to position
```lua
Musician.Song:Seek(cursor)
```
**Arguments**
* **cursor** _(number)_

## Musician.Song:Resume
Resume a song playing
```lua
Musician.Song:Resume(eventSent)
```
**Arguments**
* **eventSent** _(boolean)_

## Musician.Song:ResumeNotes
Resume notes after the song was paused
```lua
Musician.Song:ResumeNotes()
```

## Musician.Song:Stop
Stop song
```lua
Musician.Song:Stop()
```

## Musician.Song.OnUpdate
Main on frame update function
```lua
Musician.Song.OnUpdate(elapsed)
```
**Arguments**
* **elapsed** _(number)_

## Musician.Song:PlayOnFrame
Play notes accordingly to every frame.
```lua
Musician.Song:PlayOnFrame(elapsed)
```
**Arguments**
* **elapsed** _(number)_

## Musician.Song:IsAudible
Returns true when the song is being played and can be heard
```lua
isAudible = Musician.Song:IsAudible()
```

**Returns**
* **isAudible** _(boolean)_

## Musician.Song:NoteOn
Play a note
```lua
Musician.Song:NoteOn(track, noteIndex)
```
**Arguments**
* **track** _(table)_ Reference to the track
* **noteIndex** _(int)_ Note index

## Musician.Song:NoteOff
Stop a note of a track
```lua
Musician.Song:NoteOff(track, key, stackIndex)
```
**Arguments**
* **track** _(table)_ Reference to the track
* **key** _(int)_ Note key
* **stackIndex** _(int)_ Note on stack index _(optional)_

## Musician.Song:TrackNotesOff
Stop all notes of a track
```lua
Musician.Song:TrackNotesOff(track)
```
**Arguments**
* **track** _(table)_ Reference to the track

## Musician.Song:SongNotesOff
Stop all notes of the song
```lua
Musician.Song:SongNotesOff()
```

## Musician.Song:ImportFromBase64
Import song from a base 64 encoded string
```lua
Musician.Song:ImportFromBase64(base64data, crop, onComplete)
```
**Arguments**
* **base64data** _(string)_
* **crop** _(boolean)_ Automatically crop song to first and last note
* **onComplete** _(function)_ Called when the whole import process is complete. Argument is true when successful _(optional)_

## Musician.Song:ImportCompressed
Import song from a compressed string
```lua
Musician.Song:ImportCompressed(compressedData, crop, onComplete)
```
**Arguments**
* **compressedData** _(string)_
* **crop** _(boolean)_ Automatically crop song to first and last note
* **onComplete** _(function)_ Called when the whole import process is complete. Argument is true when successful _(optional)_

## Musician.Song:Import
Import song from string
```lua
Musician.Song:Import(data, crop, previousProgression, onComplete)
```
**Arguments**
* **data** _(string)_
* **crop** _(boolean)_ Automatically crop song to first and last note
* **previousProgression** _(number)_ Add previous progression (0-1) _(default=0)_
* **onComplete** _(function)_ Called when the whole import process is complete. Argument is true when successful _(optional)_

## Musician.Song:Export
Export song to string
```lua
Musician.Song:Export(onComplete, progressionFactor)
```
**Arguments**
* **onComplete** _(function)_ Called when the whole export process is complete. Data is provided when successful
* **progressionFactor** _(number)_ (0-1) _(default=1)_

## Musician.Song:ExportCompressed
Export song to compressed string
```lua
Musician.Song:ExportCompressed(onComplete)
```
**Arguments**
* **onComplete** _(function)_ Called when the whole export process is complete. Data is provided when successful

## Musician.Song:CancelImport
Cancel current import
```lua
Musician.Song:CancelImport()
```

## Musician.Song:CancelExport
Cancel current export
```lua
Musician.Song:CancelExport()
```

## Musician.Song:OnImportError
Handle importing error
```lua
Musician.Song:OnImportError(msg, onComplete)
```
**Arguments**
* **msg** _(string)_ Error message
* **onComplete** _(function)_ _(optional)_

## Musician.Song:OnExportError
Handle exporting error
```lua
Musician.Song:OnExportError(msg, onComplete)
```
**Arguments**
* **msg** _(string)_ Error message
* **onComplete** _(function)_ _(optional)_

## Musician.Song:Clone
Clone song
```lua
song = Musician.Song:Clone()
```

**Returns**
* **song** _(Musician.Song)_

## Musician.Song:Wipe
Completely wipes the song data from memory.
```lua
Musician.Song:Wipe()
```

## Musician.Song:Stream
Stream song
```lua
Musician.Song:Stream()
```

## Musician.Song:StopStreaming
Stop streaming song
```lua
Musician.Song:StopStreaming()
```

## Musician.Song:AppendChunk
Append chunk data to current song
```lua
Musician.Song:AppendChunk(chunk, mode, songId, chunkDuration, playtimeLeft, player)
```
**Arguments**
* **chunk** _(table)_
* **mode** _(number)_
* **songId** _(number)_
* **chunkDuration** _(number)_
* **playtimeLeft** _(number)_
* **player** _(string)_

## Musician.Song:StreamOnFrame
Stream a chunk of the song on frame
```lua
Musician.Song:StreamOnFrame(elapsed)
```
**Arguments**
* **elapsed** _(number)_

## Musician.Song:PackChunk
Pack a song chunk
```lua
data = Musician.Song:PackChunk(chunk)
```
**Arguments**
* **chunk** _(table)_

**Returns**
* **data** _(string)_

## Musician.Song.UnpackChunkHeader
Unpack song chunk header
```lua
mode, songId, chunkDuration, playtimeLeft, position, trackCount, headerLength = Musician.Song.UnpackChunkHeader(data)
```
**Arguments**
* **data** _(string)_

**Returns**
* **mode** _(int)_
* **songId** _(int)_
* **chunkDuration** _(number)_
* **playtimeLeft** _(number)_
* **position** _(table)_ player position and GUID
* **trackCount** _(int)_
* **headerLength** _(number)_

## Musician.Song.UnpackChunkData
Unpack song chunk data
```lua
chunk = Musician.Song.UnpackChunkData(data)
```
**Arguments**
* **data** _(string)_

**Returns**
* **chunk** _(table)_

## Musician.Song.GetPlayingSongs
Return songs currently playing
```lua
playingSongCount = Musician.Song.GetPlayingSongs()
```

**Returns**
* **playingSongCount** _(int)_

## Musician.Song.GetPlayingSongCount
Return the number of songs currently playing
```lua
playingSongCount = Musician.Song.GetPlayingSongCount()
```

**Returns**
* **playingSongCount** _(int)_

## Musician.Song:ConvertToLive
Convert song to live mode.

For testing only
```lua
Musician.Song:ConvertToLive()
```

