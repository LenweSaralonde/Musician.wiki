- [Functions](#functions)
  * [Main](#main)
    + [Musician.ImportSource](#musicianimportsource)
    + [Musician.MutePlayer](#musicianmuteplayer)
    + [Musician.PlayerIsMuted](#musicianplayerismuted)
  * [Communication](#communication)
    + [Musician.Comm.CanBroadcast()](#musiciancommcanbroadcast--)
    + [Musician.Comm.CanPlay()](#musiciancommcanplay--)
    + [Musician.Comm.PlaySong()](#musiciancommplaysong--)
    + [Musician.Comm.StopSong()](#musiciancommstopsong--)
    + [Musician.Comm.TogglePlaySong()](#musiciancommtoggleplaysong--)
    + [Musician.Comm.GetCurrentSongCrc32()](#musiciancommgetcurrentsongcrc32--)
    + [Musician.Comm.SetBandPlayReady(isReady)](#musiciancommsetbandplayready-isready-)
    + [Musician.Comm.QueryBandReady()](#musiciancommquerybandready--)
    + [Musician.Comm.IsBandPlayReady()](#musiciancommisbandplayready--)
    + [Musician.Comm.PlaySongBand()](#musiciancommplaysongband--)
    + [Musician.Comm.StopSongBand()](#musiciancommstopsongband--)
  * [Registry](#registry)
    + [Musician.Registry.PlayerIsInLoadingRange(player)](#musicianregistryplayerisinloadingrange-player-)
    + [Musician.Registry.PlayerIsInRange(player)](#musicianregistryplayerisinrange-player-)
    + [Musician.Registry.GetPlayerGUID(player)](#musicianregistrygetplayerguid-player-)
    + [Musician.Registry.SendHello()](#musicianregistrysendhello--)
    + [Musician.Registry.PlayerIsRegistered(player)](#musicianregistryplayerisregistered-player-)
    + [Musician.Registry.PlayerIsRegisteredWithVersion(player)](#musicianregistryplayerisregisteredwithversion-player-)
  * [Live](#live)
    + [Musician.Live.Enable(enabled)](#musicianliveenable-enabled-)
    + [Musician.Live.IsEnabled()](#musicianliveisenabled--)
    + [Musician.Live.IsPlayingLive()](#musicianliveisplayinglive--)
    + [Musician.Live.CanStream()](#musicianlivecanstream--)
    + [Musician.Live.NoteOn(key, layer, instrument, isChordNote)](#musicianlivenoteon-key--layer--instrument--ischordnote-)
    + [Musician.Live.NoteOff(key, layer, instrument, isChordNote)](#musicianlivenoteoff-key--layer--instrument--ischordnote-)
    + [Musician.Live.AllNotesOff(onlyForLayer)](#musicianliveallnotesoff-onlyforlayer-)
    + [Musician.Live.InsertNote(noteOn, key, layer, instrument)](#musicianliveinsertnote-noteon--key--layer--instrument-)
    + [Musician.Live.IsBandSyncMode()](#musicianliveisbandsyncmode--)
    + [Musician.Live.SetBandSyncMode(enabled)](#musicianlivesetbandsyncmode-enabled-)
    + [Musician.Live.ToggleBandSyncMode()](#musicianlivetogglebandsyncmode--)
    + [Musician.Live.IsPlayerSynced(player)](#musicianliveisplayersynced-player-)
    + [Musician.Live.BandNote(noteOn, key, layer, instrument)](#musicianlivebandnote-noteon--key--layer--instrument-)
- [Classes](#classes)
  * [Musician.Song](#musiciansong)
  * [Musician.VolumeMeter](#musicianvolumemeter)
  * [Events](#events)
    + [Musician.Events.Frame](#musicianeventsframe)
    + [Musician.Events.RegistryReady](#musicianeventsregistryready)
    + [Musician.Events.CommChannelUpdate](#musicianeventscommchannelupdate)
    + [Musician.Events.CommSendAction](#musicianeventscommsendaction)
    + [Musician.Events.CommSendActionComplete](#musicianeventscommsendactioncomplete)
    + [Musician.Events.SongPlay](#musicianeventssongplay)
    + [Musician.Events.SongStop](#musicianeventssongstop)
    + [Musician.Events.SongChunk](#musicianeventssongchunk)
    + [Musician.Events.StreamStart](#musicianeventsstreamstart)
    + [Musician.Events.StreamStop](#musicianeventsstreamstop)
    + [Musician.Events.SongCursor](#musicianeventssongcursor)
    + [Musician.Events.SongInstrumentChange](#musicianeventssonginstrumentchange)
    + [Musician.Events.NoteOn](#musicianeventsnoteon)
    + [Musician.Events.NoteOff](#musicianeventsnoteoff)
    + [Musician.Events.VisualNoteOn](#musicianeventsvisualnoteon)
    + [Musician.Events.VisualNoteOff](#musicianeventsvisualnoteoff)
    + [Musician.Events.LiveNoteOn](#musicianeventslivenoteon)
    + [Musician.Events.LiveNoteOff](#musicianeventslivenoteoff)
    + [Musician.Events.NoteDropped](#musicianeventsnotedropped)
    + [Musician.Events.PreloadingProgress](#musicianeventspreloadingprogress)
    + [Musician.Events.PreloadingComplete](#musicianeventspreloadingcomplete)
    + [Musician.Events.SongImportStart](#musicianeventssongimportstart)
    + [Musician.Events.SongImportProgress](#musicianeventssongimportprogress)
    + [Musician.Events.SongImportComplete](#musicianeventssongimportcomplete)
    + [Musician.Events.SongImportSucessful](#musicianeventssongimportsucessful)
    + [Musician.Events.SongImportFailed](#musicianeventssongimportfailed)
    + [Musician.Events.SourceSongLoaded](#musicianeventssourcesongloaded)
    + [Musician.Events.PromoEmote](#musicianeventspromoemote)
    + [Musician.Events.Bandwidth](#musicianeventsbandwidth)
    + [Musician.Events.BandPlay](#musicianeventsbandplay)
    + [Musician.Events.BandStop](#musicianeventsbandstop)
    + [Musician.Events.BandPlayReady](#musicianeventsbandplayready)
    + [Musician.Events.BandReadyPlayersUpdated](#musicianeventsbandreadyplayersupdated)
    + [Musician.Events.LiveBandSync](#musicianeventslivebandsync)

## Functions
### Main
#### Musician.ImportSource
Import song from encoded string
Triggers SongImport* events
```lua
Musician.ImportSource(str)
```
**Arguments**
* **str** (string)

#### Musician.MutePlayer
Mute or unmute a player
```lua
Musician.MutePlayer(playerName, isMuted)
```
**Arguments**
* **playerName** (string)
* **isMuted** (boolean)

#### Musician.PlayerIsMuted
Returns true if the player is muted
```lua
isMuted = Musician.PlayerIsMuted(playerName)
```
**Arguments**
* **playerName** (string)
**Returns**
**isMuted** (boolean)

### Communication
#### Musician.Comm.CanBroadcast()
#### Musician.Comm.CanPlay()
#### Musician.Comm.PlaySong()
#### Musician.Comm.StopSong()
#### Musician.Comm.TogglePlaySong()
#### Musician.Comm.GetCurrentSongCrc32()
#### Musician.Comm.SetBandPlayReady(isReady)
#### Musician.Comm.QueryBandReady()
#### Musician.Comm.IsBandPlayReady()
#### Musician.Comm.PlaySongBand()
#### Musician.Comm.StopSongBand()

### Registry
#### Musician.Registry.PlayerIsInLoadingRange(player)
#### Musician.Registry.PlayerIsInRange(player)
#### Musician.Registry.GetPlayerGUID(player)
#### Musician.Registry.SendHello()
#### Musician.Registry.PlayerIsRegistered(player)
#### Musician.Registry.PlayerIsRegisteredWithVersion(player)

### Live
#### Musician.Live.Enable(enabled)
#### Musician.Live.IsEnabled()
#### Musician.Live.IsPlayingLive()
#### Musician.Live.CanStream()
#### Musician.Live.NoteOn(key, layer, instrument, isChordNote)
#### Musician.Live.NoteOff(key, layer, instrument, isChordNote)
#### Musician.Live.AllNotesOff(onlyForLayer)
#### Musician.Live.InsertNote(noteOn, key, layer, instrument)
#### Musician.Live.IsBandSyncMode()
#### Musician.Live.SetBandSyncMode(enabled)
#### Musician.Live.ToggleBandSyncMode()
#### Musician.Live.IsPlayerSynced(player)
#### Musician.Live.BandNote(noteOn, key, layer, instrument)

## Classes
### Musician.Song
### Musician.VolumeMeter

### Events
#### Musician.Events.Frame
#### Musician.Events.RegistryReady
#### Musician.Events.CommChannelUpdate
#### Musician.Events.CommSendAction
#### Musician.Events.CommSendActionComplete
#### Musician.Events.SongPlay
#### Musician.Events.SongStop
#### Musician.Events.SongChunk
#### Musician.Events.StreamStart
#### Musician.Events.StreamStop
#### Musician.Events.SongCursor
#### Musician.Events.SongInstrumentChange
#### Musician.Events.NoteOn
#### Musician.Events.NoteOff
#### Musician.Events.VisualNoteOn
#### Musician.Events.VisualNoteOff
#### Musician.Events.LiveNoteOn
#### Musician.Events.LiveNoteOff
#### Musician.Events.NoteDropped
#### Musician.Events.PreloadingProgress
#### Musician.Events.PreloadingComplete
#### Musician.Events.SongImportStart
#### Musician.Events.SongImportProgress
#### Musician.Events.SongImportComplete
#### Musician.Events.SongImportSucessful
#### Musician.Events.SongImportFailed
#### Musician.Events.SourceSongLoaded
#### Musician.Events.PromoEmote
#### Musician.Events.Bandwidth
#### Musician.Events.BandPlay
#### Musician.Events.BandStop
#### Musician.Events.BandPlayReady
#### Musician.Events.BandReadyPlayersUpdated
#### Musician.Events.LiveBandSync

