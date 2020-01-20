
# Module  `Musician.Song`

Song class

## [Class Musician.Song](#Class_Musician_Song)

[Musician.Song.UnpackChunkData (str)](#Musician.Song.UnpackChunkData)

Unpack song chunk data

[Musician.Song.UnpackChunkHeader (str)](#Musician.Song.UnpackChunkHeader)

Unpack song chunk header

[Musician.Song:AppendChunk (chunk, mode, songId, chunkDuration, playtimeLeft, player)](#Musician.Song:AppendChunk)

Append chunk data to current song

[Musician.Song:Clone ()](#Musician.Song:Clone)

Clone song

[Musician.Song:ConvertToLive ()](#Musician.Song:ConvertToLive)

Convert song to live mode.

[Musician.Song:GetId ()](#Musician.Song:GetId)

Returns song ID

[Musician.Song:GetProgression ()](#Musician.Song:GetProgression)

Returns playing progression

[Musician.Song:Import (str, crop)](#Musician.Song:Import)

Import song from a base 64 string

[Musician.Song:ImportOnFrame (elapsed)](#Musician.Song:ImportOnFrame)

Advance the song importing process on frame

[Musician.Song:ImportStep (elapsed)](#Musician.Song:ImportStep)

Run a step of importing process

[Musician.Song:IsPlaying ()](#Musician.Song:IsPlaying)

Returns true if the song is playing or about to be played (preloading).

[Musician.Song:NoteOff (track, key, keepVisual)](#Musician.Song:NoteOff)

Stop a note of a track

[Musician.Song:NoteOn (track, noteIndex, noRetry)](#Musician.Song:NoteOn)

Play a note

[Musician.Song:OnUpdate (elapsed)](#Musician.Song:OnUpdate)

Main on frame update function

[Musician.Song:PackChunk (chunk)](#Musician.Song:PackChunk)

Pack a song chunk

[Musician.Song:Play (delay)](#Musician.Song:Play)

Play song

[Musician.Song:PlayOnFrame (elapsed)](#Musician.Song:PlayOnFrame)

Play notes accordingly to every frame.

[Musician.Song:Reset ()](#Musician.Song:Reset)

Reset song to initial position

[Musician.Song:Resume (eventSent)](#Musician.Song:Resume)

Resume a song playing

[Musician.Song:Seek (cursor)](#Musician.Song:Seek)

Seek to position

[Musician.Song:SetTrackMuted (track, isMuted)](#Musician.Song:SetTrackMuted)

Mute or unmute track

[Musician.Song:SetTrackSolo (track, isSolo)](#Musician.Song:SetTrackSolo)

Set/unset track solo

[Musician.Song:SongNotesOff ()](#Musician.Song:SongNotesOff)

Stop all notes of the song

[Musician.Song:Stop ()](#Musician.Song:Stop)

Stop song

[Musician.Song:StopOldestNote ()](#Musician.Song:StopOldestNote)

Stop the oldest note still playing

[Musician.Song:StopStreaming ()](#Musician.Song:StopStreaming)

Stop streaming song

[Musician.Song:Stream ()](#Musician.Song:Stream)

Stream song

[Musician.Song:StreamOnFrame (elapsed)](#Musician.Song:StreamOnFrame)

Stream a chunk of the song on frame

[Musician.Song:TrackIsMuted (track)](#Musician.Song:TrackIsMuted)

Returns true if the track is muted

[Musician.Song:TrackNotesOff (track, keepVisual)](#Musician.Song:TrackNotesOff)

Stop all notes of a track

  
  

## Class Musician.Song

Song class

**Musician.Song.UnpackChunkData (str)**

Unpack song chunk data

### Parameters:

-   str  (table)

### Returns:

(table)

**Musician.Song.UnpackChunkHeader (str)**

Unpack song chunk header

### Parameters:

-   str  (string)

### Returns:

(number), (number), (number), (number), (table), (number), (number) mode, song ID, chunk duration, playtimeLeft, player position and GUID, track count and cursor position

**Musician.Song:AppendChunk (chunk, mode, songId, chunkDuration, playtimeLeft, player)**

Append chunk data to current song

### Parameters:

-   chunk  (table)
-   mode  (number)
-   songId  (number)
-   chunkDuration  (number)
-   playtimeLeft  (number)
-   player  (string)

**Musician.Song:Clone ()**

Clone song

### Returns:

(Musician.Song)

**Musician.Song:ConvertToLive ()**

Convert song to live mode. For testing only

**Musician.Song:GetId ()**

Returns song ID

### Returns:

(number)

**Musician.Song:GetProgression ()**

Returns playing progression

### Returns:

(number)

**Musician.Song:Import (str, crop)**

Import song from a base 64 string

### Parameters:

-   str  (string)
-   crop  (boolean)

**Musician.Song:ImportOnFrame (elapsed)**

Advance the song importing process on frame

### Parameters:

-   elapsed  (number)

**Musician.Song:ImportStep (elapsed)**

Run a step of importing process

### Parameters:

-   elapsed  (number)

**Musician.Song:IsPlaying ()**

Returns true if the song is playing or about to be played (preloading).

### Returns:

(boolean)

**Musician.Song:NoteOff (track, key, keepVisual)**

Stop a note of a track

### Parameters:

-   track  (table) Reference to the track
-   key  (int) Note key
-   keepVisual  (boolean)

**Musician.Song:NoteOn (track, noteIndex, noRetry)**

Play a note

### Parameters:

-   track  (table) Reference to the track
-   noteIndex  (int) Note index
-   noRetry  (boolean) Do not attempt to recover dropped notes

**Musician.Song:OnUpdate (elapsed)**

Main on frame update function

### Parameters:

-   elapsed  (number)

**Musician.Song:PackChunk (chunk)**

Pack a song chunk

### Parameters:

-   chunk  (table)

### Returns:

(string)

**Musician.Song:Play (delay)**

Play song

### Parameters:

-   delay  (number) Delay in seconds to wait before playing the song

**Musician.Song:PlayOnFrame (elapsed)**

Play notes accordingly to every frame.

### Parameters:

-   elapsed  (number)

**Musician.Song:Reset ()**

Reset song to initial position

**Musician.Song:Resume (eventSent)**

Resume a song playing

### Parameters:

-   eventSent  (boolean)

**Musician.Song:Seek (cursor)**

Seek to position

### Parameters:

-   cursor  (number)

**Musician.Song:SetTrackMuted (track, isMuted)**

Mute or unmute track

### Parameters:

-   track  (object)
-   isMuted  (boolean)

**Musician.Song:SetTrackSolo (track, isSolo)**

Set/unset track solo

### Parameters:

-   track  (object)
-   isSolo  (boolean)

**Musician.Song:SongNotesOff ()**

Stop all notes of the song

**Musician.Song:Stop ()**

Stop song

**Musician.Song:StopOldestNote ()**

Stop the oldest note still playing

**Musician.Song:StopStreaming ()**

Stop streaming song

**Musician.Song:Stream ()**

Stream song

**Musician.Song:StreamOnFrame (elapsed)**

Stream a chunk of the song on frame

### Parameters:

-   elapsed  (number)

**Musician.Song:TrackIsMuted (track)**

Returns true if the track is muted

### Parameters:

-   track  (object)

### Returns:

(boolean)

**Musician.Song:TrackNotesOff (track, keepVisual)**

Stop all notes of a track

### Parameters:

-   track  (table) Reference to the track
-   keepVisual  (boolean)