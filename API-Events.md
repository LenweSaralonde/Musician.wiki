- [Musician.Events.Frame](#musicianeventsframe)
- [Musician.Events.RegistryReady](#musicianeventsregistryready)
- [Musician.Events.CommChannelUpdate](#musicianeventscommchannelupdate)
- [Musician.Events.CommSendAction](#musicianeventscommsendaction)
- [Musician.Events.CommSendActionComplete](#musicianeventscommsendactioncomplete)
- [Musician.Events.CommChatMessagingLockdown](#musicianeventscommchatmessaginglockdown)
- [Musician.Events.SongPlay](#musicianeventssongplay)
- [Musician.Events.SongStop](#musicianeventssongstop)
- [Musician.Events.GlobalMute](#musicianeventsglobalmute)
- [Musician.Events.SongChunk](#musicianeventssongchunk)
- [Musician.Events.StreamStart](#musicianeventsstreamstart)
- [Musician.Events.StreamStop](#musicianeventsstreamstop)
- [Musician.Events.SongCursor](#musicianeventssongcursor)
- [Musician.Events.SongInstrumentChange](#musicianeventssonginstrumentchange)
- [Musician.Events.SongTransposeChange](#musicianeventssongtransposechange)
- [Musician.Events.SongMutedChange](#musicianeventssongmutedchange)
- [Musician.Events.SongSoloChange](#musicianeventssongsolochange)
- [Musician.Events.SongAudibleChange](#musicianeventssongaudiblechange)
- [Musician.Events.SongAccentChange](#musicianeventssongaccentchange)
- [Musician.Events.SongCropFromChange](#musicianeventssongcropfromchange)
- [Musician.Events.SongCropToChange](#musicianeventssongcroptochange)
- [Musician.Events.NoteOn](#musicianeventsnoteon)
- [Musician.Events.NoteOff](#musicianeventsnoteoff)
- [Musician.Events.VisualNoteOn](#musicianeventsvisualnoteon)
- [Musician.Events.VisualNoteOff](#musicianeventsvisualnoteoff)
- [Musician.Events.LiveNoteOn](#musicianeventslivenoteon)
- [Musician.Events.LiveNoteOff](#musicianeventslivenoteoff)
- [Musician.Events.LiveModeChange](#musicianeventslivemodechange)
- [Musician.Events.NoteDropped](#musicianeventsnotedropped)
- [Musician.Events.PreloadingProgress](#musicianeventspreloadingprogress)
- [Musician.Events.PreloadingComplete](#musicianeventspreloadingcomplete)
- [Musician.Events.QuickPreloadingComplete](#musicianeventsquickpreloadingcomplete)
- [Musician.Events.SongImportStart](#musicianeventssongimportstart)
- [Musician.Events.SongImportProgress](#musicianeventssongimportprogress)
- [Musician.Events.SongImportComplete](#musicianeventssongimportcomplete)
- [Musician.Events.SongImportSuccessful](#musicianeventssongimportsuccessful)
- [Musician.Events.SongImportFailed](#musicianeventssongimportfailed)
- [Musician.Events.SongExportStart](#musicianeventssongexportstart)
- [Musician.Events.SongExportProgress](#musicianeventssongexportprogress)
- [Musician.Events.SongExportComplete](#musicianeventssongexportcomplete)
- [Musician.Events.SourceSongLoaded](#musicianeventssourcesongloaded)
- [Musician.Events.PromoEmote](#musicianeventspromoemote)
- [Musician.Events.Bandwidth](#musicianeventsbandwidth)
- [Musician.Events.BandPlay](#musicianeventsbandplay)
- [Musician.Events.BandStop](#musicianeventsbandstop)
- [Musician.Events.BandPlayReady](#musicianeventsbandplayready)
- [Musician.Events.BandReadyPlayersUpdated](#musicianeventsbandreadyplayersupdated)
- [Musician.Events.LiveBandSync](#musicianeventslivebandsync)
- [Musician.Events.SongReceiveStart](#musicianeventssongreceivestart)
- [Musician.Events.SongReceiveProgress](#musicianeventssongreceiveprogress)
- [Musician.Events.SongReceiveComplete](#musicianeventssongreceivecomplete)
- [Musician.Events.SongReceiveCanceled](#musicianeventssongreceivecanceled)
- [Musician.Events.SongReceiveSuccessful](#musicianeventssongreceivesuccessful)
- [Musician.Events.SongReceiveFailed](#musicianeventssongreceivefailed)
- [Musician.Events.SongLink](#musicianeventssonglink)

# Musician.Events.Frame
Fired at every screen refresh. OnUpdate functions can be attached to this event without needing to create a new frame.

**Arguments**
* **elapsed** _(number)_ Time in seconds since last frame
# Musician.Events.RegistryReady
Fired when the player registry is ready to use.
# Musician.Events.CommChannelUpdate
Fired when the status of the communication channel has changed

**Arguments**
* **isConnected** _(boolean)_ True when connected to the channel
# Musician.Events.CommSendAction
Fired when a communication action has been initiated

**Arguments**
* **action** _(string)_ Action name, from Musician.Comm.action
# Musician.Events.CommSendActionComplete
Fired when a communication action has been completed

**Arguments**
* **action** _(string)_ Action name, from Musician.Comm.action
# Musician.Events.CommChatMessagingLockdown
Fired when entering or leaving chat messaging lockdown

**Arguments**
* **inLockdown** _(boolean)_
# Musician.Events.SongPlay
Fired when a song starts playing

**Arguments**
* **song** _(Musician.Song)_
# Musician.Events.SongStop
Fired when a song stops playing

**Arguments**
* **song** _(Musician.Song)_
# Musician.Events.GlobalMute
Fired when the global mute state has changed

**Arguments**
* **isMuted** _(boolean)_
# Musician.Events.SongChunk
Fired when a song chunk has been received

**Arguments**
* **sender** _(string)_ Player name
* **mode** _(number)_ Song mode (Musician.Song.MODE_DURATION or Musician.Song.MODE_LIVE)
* **songId** _(number)_
* **chunkDuration** _(number)_ in seconds
* **playtimeLeft** _(number)_ in seconds
* **posY** _(number)_ Player world position Y
* **posX** _(number)_ Player world position X
* **posZ** _(number)_ Player world position Z
* **instanceID** _(number)_ Player instance ID
* **guid** _(string)_ Player GUID
# Musician.Events.StreamStart
Fired when a song starts streaming

**Arguments**
* **song** _(Musician.Song)_
# Musician.Events.StreamStop
Fired when a song stops streaming

**Arguments**
* **song** _(Musician.Song)_
# Musician.Events.SongCursor
Fired when the song cursor position has changed

**Arguments**
* **song** _(Musician.Song)_
# Musician.Events.SongInstrumentChange
Fired when the instrument of a song track has changed

**Arguments**
* **song** _(Musician.Song)_
* **track** _(table)_ Track object of the song
* **midiId** _(number)_ MIDI id of the instrument
# Musician.Events.SongTransposeChange
Fired when the transposition of a song track has changed

**Arguments**
* **song** _(Musician.Song)_
* **track** _(table)_ Track object of the song
* **semitones** _(number)_ Transposition level, in semitones
# Musician.Events.SongMutedChange
Fired when the muted flag of a song track has changed

**Arguments**
* **song** _(Musician.Song)_
* **track** _(table)_ Track object of the song
* **isMuted** _(boolean)_ Muted flag
# Musician.Events.SongSoloChange
Fired when the solo flag of a song track has changed

**Arguments**
* **song** _(Musician.Song)_
* **track** _(table)_ Track object of the song
* **isSolo** _(boolean)_ Solo flag
# Musician.Events.SongAudibleChange
Fired when the audible flag of a song track has changed

**Arguments**
* **song** _(Musician.Song)_
* **track** _(table)_ Track object of the song
* **isAudible** _(boolean)_ Audible flag
# Musician.Events.SongAccentChange
Fired when the accent flag of a song track has changed

**Arguments**
* **song** _(Musician.Song)_
* **track** _(table)_ Track object of the song
* **isAccent** _(boolean)_ Accent flag
# Musician.Events.SongCropFromChange
Fired when the song crop from point has changed

**Arguments**
* **song** _(Musician.Song)_
* **cropFrom** _(number)_ Crop from point
# Musician.Events.SongCropToChange
Fired when the song crop to point has changed

**Arguments**
* **song** _(Musician.Song)_
* **cropTo** _(number)_ Crop to point
# Musician.Events.NoteOn
Fired when a song note starts playing and is audible

**Arguments**
* **song** _(Musician.Song)_
* **track** _(table)_ Track object of the song
* **key** _(number)_ MIDI key of the note
# Musician.Events.NoteOff
Fired when a song note stops playing

**Arguments**
* **song** _(Musician.Song)_
* **track** _(table)_ Track object of the song
* **key** _(number)_ MIDI key of the note
# Musician.Events.VisualNoteOn
Fired when a song note starts playing, even when it's not audible (track muted, note dropped due to low polyphony etc.)

Used for visual feedback

**Arguments**
* **song** _(Musician.Song)_
* **track** _(table)_ Track object of the song
* **key** _(number)_ MIDI key of the note
* **play** _(boolean)_ true when the note is audible
# Musician.Events.VisualNoteOff
Fired when a song note stops playing, even when it was not audible (track muted, note dropped due to low polyphony etc.)

Used for visual feedback

**Arguments**
* **song** _(Musician.Song)_
* **track** _(table)_ Track object of the song
* **key** _(number)_ MIDI key of the note
# Musician.Events.LiveNoteOn
Fired when a live note on event is being sent in live mode

**Arguments**
* **key** _(number)_ MIDI key of the note
* **layer** _(number)_ Keyboard layer from Musician.KEYBOARD_LAYER
* **instrumentData** _(table)_ Instrument data from Musician.INSTRUMENTS
* **isChordNote** _(boolean)_ true when note is a power chord
* **source** _(table)_ UI component triggering the note
# Musician.Events.LiveNoteOff
Fired when a live note off event is being sent in live mode

**Arguments**
* **key** _(number)_ MIDI key of the note
* **layer** _(number)_ Keyboard layer from Musician.KEYBOARD_LAYER
* **isChordNote** _(boolean)_ true when note is a power chord
* **source** _(table)_ UI component triggering the note
# Musician.Events.LiveModeChange
Fired when the live mode state is changed, by user's action or any other event that affects the live mode.
# Musician.Events.NoteDropped
Fired when one or more note have been dropped due to a lack of polyphony during one frame while playing

**Arguments**
* **song** _(Musician.Song)_
* **totalDrops** _(number)_ Total dropped notes since the song has been created
* **drops** _(number)_ Number of notes dropped during the same frame
# Musician.Events.PreloadingProgress
Fired when the preloading process is making progress

**Arguments**
* **progress** _(number)_ Progression between 0 and 1
# Musician.Events.PreloadingComplete
Fired when the preloading process is complete and all samples are now in disk cache
# Musician.Events.QuickPreloadingComplete
Fired when the quick preloading process is complete and the loading screen has been dismissed
# Musician.Events.SongImportStart
Fired when the song importing process is starting

**Arguments**
* **song** _(Musician.Song)_
# Musician.Events.SongImportProgress
Fired when the song importing process is making progress

**Arguments**
* **song** _(Musician.Song)_
* **progress** _(number)_ Progression between 0 and 1
# Musician.Events.SongImportComplete
Fired when the song importing process is complete, regardless if it failed or not

**Arguments**
* **song** _(Musician.Song)_
# Musician.Events.SongImportSuccessful
Fired when the song importing process is complete successfully

**Arguments**
* **song** _(Musician.Song)_
# Musician.Events.SongImportFailed
Fired when the song importing process failed

**Arguments**
* **song** _(Musician.Song)_
# Musician.Events.SongExportStart
Fired when the song exporting process is starting

**Arguments**
* **song** _(Musician.Song)_
# Musician.Events.SongExportProgress
Fired when the song exporting process is making progress

**Arguments**
* **song** _(Musician.Song)_
* **progress** _(number)_ Progression between 0 and 1
# Musician.Events.SongExportComplete
Fired when the song exporting process is complete, regardless if it failed or not

**Arguments**
* **song** _(Musician.Song)_
# Musician.Events.SourceSongLoaded
Fired when the source song Musician.sourceSong has been successfully loaded

**Arguments**
* **song** _(Musician.Song)_
# Musician.Events.PromoEmote
Fired when a "promo" emote has been received and filtered in the chat

**Arguments**
* **isPromoEmoteSuccessful** _(boolean)_ true if the music can be heard
* **msg** _(string)_
* **fullPlayerName** _(string)_
* **...** _(string)_ Other arguments provided by ChatFrameUtil.AddMessageEventFilter() (languageName, channelName...)
# Musician.Events.Bandwidth
Fired when bandwidth limit indicator has changed while streaming a song

**Arguments**
* **bandwidth** _(number)_ Equals to 0 when < Musician.BANDWIDTH_LIMIT_MIN and > 1 when exceeding Musician.BANDWIDTH_LIMIT_MAX
# Musician.Events.BandPlay
Fired when a player of the party or raid starts playing a song as a band

**Arguments**
* **sender** _(string)_ Player name
* **songCrc32** _(number)_ The song CRC32 that will play
# Musician.Events.BandStop
Fired when a player of the party or raid stops playing a song as a band

**Arguments**
* **sender** _(string)_ Player name
* **songCrc32** _(number)_ The song CRC32 that will be stopped
# Musician.Events.BandPlayReady
Fired when a player of the party or raid is ready (or no longer ready) for band play

**Arguments**
* **player** _(string)_ Player name
* **songCrc32** _(number)_ The song CRC32 the player has loaded
* **isReady** _(boolean)_ Player is ready when true
* **eventPrefix** _(string)_ Message prefix from Musician.Comm.event
# Musician.Events.BandReadyPlayersUpdated
Fired every time the list of players ready for band play should be updated
# Musician.Events.LiveBandSync
Fired when a player of the party or raid is synchronized (or no longer synchronized) for band play in live mode

**Arguments**
* **player** _(string)_ Player name
* **isSynced** _(boolean)_
# Musician.Events.SongReceiveStart
Fired when the song reception process is starting

**Arguments**
* **sender** _(string)_
* **context** _(table)_ Reference to the module that initiated the song request. _(optional)_
# Musician.Events.SongReceiveProgress
Fired when the song reception process is making progress

**Arguments**
* **sender** _(string)_
* **progress** _(number)_ Progression between 0 and 1
* **context** _(table)_ Reference to the module that initiated the song request. _(optional)_
# Musician.Events.SongReceiveComplete
Fired when the song reception process is complete, regardless if it failed or not

**Arguments**
* **sender** _(string)_
* **context** _(table)_ Reference to the module that initiated the song request. _(optional)_
# Musician.Events.SongReceiveCanceled
Fired when the song reception process has been canceled

**Arguments**
* **sender** _(string)_
* **context** _(table)_ Reference to the module that initiated the song request. _(optional)_
# Musician.Events.SongReceiveSuccessful
Fired when the song reception process is complete successfully

**Arguments**
* **sender** _(string)_
* **songData** _(string)_
* **song** _(Musician.Song)_ _(optional)_
* **context** _(table)_ Reference to the module that initiated the song request. _(optional)_
# Musician.Events.SongReceiveFailed
Fired when the song reception process failed

**Arguments**
* **sender** _(string)_
* **reason** _(string)_
* **title** _(string)_
* **context** _(table)_ Reference to the module that initiated the song request. _(optional)_
# Musician.Events.SongLink
Fired when the user clicks on a song link

**Arguments**
* **title** _(string)_
* **playerName** _(string)_
