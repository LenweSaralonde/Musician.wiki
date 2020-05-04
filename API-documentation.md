- [Functions](#functions)
  * [Main](#main)
    + [Musician.ImportSource](#musicianimportsource)
    + [Musician.MutePlayer](#musicianmuteplayer)
    + [Musician.PlayerIsMuted](#musicianplayerismuted)
  * [Sampler](#sampler)
    + [Musician.Sampler.Init](#musiciansamplerinit)
    + [Musician.Sampler.NoteName](#musiciansamplernotename)
    + [Musician.Sampler.NoteKey](#musiciansamplernotekey)
    + [Musician.Sampler.GetInstrumentName](#musiciansamplergetinstrumentname)
    + [Musician.Sampler.GetInstrumentData](#musiciansamplergetinstrumentdata)
    + [Musician.Sampler.GetSoundFile](#musiciansamplergetsoundfile)
    + [Musician.Sampler.PlayNote](#musiciansamplerplaynote)
    + [Musician.Sampler.StopNote](#musiciansamplerstopnote)
    + [Musician.Sampler.StopOldestNote](#musiciansamplerstopoldestnote)
    + [Musician.Sampler.GetNoteData](#musiciansamplergetnotedata)
    + [Musician.Sampler.GetSampleId](#musiciansamplergetsampleid)
    + [Musician.Sampler.PlaySoundFile](#musiciansamplerplaysoundfile)
    + [Musician.Sampler.SetMuted](#musiciansamplersetmuted)
    + [Musician.Sampler.GetMuted](#musiciansamplergetmuted)
  * [Communication](#communication)
    + [Musician.Comm.CanBroadcast](#musiciancommcanbroadcast)
    + [Musician.Comm.CanPlay](#musiciancommcanplay)
    + [Musician.Comm.PlaySong](#musiciancommplaysong)
    + [Musician.Comm.StopSong](#musiciancommstopsong)
    + [Musician.Comm.TogglePlaySong](#musiciancommtoggleplaysong)
    + [Musician.Comm.GetCurrentSongCrc32](#musiciancommgetcurrentsongcrc32)
    + [Musician.Comm.SetBandPlayReady](#musiciancommsetbandplayready)
    + [Musician.Comm.QueryBandReady](#musiciancommquerybandready)
    + [Musician.Comm.IsBandPlayReady](#musiciancommisbandplayready)
    + [Musician.Comm.PlaySongBand](#musiciancommplaysongband)
    + [Musician.Comm.StopSongBand](#musiciancommstopsongband)
  * [Registry](#registry)
    + [Musician.Registry.PlayerIsInLoadingRange](#musicianregistryplayerisinloadingrange)
    + [Musician.Registry.PlayerIsInRange](#musicianregistryplayerisinrange)
    + [Musician.Registry.GetPlayerGUID](#musicianregistrygetplayerguid)
    + [Musician.Registry.SendHello](#musicianregistrysendhello)
    + [Musician.Registry.PlayerIsRegistered](#musicianregistryplayerisregistered)
    + [Musician.Registry.PlayerIsRegisteredWithVersion](#musicianregistryplayerisregisteredwithversion)
  * [Live](#live)
    + [Musician.Live.Enable](#musicianliveenable)
    + [Musician.Live.IsEnabled](#musicianliveisenabled)
    + [Musician.Live.IsPlayingLive](#musicianliveisplayinglive)
    + [Musician.Live.CanStream](#musicianlivecanstream)
    + [Musician.Live.NoteOn](#musicianlivenoteon)
    + [Musician.Live.NoteOff](#musicianlivenoteoff)
    + [Musician.Live.AllNotesOff](#musicianliveallnotesoff)
    + [Musician.Live.InsertNote](#musicianliveinsertnote)
    + [Musician.Live.IsBandSyncMode](#musicianliveisbandsyncmode)
    + [Musician.Live.SetBandSyncMode](#musicianlivesetbandsyncmode)
    + [Musician.Live.ToggleBandSyncMode](#musicianlivetogglebandsyncmode)
    + [Musician.Live.IsPlayerSynced](#musicianliveisplayersynced)
    + [Musician.Live.BandNote](#musicianlivebandnote)
  * [Utility functions](#utility-functions)
    + [Musician.Utils.Print](#musicianutilsprint)
    + [Musician.Utils.Debug](#musicianutilsdebug)
    + [Musician.Utils.PrintError](#musicianutilsprinterror)
    + [Musician.Utils.Error](#musicianutilserror)
    + [Musician.Utils.Popup](#musicianutilspopup)
    + [Musician.Utils.Highlight](#musicianutilshighlight)
    + [Musician.Utils.GetColorCode](#musicianutilsgetcolorcode)
    + [Musician.Utils.FormatText](#musicianutilsformattext)
    + [Musician.Utils.GetLink](#musicianutilsgetlink)
    + [Musician.Utils.GetPlayerLink](#musicianutilsgetplayerlink)
    + [Musician.Utils.FormatPlayerName](#musicianutilsformatplayername)
    + [Musician.Utils.GetChatIcon](#musicianutilsgetchaticon)
    + [Musician.Utils.DisplayEmote](#musicianutilsdisplayemote)
    + [Musician.Utils.RemoveChatMessage](#musicianutilsremovechatmessage)
    + [Musician.Utils.ReadBytes](#musicianutilsreadbytes)
    + [Musician.Utils.PackNumber](#musicianutilspacknumber)
    + [Musician.Utils.UnpackNumber](#musicianutilsunpacknumber)
    + [Musician.Utils.Base64Decode](#musicianutilsbase64decode)
    + [Musician.Utils.PackTime](#musicianutilspacktime)
    + [Musician.Utils.UnpackTime](#musicianutilsunpacktime)
    + [Musician.Utils.PackPlayerGuid](#musicianutilspackplayerguid)
    + [Musician.Utils.UnpackPlayerGuid](#musicianutilsunpackplayerguid)
    + [Musician.Utils.PackPlayerPosition](#musicianutilspackplayerposition)
    + [Musician.Utils.UnpackPlayerPosition](#musicianutilsunpackplayerposition)
    + [Musician.Utils.FromHex](#musicianutilsfromhex)
    + [Musician.Utils.ToHex](#musicianutilstohex)
    + [Musician.Utils.SongIsPlaying](#musicianutilssongisplaying)
    + [Musician.Utils.MuteGameMusic](#musicianutilsmutegamemusic)
    + [Musician.Utils.GetNormalizedRealmName](#musicianutilsgetnormalizedrealmname)
    + [Musician.Utils.GetRealmLocale](#musicianutilsgetrealmlocale)
    + [Musician.Utils.NormalizePlayerName](#musicianutilsnormalizeplayername)
    + [Musician.Utils.SimplePlayerName](#musicianutilssimpleplayername)
    + [Musician.Utils.PlayerRealm](#musicianutilsplayerrealm)
    + [Musician.Utils.PlayerIsInGroup](#musicianutilsplayerisingroup)
    + [Musician.Utils.PlayerIsMyself](#musicianutilsplayerismyself)
    + [Musician.Utils.PlayerIsOnSameRealm](#musicianutilsplayerisonsamerealm)
    + [Musician.Utils.PlayerGuidIsVisible](#musicianutilsplayerguidisvisible)
    + [Musician.Utils.GetPromoEmote](#musicianutilsgetpromoemote)
    + [Musician.Utils.HasPromoEmote](#musicianutilshaspromoemote)
    + [Musician.Utils.ResetFullPromoEmoteCooldown](#musicianutilsresetfullpromoemotecooldown)
    + [Musician.Utils.OverrideNextFullPromoEmote](#musicianutilsoverridenextfullpromoemote)
    + [Musician.Utils.SendPromoEmote](#musicianutilssendpromoemote)
    + [Musician.Utils.GetVersionText](#musicianutilsgetversiontext)
    + [Musician.Utils.VersionCompare](#musicianutilsversioncompare)
    + [Musician.Utils.PaddingZeros](#musicianutilspaddingzeros)
    + [Musician.Utils.FormatTime](#musicianutilsformattime)
    + [Musician.Utils.ParseTime](#musicianutilsparsetime)
    + [Musician.Utils.DeepCopy](#musicianutilsdeepcopy)
    + [Musician.Utils.DeepMerge](#musicianutilsdeepmerge)
    + [Musician.Utils.FlipTable](#musicianutilsfliptable)
    + [Musician.Utils.GetOs](#musicianutilsgetos)
    + [Musician.Utils.EasyMenu](#musicianutilseasymenu)
    + [Musician.Utils.EasyMenu_Initialize](#musicianutilseasymenu-initialize)
    + [Musician.Utils.SetFontStringTextFixedSize](#musicianutilssetfontstringtextfixedsize)
- [Classes](#classes)
  * [Musician.Song](#musiciansong)
    + [Fields](#fields)
    + [Musician.Song.create](#musiciansongcreate)
    + [Musician.Song:OnUpdate](#musiciansongonupdate)
    + [Musician.Song:GetId](#musiciansonggetid)
    + [Musician.Song:Import](#musiciansongimport)
    + [Musician.Song:Play](#musiciansongplay)
    + [Musician.Song:Reset](#musiciansongreset)
    + [Musician.Song:Seek](#musiciansongseek)
    + [Musician.Song:Resume](#musiciansongresume)
    + [Musician.Song:Stop](#musiciansongstop)
    + [Musician.Song:IsPlaying](#musiciansongisplaying)
    + [Musician.Song:GetProgression](#musiciansonggetprogression)
    + [Musician.Song:Stream](#musiciansongstream)
    + [Musician.Song:StopStreaming](#musiciansongstopstreaming)
    + [Musician.Song:Clone](#musiciansongclone)
    + [Musician.Song:SetTrackMuted](#musiciansongsettrackmuted)
    + [Musician.Song:TrackIsMuted](#musiciansongtrackismuted)
    + [Musician.Song:SetTrackSolo](#musiciansongsettracksolo)
  * [Musician.VolumeMeter](#musicianvolumemeter)
    + [Fields](#fields-1)
    + [Musician.VolumeMeter.create](#musicianvolumemetercreate)
    + [Musician.VolumeMeter:Reset](#musicianvolumemeterreset)
    + [Musician.VolumeMeter:NoteOn](#musicianvolumemeternoteon)
    + [Musician.VolumeMeter:NoteOff](#musicianvolumemeternoteoff)
    + [Musician.VolumeMeter:GetLevel](#musicianvolumemetergetlevel)
    + [Musician.VolumeMeter:AddElapsed](#musicianvolumemeteraddelapsed)
- [Events](#events)
  * [Musician.Events.Frame](#musicianeventsframe)
  * [Musician.Events.RegistryReady](#musicianeventsregistryready)
  * [Musician.Events.CommChannelUpdate](#musicianeventscommchannelupdate)
  * [Musician.Events.CommSendAction](#musicianeventscommsendaction)
  * [Musician.Events.CommSendActionComplete](#musicianeventscommsendactioncomplete)
  * [Musician.Events.SongPlay](#musicianeventssongplay)
  * [Musician.Events.SongStop](#musicianeventssongstop)
  * [Musician.Events.SongChunk](#musicianeventssongchunk)
  * [Musician.Events.StreamStart](#musicianeventsstreamstart)
  * [Musician.Events.StreamStop](#musicianeventsstreamstop)
  * [Musician.Events.SongCursor](#musicianeventssongcursor)
  * [Musician.Events.SongInstrumentChange](#musicianeventssonginstrumentchange)
  * [Musician.Events.NoteOn](#musicianeventsnoteon)
  * [Musician.Events.NoteOff](#musicianeventsnoteoff)
  * [Musician.Events.VisualNoteOn](#musicianeventsvisualnoteon)
  * [Musician.Events.VisualNoteOff](#musicianeventsvisualnoteoff)
  * [Musician.Events.LiveNoteOn](#musicianeventslivenoteon)
  * [Musician.Events.LiveNoteOff](#musicianeventslivenoteoff)
  * [Musician.Events.NoteDropped](#musicianeventsnotedropped)
  * [Musician.Events.PreloadingProgress](#musicianeventspreloadingprogress)
  * [Musician.Events.PreloadingComplete](#musicianeventspreloadingcomplete)
  * [Musician.Events.SongImportStart](#musicianeventssongimportstart)
  * [Musician.Events.SongImportProgress](#musicianeventssongimportprogress)
  * [Musician.Events.SongImportComplete](#musicianeventssongimportcomplete)
  * [Musician.Events.SongImportSucessful](#musicianeventssongimportsucessful)
  * [Musician.Events.SongImportFailed](#musicianeventssongimportfailed)
  * [Musician.Events.SourceSongLoaded](#musicianeventssourcesongloaded)
  * [Musician.Events.PromoEmote](#musicianeventspromoemote)
  * [Musician.Events.Bandwidth](#musicianeventsbandwidth)
  * [Musician.Events.BandPlay](#musicianeventsbandplay)
  * [Musician.Events.BandStop](#musicianeventsbandstop)
  * [Musician.Events.BandPlayReady](#musicianeventsbandplayready)
  * [Musician.Events.BandReadyPlayersUpdated](#musicianeventsbandreadyplayersupdated)
  * [Musician.Events.LiveBandSync](#musicianeventslivebandsync)

## Functions
### Main
#### Musician.ImportSource
Import song from encoded string. Triggers SongImport* events
```lua
Musician.ImportSource(str)
```
**Arguments**
* **str** _(string)_

#### Musician.MutePlayer
Mute or unmute a player
```lua
Musician.MutePlayer(playerName, isMuted)
```
**Arguments**
* **playerName** _(string)_
* **isMuted** _(boolean)_

#### Musician.PlayerIsMuted
Return true if the player is muted
```lua
isMuted = Musician.PlayerIsMuted(playerName)
```
**Arguments**
* **playerName** _(string)_

**Returns**
* **isMuted** _(boolean)_

### Sampler
Sampler engine

#### Musician.Sampler.Init
Init sampler engine
```lua
Musician.Sampler.Init()
```

#### Musician.Sampler.NoteName
Return the note name corresponding its MIDI key
```lua
name = Musician.Sampler.NoteName(key)
```

**Arguments**
* **key** _(int)_ MIDI key index

**Returns**
* **name** _(string)_ from Musician.NOTE_NAMES

#### Musician.Sampler.NoteKey
Return the MIDI key of the note name
```lua
key = Musician.Sampler.NoteKey(noteName)
```

**Arguments**
* **noteName** _(string)_ from Musician.NOTE_NAMES

**Returns**
* **key** _(int)_

#### Musician.Sampler.GetInstrumentName
Return instrument name from its MIDI ID and key number
```lua
instrumentName = Musician.Sampler.GetInstrumentName(instrument, key)
```

**Arguments**
* **instrument** _(int)_
* **key** _(int)_

**Returns**
* **instrumentName** _(string)_ used as key in Musician.INSTRUMENTS

#### Musician.Sampler.GetInstrumentData
Return instrument data for given MIDI key number
```lua
instrumentData = Musician.Sampler.GetInstrumentData(instrumentName, key)
```

**Arguments**
* **instrumentName** _(string)_
* **key** _(int)_ MIDI key number

**Returns**
* **instrumentData** _(table)_ from Musician.INSTRUMENTS

#### Musician.Sampler.GetSoundFile
Get the path to a sound file for an instrument and a key.

Also returns the instrument data from Musician.INSTRUMENTS

and all other suitable sound file paths for randomization.
```lua
filePath, instrumentData, soundFiles = Musician.Sampler.GetSoundFile(instrument, key)
```

**Arguments**
* **instrument** _(int|string|table)_ MIDI instrument index, instrument name or instrument data
* **key** _(int)_ MIDI key

**Returns**
* **filePath** _(string)_ file path to be played
* **instrumentData** _(table)_ from Musician.INSTRUMENTS
* **soundFiles** _(table)_ all suitable file paths for this instrument and note

#### Musician.Sampler.PlayNote
Start playing a note
```lua
noteHandle = Musician.Sampler.PlayNote(instrument, key, onPlay, onStop)
```

**Arguments**
* **instrument** _(int|string|table)_ MIDI instrument index, instrument name or instrument data
* **key** _(int)_ Note MIDI key
* **onPlay** _(function)_ Called when the note audio starts playing. Args: noteHandle (int) _(optional)_
* **onStop** _(function)_ Called when the note audio is stopped. Args: noteHandle (int), decay (number) _(optional)_

**Returns**
* **noteHandle** _(int)_

#### Musician.Sampler.StopNote
Stop playing note
```lua
Musician.Sampler.StopNote(handle, decay)
```

**Arguments**
* **handle** _(int)_ The note handle returned by PlayNote()
* **decay** _(number)_ Override instrument decay _(optional)_

#### Musician.Sampler.StopOldestNote
Stop playing the oldest note to release a polyphony slot
```lua
Musician.Sampler.StopOldestNote()
```

#### Musician.Sampler.GetNoteData
Return note data
```lua
noteOnData = Musician.Sampler.GetNoteData(handle)
```

**Arguments**
* **handle** _(int)_ The note handle returned by PlayNote()

**Returns**
* **noteOnData** _(table)_ Empty table if not valid

#### Musician.Sampler.GetSampleId
Return sample ID for note and instrument data
```lua
sampleId = Musician.Sampler.GetSampleId(instrumentData, key)
```

**Arguments**
* **instrumentData** _(table)_ as returned by Musician.Sampler.GetInstrumentData()
* **key** _(int)_ MIDI key number

**Returns**
* **sampleId** _(string)_

#### Musician.Sampler.PlaySoundFile
Safely play a sound file, even if the sound file does not exist.
```lua
willPlay, soundHandle = Musician.Sampler.PlaySoundFile(soundFile, channel)
```

**Arguments**
* **soundFile** _(string)_
* **channel** _(string)_

**Returns**
* **willPlay** _(boolean)_
* **soundHandle** _(int)_

#### Musician.Sampler.SetMuted
Set global mute state
```lua
Musician.Sampler.SetMuted(isMuted)
```

**Arguments**
* **isMuted** _(boolean)_

#### Musician.Sampler.GetMuted
Return global mute state
```lua
isMuted = Musician.Sampler.GetMuted()
```

**Returns**
* **isMuted** _(boolean)_

### Communication
#### Musician.Comm.CanBroadcast
Return true if the player can broadcast via the channel or the group chat
```lua
canBroadcast = Musician.Comm.CanBroadcast()
```

**Returns**
* **canBroadcast** _(boolean)_

#### Musician.Comm.CanPlay
Return true if the player can play music
```lua
canPlay = Musician.Comm.CanPlay()
```

**Returns**
* **canPlay** _(boolean)_

#### Musician.Comm.PlaySong
Play song
```lua
success = Musician.Comm.PlaySong()
```

**Returns**
* **success** _(boolean)_

#### Musician.Comm.StopSong
Stop song
```lua
success = Musician.Comm.StopSong()
```

**Returns**
* **success** _(boolean)_

#### Musician.Comm.TogglePlaySong
Toggle play song
```lua
Musician.Comm.TogglePlaySong()
```

#### Musician.Comm.GetCurrentSongCrc32
Return current song CRC32
```lua
songCrc32 = Musician.Comm.GetCurrentSongCrc32()
```

**Returns**
* **songCrc32** _(number)_

#### Musician.Comm.SetBandPlayReady
Set band play ready
```lua
success = Musician.Comm.SetBandPlayReady(isReady)
```

**Arguments**
* **isReady** _(boolean)_

**Returns**
* **success** _(boolean)_

#### Musician.Comm.QueryBandReady
QueryBandReady
```lua
Musician.Comm.QueryBandReady()
```

#### Musician.Comm.IsBandPlayReady
Indicates if the player is ready for band play
```lua
isBandPlayReady = Musician.Comm.IsBandPlayReady()
```

**Returns**
* **isBandPlayReady** _(boolean)_

#### Musician.Comm.PlaySongBand
Play song as a band
```lua
success = Musician.Comm.PlaySongBand()
```

**Returns**
* **success** _(boolean)_

#### Musician.Comm.StopSongBand
Stop song as a band
```lua
success = Musician.Comm.StopSongBand()
```

**Returns**
* **success** _(boolean)_

### Registry
#### Musician.Registry.PlayerIsInLoadingRange
Return true if the player is in loading range
```lua
isInLoadingRange = Musician.Registry.PlayerIsInLoadingRange(player)
```

**Arguments**
* **player** _(string)_

**Returns**
* **isInLoadingRange** _(boolean)_

#### Musician.Registry.PlayerIsInRange
Return true if the player is in listening range
```lua
isInRange = Musician.Registry.PlayerIsInRange(player)
```

**Arguments**
* **player** _(string)_

**Returns**
* **isInRange** _(boolean)_

#### Musician.Registry.GetPlayerGUID
Return player GUID
```lua
guid = Musician.Registry.GetPlayerGUID(player)
```

**Arguments**
* **player** _(string)_

**Returns**
* **guid** _(string)_

#### Musician.Registry.SendHello
Send a Hello to the channel
```lua
Musician.Registry.SendHello()
```

#### Musician.Registry.PlayerIsRegistered
Return true if this player has Musician
```lua
isRegistered = Musician.Registry.PlayerIsRegistered(player)
```

**Arguments**
* **player** _(string)_

**Returns**
* **isRegistered** _(boolean)_

#### Musician.Registry.PlayerIsRegisteredWithVersion
Return true if this player has Musician with version number
```lua
isRegisteredWithVersion = Musician.Registry.PlayerIsRegisteredWithVersion(player)
```

**Arguments**
* **player** _(string)_

**Returns**
* **isRegisteredWithVersion** _(boolean)_

### Live
#### Musician.Live.Enable
Enable or disable live mode
```lua
Musician.Live.Enable(enabled)
```

**Arguments**
* **enabled** _(boolean)_

#### Musician.Live.IsEnabled
Indicate whenever the live mode is enabled stream
```lua
isLiveEnabled = Musician.Live.IsEnabled()
```

**Returns**
* **isLiveEnabled** _(boolean)_

#### Musician.Live.IsPlayingLive
Indicate whenever the player is playing live, regardless if in solo or live mode
```lua
isPlayingLive = Musician.Live.IsPlayingLive()
```

**Returns**
* **isPlayingLive** _(boolean)_

#### Musician.Live.CanStream
Indicate whenever the live mode can stream
```lua
canStream = Musician.Live.CanStream()
```

**Returns**
* **canStream** _(boolean)_

#### Musician.Live.NoteOn
Send note on
```lua
Musician.Live.NoteOn(key, layer, instrument, isChordNote)
```

**Arguments**
* **key** _(int)_ MIDI key index
* **layer** _(int)_
* **instrument** _(int)_
* **isChordNote** _(boolean)_

#### Musician.Live.NoteOff
Send note off
```lua
Musician.Live.NoteOff(key, layer, instrument, isChordNote)
```

**Arguments**
* **key** _(int)_ MIDI key index
* **layer** _(int)_
* **instrument** _(int)_
* **isChordNote** _(boolean)_

#### Musician.Live.AllNotesOff
Set all notes to off
```lua
Musician.Live.AllNotesOff(onlyForLayer)
```

**Arguments**
* **onlyForLayer** _(int)_

#### Musician.Live.InsertNote
Send note
```lua
Musician.Live.InsertNote(noteOn, key, layer, instrument)
```

**Arguments**
* **noteOn** _(boolean)_ Note on/off
* **key** _(int)_ MIDI key index
* **layer** _(int)_
* **instrument** _(int)_

#### Musician.Live.IsBandSyncMode
Indicate if the player in band sync mode
```lua
isBandSyncMode = Musician.Live.IsBandSyncMode()
```

**Returns**
* **isBandSyncMode** _(boolean)_

#### Musician.Live.SetBandSyncMode
Set band sync mode
```lua
success = Musician.Live.SetBandSyncMode(enabled)
```

**Arguments**
* **enabled** _(boolean)_

**Returns**
* **success** _(boolean)_

#### Musician.Live.ToggleBandSyncMode
Set sync mode
```lua
Musician.Live.ToggleBandSyncMode(enabled)
```

**Arguments**
* **enabled** _(boolean)_

#### Musician.Live.IsPlayerSynced
Indicate if the provided player is in band sync mode
```lua
isPlayerSynced = Musician.Live.IsPlayerSynced(player)
```

**Arguments**
* **player** _(string)_

**Returns**
* **isPlayerSynced** _(boolean)_

#### Musician.Live.BandNote
Send note event in band mode
```lua
Musician.Live.BandNote(noteOn, key, layer, instrument)
```

**Arguments**
* **noteOn** _(boolean)_
* **key** _(int)_ MIDI key index
* **layer** _(int)_
* **instrument** _(int)_

### Utility functions

#### Musician.Utils.Print
Display a message in the console
```lua
Musician.Utils.Print(msg)
```

**Arguments**
* **msg** _(string)_

#### Musician.Utils.Debug
Print debug stuff in the console
```lua
Musician.Utils.Debug(module, ...)
```

**Arguments**
* **module** _(string)_
* **...** _(string)_

#### Musician.Utils.PrintError
Display an error message in the console
```lua
Musician.Utils.PrintError(msg)
```

**Arguments**
* **msg** _(string)_

#### Musician.Utils.Error
Display an error message in a popup
```lua
Musician.Utils.Error(msg)
```

**Arguments**
* **msg** _(string)_

#### Musician.Utils.Popup
Display a message in a popup
```lua
Musician.Utils.Popup(msg, callback, force)
```

**Arguments**
* **msg** _(string)_
* **callback** _(function)_
* **force** _(boolean)_

#### Musician.Utils.Highlight
Highlight text
```lua
highlightedText = Musician.Utils.Highlight(text, color)
```

**Arguments**
* **text** _(string)_
* **color** _(string|Color)_

**Returns**
* **highlightedText** _(string)_

#### Musician.Utils.GetColorCode
Get color code from RGB values
```lua
colorCode = Musician.Utils.GetColorCode(r, g, b)
```

**Arguments**
* **r** _(number)_ 0-1
* **g** _(number)_ 0-1
* **b** _(number)_ 0-1

**Returns**
* **colorCode** _(string)_

#### Musician.Utils.FormatText
Format text, adding highlights etc.
```lua
formattedText = Musician.Utils.FormatText(text)
```

**Arguments**
* **text** _(string)_

**Returns**
* **formattedText** _(string)_

#### Musician.Utils.GetLink
Get hyperlink
```lua
link = Musician.Utils.GetLink(command, text, ...)
```

**Arguments**
* **command** _(string)_
* **text** _(string)_
* **...** _(string)_

**Returns**
* **link** _(string)_

#### Musician.Utils.GetPlayerLink
Get player hyperlink
```lua
playerLink = Musician.Utils.GetPlayerLink(player)
```

**Arguments**
* **player** _(string)_

**Returns**
* **playerLink** _(string)_

#### Musician.Utils.FormatPlayerName
Get player name for display
```lua
formattedPlayerName = Musician.Utils.FormatPlayerName(player)
```

**Arguments**
* **player** _(string)_

**Returns**
* **formattedPlayerName** _(string)_

#### Musician.Utils.GetChatIcon
Return the code to insert an icon in a chat message or a text string
```lua
chatIcon = Musician.Utils.GetChatIcon(path, r, g, b)
```

**Arguments**
* **path** _(string)_
* **r** _(number)_ 0-1 _(optional)_
* **g** _(number)_ 0-1 _(optional)_
* **b** _(number)_ 0-1 _(optional)_

**Returns**
* **chatIcon** _(string)_

#### Musician.Utils.DisplayEmote
Display a faked emote
```lua
Musician.Utils.DisplayEmote(player, playerGUID, message)
```

**Arguments**
* **player** _(string)_
* **playerGUID** _(string)_
* **message** _(string)_

#### Musician.Utils.RemoveChatMessage
Remove a chat message by its line ID
```lua
Musician.Utils.RemoveChatMessage(lineID)
```

**Arguments**
* **lineID** _(int)_

#### Musician.Utils.ReadBytes
Read some bytes from a string and remove them
```lua
data, str = Musician.Utils.ReadBytes(str, bytes)
```

**Arguments**
* **str** _(string)_
* **bytes** _(int)_

**Returns**
* **data** _(string)_ read bytes
* **str** _(string)_ new string

#### Musician.Utils.PackNumber
Pack an integer number into a string
```lua
data = Musician.Utils.PackNumber(num, bytes)
```

**Arguments**
* **num** _(int)_ integer to pack
* **bytes** _(int)_ number of bytes

**Returns**
* **data** _(string)_

#### Musician.Utils.UnpackNumber
Unpack a string into an integer number
```lua
num = Musician.Utils.UnpackNumber(data)
```

**Arguments**
* **data** _(string)_

**Returns**
* **num** _(int)_

#### Musician.Utils.Base64Decode
Decode base 64 string

Lua 5.1+ base64 v3.0 (c) 2009 by Alex Kloss <alexthkloss@web.de>

licensed under the terms of the LGPL2

http://lua-users.org/wiki/BaseSixtyFour
```lua
str = Musician.Utils.Base64Decode(data)
```

**Arguments**
* **data** _(string)_

**Returns**
* **str** _(string)_

#### Musician.Utils.PackTime
Pack a time or duration in seconds into a string
```lua
data = Musician.Utils.PackTime(seconds, bytes, fps)
```

**Arguments**
* **seconds** _(float)_
* **bytes** _(int)_ Number of bytes
* **fps** _(float)_ Precision in frames par second

**Returns**
* **data** _(string)_

#### Musician.Utils.UnpackTime
Unpack a string into a time or duration in seconds
```lua
seconds = Musician.Utils.UnpackTime(data, fps)
```

**Arguments**
* **data** _(string)_
* **fps** _(float)_ Precision in frames par second

**Returns**
* **seconds** _(float)_

#### Musician.Utils.PackPlayerGuid
Pack player GUID into a 6-byte string
```lua
data = Musician.Utils.PackPlayerGuid()
```

**Returns**
* **data** _(string)_

#### Musician.Utils.UnpackPlayerGuid
Unpack player GUID from string
```lua
guid = Musician.Utils.UnpackPlayerGuid(str)
```

**Arguments**
* **str** _(string)_

**Returns**
* **guid** _(string)_

#### Musician.Utils.PackPlayerPosition
Pack player position into a 18-byte chunk string
```lua
data = Musician.Utils.PackPlayerPosition()
```

**Returns**
* **data** _(string)_

#### Musician.Utils.UnpackPlayerPosition
Unpack player position from chunk string
```lua
posY, posX, posZ, instanceID, guid = Musician.Utils.UnpackPlayerPosition(str)
```

**Arguments**
* **str** _(string)_

**Returns**
* **posY** _(number)_
* **posX** _(number)_
* **posZ** _(number)_
* **instanceID** _(int)_
* **guid** _(string)_

#### Musician.Utils.FromHex
Convert hex string to string
```lua
str = Musician.Utils.FromHex(hex)
```

**Arguments**
* **hex** _(string)_

**Returns**
* **str** _(string)_

#### Musician.Utils.ToHex
Convert string to hex string
```lua
hex = Musician.Utils.ToHex(str)
```

**Arguments**
* **str** _(string)_

**Returns**
* **hex** _(string)_

#### Musician.Utils.SongIsPlaying
Return true if a song is actually playing and is audible
```lua
isPlaying = Musician.Utils.SongIsPlaying()
```

**Returns**
* **isPlaying** _(boolean)_

#### Musician.Utils.MuteGameMusic
Start or stop the actual game music if a song can actually be heard
```lua
Musician.Utils.MuteGameMusic(force)
```

**Arguments**
* **force** _(boolean)_

#### Musician.Utils.GetNormalizedRealmName
Return the normalized realm name the player belongs to

Safer than the standard GetNormalizedRealmName() that may return nil sometimes
```lua
realmName = Musician.Utils.GetNormalizedRealmName()
```

**Returns**
* **realmName** _(string)_

#### Musician.Utils.GetRealmLocale
Return the short locale code of the realm the player belongs to
```lua
locale = Musician.Utils.GetRealmLocale()
```

**Returns**
* **locale** _(string)_ 'en', 'fr' etc.

#### Musician.Utils.NormalizePlayerName
Return the normalized player name, including realm slug
```lua
normalizedPlayerName = Musician.Utils.NormalizePlayerName(playerName)
```

**Arguments**
* **playerName** _(string)_

**Returns**
* **normalizedPlayerName** _(string)_

#### Musician.Utils.SimplePlayerName
Return the simple player name, including the realm slug if needed
```lua
simpleName = Musician.Utils.SimplePlayerName(playerName)
```

**Arguments**
* **playerName** _(string)_

**Returns**
* **simpleName** _(string)_

#### Musician.Utils.PlayerRealm
Return the player realm slug
```lua
realmSlug = Musician.Utils.PlayerRealm(playerName)
```

**Arguments**
* **playerName** _(string)_

**Returns**
* **realmSlug** _(string)_

#### Musician.Utils.PlayerIsInGroup
Return true if the player is in my party or raid
```lua
isInMyGroup = Musician.Utils.PlayerIsInGroup(playerName)
```

**Arguments**
* **playerName** _(string)_

**Returns**
* **isInMyGroup** _(boolean)_

#### Musician.Utils.PlayerIsMyself
Return true if the provided player name is myself
```lua
isMyself = Musician.Utils.PlayerIsMyself(playerName)
```

**Arguments**
* **playerName** _(string)_

**Returns**
* **isMyself** _(boolean)_

#### Musician.Utils.PlayerIsOnSameRealm
Return true if the provided player name is on the same realm or connected realm as me
```lua
isOnSameRealm = Musician.Utils.PlayerIsOnSameRealm(playerName)
```

**Arguments**
* **playerName** _(string)_

**Returns**
* **isOnSameRealm** _(boolean)_

#### Musician.Utils.PlayerGuidIsVisible
Return true if the player whose GUID is provided is visible (loaded) by the game client
```lua
isVisible = Musician.Utils.PlayerGuidIsVisible(guid)
```

**Arguments**
* **guid** _(string)_

**Returns**
* **isVisible** _(boolean)_

#### Musician.Utils.GetPromoEmote
Return the "Player is playing music" emote with promo message
```lua
promoEmote = Musician.Utils.GetPromoEmote()
```

**Returns**
* **promoEmote** _(string)_

#### Musician.Utils.HasPromoEmote
Return true if the message contains the promo emote, in any language
```lua
hasPromoEmote, isFullPromoEmote = Musician.Utils.HasPromoEmote(message)
```

**Arguments**
* **message** _(string)_

**Returns**
* **hasPromoEmote** _(boolean)_
* **isFullPromoEmote** _(boolean)_ true if the emote contains the part invinting other players to install Musician

#### Musician.Utils.ResetFullPromoEmoteCooldown
Mark the full promo emote as recently seen
```lua
Musician.Utils.ResetFullPromoEmoteCooldown()
```

#### Musician.Utils.OverrideNextFullPromoEmote
Override the next full promo emote
```lua
Musician.Utils.OverrideNextFullPromoEmote()
```

#### Musician.Utils.SendPromoEmote
Send the "Player is playing music" emote with promo message
```lua
Musician.Utils.SendPromoEmote()
```

#### Musician.Utils.GetVersionText
Return the current version as text for the end user
```lua
version = Musician.Utils.GetVersionText()
```

**Returns**
* **version** _(string)_

#### Musician.Utils.VersionCompare
Compare two version numbers
```lua
difference = Musician.Utils.VersionCompare(versionA, versionB)
```

**Arguments**
* **versionA** _(string)_
* **versionB** _(string)_

**Returns**
* **difference** _(number)_ 0 if A = B, 1 if A > B, -1 if A < B

#### Musician.Utils.PaddingZeros
Add padding zeros
```lua
formattedNumber = Musician.Utils.PaddingZeros(number, zeros)
```

**Arguments**
* **number** _(int)_
* **zeros** _(int)_

**Returns**
* **formattedNumber** _(string)_

#### Musician.Utils.FormatTime
Format time to mm:ss.ss format
```lua
formattedTime = Musician.Utils.FormatTime(time, simple)
```

**Arguments**
* **time** _(number)_
* **simple** _(boolean)_

**Returns**
* **formattedTime** _(string)_

#### Musician.Utils.ParseTime
Parse time in seconds from mm:ss.ss format
```lua
seconds = Musician.Utils.ParseTime(timestamp)
```

**Arguments**
* **timestamp** _(string)_

**Returns**
* **seconds** _(number)_

#### Musician.Utils.DeepCopy
Deep copy a table

http://lua-users.org/wiki/CopyTable
```lua
copy = Musician.Utils.DeepCopy(orig)
```

**Arguments**
* **orig** _(table)_

**Returns**
* **copy** _(table)_

#### Musician.Utils.DeepMerge
Deep merge two tables
```lua
merged = Musician.Utils.DeepMerge(merged, orig)
```

**Arguments**
* **merged** _(table)_
* **orig** _(table)_

**Returns**
* **merged** _(table)_

#### Musician.Utils.FlipTable
Flip a table
```lua
flipped = Musician.Utils.FlipTable(orig)
```

**Arguments**
* **orig** _(table)_

**Returns**
* **flipped** _(table)_

#### Musician.Utils.GetOs
Return operating system name
```lua
os = Musician.Utils.GetOs()
```

**Returns**
* **os** _(string)_

#### Musician.Utils.EasyMenu
Blizzard's EasyMenu using MSA_DropDownMenu
```lua
Musician.Utils.EasyMenu()
```

#### Musician.Utils.EasyMenu_Initialize
Blizzard's EasyMenu_Initialize using MSA_DropDownMenu
```lua
Musician.Utils.EasyMenu_Initialize()
```

#### Musician.Utils.SetFontStringTextFixedSize
Set text to a FontString element ensuring the visual text size is respected
```lua
Musician.Utils.SetFontStringTextFixedSize(fontString, text)
```

**Arguments**
* **fontString** _(FontString)_
* **text** _(string)_

## Classes

### Musician.Song

Song class

The [Musician.Song:OnUpdate](#musiciansongonupdate) member function of your song instance should be attached to a [Musician.Events.Frame](#musicianeventsframe) event in order to be able to play, stream and import.

#### Fields
* **id** _(int)_ Song ID, used for streaming
* **crc32** _(int)_ CRC32 of imported song data
* **tracks** _(table)_ Song tracks, including instrument and notes
* **duration** _(float)_ Song duration in seconds
* **name** _(string)_ Song title
* **player** _(string)_ Player name, with realm slug
* **notified** _(boolean)_ True when the notification for the song playing has been displayed
* **playing** _(boolean)_ True when the song is playing
* **streaming** _(boolean)_ True when the song is streaming
* **importing** _(boolean)_ True when the song is being imported
* **chunkDuration** _(number)_ Duration of a streaming chunk, in seconds
* **mode** _(int)_ Song mode
* **cropFrom** _(number)_ Play song from this position
* **cropTo** _(number)_ Play song until this position
* **cursor** _(number)_ Cursor position, in seconds
* **soloTracks** _(int)_ Number of tracks in solo
* **polyphony** _(int)_ Current polyphony
* **drops** _(int)_ Dropped notes

#### Musician.Song.create
```lua
Musician.Song.create()
```

#### Musician.Song:OnUpdate
Main on frame update function
```lua
Musician.Song:OnUpdate(elapsed)
```

**Arguments**
* **elapsed** _(number)_

#### Musician.Song:GetId
Return song ID
```lua
songId = Musician.Song:GetId()
```

**Returns**
* **songId** _(int)_

#### Musician.Song:Import
Import song from a base 64 string
```lua
Musician.Song:Import(str, crop)
```

**Arguments**
* **str** _(string)_
* **crop** _(boolean)_

#### Musician.Song:Play
Play song
```lua
Musician.Song:Play(delay)
```

**Arguments**
* **delay** _(number)_ Delay in seconds to wait before playing the song

#### Musician.Song:Reset
Reset song to initial position
```lua
Musician.Song:Reset()
```

#### Musician.Song:Seek
Seek to position
```lua
Musician.Song:Seek(cursor)
```

**Arguments**
* **cursor** _(number)_

#### Musician.Song:Resume
Resume a song playing
```lua
Musician.Song:Resume(eventSent)
```

**Arguments**
* **eventSent** _(boolean)_

#### Musician.Song:Stop
Stop song
```lua
Musician.Song:Stop()
```

#### Musician.Song:IsPlaying
Return true if the song is playing or about to be played (preloading).
```lua
isPlaying = Musician.Song:IsPlaying()
```

**Returns**
* **isPlaying** _(boolean)_

#### Musician.Song:GetProgression
Return playing progression
```lua
progression = Musician.Song:GetProgression()
```

**Returns**
* **progression** _(number)_

#### Musician.Song:Stream
Stream song
```lua
Musician.Song:Stream()
```

#### Musician.Song:StopStreaming
Stop streaming song
```lua
Musician.Song:StopStreaming()
```

#### Musician.Song:Clone
Clone song
```lua
song = Musician.Song:Clone()
```

**Returns**
* **song** _(Musician.Song)_

#### Musician.Song:SetTrackMuted
Mute or unmute track
```lua
Musician.Song:SetTrackMuted(track, isMuted)
```

**Arguments**
* **track** _(table)_
* **isMuted** _(boolean)_

#### Musician.Song:TrackIsMuted
Return true if the track is muted
```lua
isMuted = Musician.Song:TrackIsMuted(track)
```

**Arguments**
* **track** _(table)_

**Returns**
* **isMuted** _(boolean)_

#### Musician.Song:SetTrackSolo
Set/unset track solo
```lua
Musician.Song:SetTrackSolo(track, isSolo)
```

**Arguments**
* **track** _(table)_
* **isSolo** _(boolean)_

### Musician.VolumeMeter

Simulate a volume meter for visual feedback

#### Fields
* **level** _(number)_ Current level
* **time** _(number)_ Current time, from noteOn
* **cursor** _(number)_ Cursor envelope position
* **envelope** _(table)_ Envelope points (time, level)
* **entropy** _(number)_ Vibration entropy
* **gain** _(number)_ Overall gain to be applied to the level

#### Musician.VolumeMeter.create
```lua
Musician.VolumeMeter.create()
```

#### Musician.VolumeMeter:Reset
Reset
```lua
Musician.VolumeMeter:Reset()
```

#### Musician.VolumeMeter:NoteOn
Note on
```lua
Musician.VolumeMeter:NoteOn(instrument)
```

**Arguments**
* **instrument** _(table)_ instrument data from Musician.INSTRUMENTS

#### Musician.VolumeMeter:NoteOff
Note off
```lua
Musician.VolumeMeter:NoteOff()
```

#### Musician.VolumeMeter:GetLevel
Get current level
```lua
level = Musician.VolumeMeter:GetLevel()
```

**Returns**
* **level** _(number)_

#### Musician.VolumeMeter:AddElapsed
Add elapsed seconds after previous frame
```lua
Musician.VolumeMeter:AddElapsed(elapsed)
```

**Arguments**
* **elapsed** _(number)_

## Events

### Musician.Events.Frame
Fired at every screen refresh. OnUpdate functions can be attached to this event without needing to create a new frame.

**Arguments**
* **elapsed** _(number)_ Time in seconds since last frame

### Musician.Events.RegistryReady
Fired when the player registry is ready to use.

### Musician.Events.CommChannelUpdate
Fired when the status of the communication channel has changed

**Arguments**
* **isConnected** _(boolean)_ True when connected to the channel

### Musician.Events.CommSendAction
Fired when a communication action has been initiated

**Arguments**
* **action** _(string)_ Action name, from Musician.Comm.action

### Musician.Events.CommSendActionComplete
Fired when a communication action has been completed

**Arguments**
* **action** _(string)_ Action name, from Musician.Comm.action

### Musician.Events.SongPlay
Fired when a song starts playing

**Arguments**
* **song** _(Musician.Song)_

### Musician.Events.SongStop
Fired when a song stops playing

**Arguments**
* **song** _(Musician.Song)_

### Musician.Events.SongChunk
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

### Musician.Events.StreamStart
Fired when a song starts streaming

**Arguments**
* **song** _(Musician.Song)_

### Musician.Events.StreamStop
Fired when a song stops streaming

**Arguments**
* **song** _(Musician.Song)_

### Musician.Events.SongCursor
Fired when the song cursor position has changed

**Arguments**
* **song** _(Musician.Song)_

### Musician.Events.SongInstrumentChange
Fired when the instrument of a song track has changed in the song editor

**Arguments**
* **song** _(Musician.Song)_
* **track** _(table)_ Track object of the song
* **midiId** _(number)_ MIDI id of the instrument

### Musician.Events.NoteOn
Fired when a song note starts playing and is audible

**Arguments**
* **song** _(Musician.Song)_
* **track** _(table)_ Track object of the song
* **key** _(number)_ MIDI key of the note

### Musician.Events.NoteOff
Fired when a song note stops playing

**Arguments**
* **song** _(Musician.Song)_
* **track** _(table)_ Track object of the song
* **key** _(number)_ MIDI key of the note

### Musician.Events.VisualNoteOn
Fired when a song note starts playing, even when it's not audible (track muted, note dropped due to low polyphony etc.)

Used for visual feedback

**Arguments**
* **song** _(Musician.Song)_
* **track** _(table)_ Track object of the song
* **key** _(number)_ MIDI key of the note
* **play** _(boolean)_ true when the note is audible

### Musician.Events.VisualNoteOff
Fired when a song note stops playing, even when it was not audible (track muted, note dropped due to low polyphony etc.)

Used for visual feedback

**Arguments**
* **song** _(Musician.Song)_
* **track** _(table)_ Track object of the song
* **key** _(number)_ MIDI key of the note

### Musician.Events.LiveNoteOn
Fired when a note on event is being sent in live mode

**Arguments**
* **key** _(number)_ MIDI key of the note
* **layer** _(number)_ Keyboard layer from Musician.KEYBOARD_LAYER
* **instrumentData** _(table)_ Instrument data from Musician.INSTRUMENTS
* **isChordNote** _(boolean)_ true when note is a power chord

### Musician.Events.LiveNoteOff
Fired when a note off event is being sent in live mode

**Arguments**
* **key** _(number)_ MIDI key of the note
* **layer** _(number)_ Keyboard layer from Musician.KEYBOARD_LAYER
* **isChordNote** _(boolean)_ true when note is a power chord

### Musician.Events.NoteDropped
Fired when one or more note have been dropped due to a lack of polyphony during one frame while playing

**Arguments**
* **song** _(Musician.Song)_
* **totalDrops** _(number)_ Total dropped notes since the song has been created
* **drops** _(number)_ Number of notes dropped during the same frame

### Musician.Events.PreloadingProgress
Fired when the preloading process is making progress

**Arguments**
* **progress** _(number)_ Progression between 0 and 1

### Musician.Events.PreloadingComplete
Fired when the preloading process is complete and all samples are now in disk cache

### Musician.Events.SongImportStart
Fired when the song importing process is starting

**Arguments**
* **song** _(Musician.Song)_

### Musician.Events.SongImportProgress
Fired when the song importing process is making progress

**Arguments**
* **song** _(Musician.Song)_
* **progress** _(number)_ Progression between 0 and 1

### Musician.Events.SongImportComplete
Fired when the song importing process is complete, regardless if it failed or not

**Arguments**
* **song** _(Musician.Song)_

### Musician.Events.SongImportSucessful
Fired when the song importing process is complete successfully

**Arguments**
* **song** _(Musician.Song)_

### Musician.Events.SongImportFailed
Fired when the song importing process failed

**Arguments**
* **song** _(Musician.Song)_

### Musician.Events.SourceSongLoaded
Fired when the source song Musician.sourceSong has been successfully loaded

### Musician.Events.PromoEmote
Fired when a "promo" emote has been received and filtered in the chat

**Arguments**
* **isPromoEmoteSuccessful** _(boolean)_ true if the music can be heard
* **msg** _(string)_
* **fullPlayerName** _(string)_
* **...** _(string)_ Other arguments provided by ChatFrame_AddMessageEventFilter() (languageName, channelName...)

### Musician.Events.Bandwidth
Fired when bandwidth limit indicator has changed while streaming a song

**Arguments**
* **bandwidth** _(number)_ Equals to 0 when < Musician.BANDWIDTH_LIMIT_MIN and > 1 when exceeding Musician.BANDWIDTH_LIMIT_MAX

### Musician.Events.BandPlay
Fired when a player of the party or raid starts playing a song as a band

**Arguments**
* **sender** _(string)_ Player name
* **songCrc32** _(number)_ The song CRC32 that will play

### Musician.Events.BandStop
Fired when a player of the party or raid stops playing a song as a band

**Arguments**
* **sender** _(string)_ Player name
* **songCrc32** _(number)_ The song CRC32 that will be stopped

### Musician.Events.BandPlayReady
Fired when a player of the party or raid is ready (or no longer ready) for band play

**Arguments**
* **player** _(string)_ Player name
* **songCrc32** _(number)_ The song CRC32 the player has loaded
* **isReady** _(boolean)_ Player is ready when true
* **eventPrefix** _(string)_ Message prefix from Musician.Comm.event

### Musician.Events.BandReadyPlayersUpdated
Fired every time the list of players ready for band play should be updated

### Musician.Events.LiveBandSync
Fired when a player of the party or raid is synchronized (or no longer synchronized) for band play in live mode

**Arguments**
* **player** _(string)_ Player name
* **isSynced** _(boolean)_

