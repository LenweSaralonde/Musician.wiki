- [Functions](#functions)
  * [Main](#main)
    + [Musician.ImportSource](#musicianimportsource)
    + [Musician.MutePlayer](#musicianmuteplayer)
    + [Musician.PlayerIsMuted](#musicianplayerismuted)
  * [Communication](#communication)
    + [Musician.Comm.CanBroadcast()](#musiciancommcanbroadcast)
    + [Musician.Comm.CanPlay()](#musiciancommcanplay)
    + [Musician.Comm.PlaySong()](#musiciancommplaysong)
    + [Musician.Comm.StopSong()](#musiciancommstopsong)
    + [Musician.Comm.TogglePlaySong()](#musiciancommtoggleplaysong)
    + [Musician.Comm.GetCurrentSongCrc32()](#musiciancommgetcurrentsongcrc32)
    + [Musician.Comm.SetBandPlayReady(isReady)](#musiciancommsetbandplayready-isready-)
    + [Musician.Comm.QueryBandReady()](#musiciancommquerybandready)
    + [Musician.Comm.IsBandPlayReady()](#musiciancommisbandplayready)
    + [Musician.Comm.PlaySongBand()](#musiciancommplaysongband)
    + [Musician.Comm.StopSongBand()](#musiciancommstopsongband)
  * [Registry](#registry)
    + [Musician.Registry.PlayerIsInLoadingRange(player)](#musicianregistryplayerisinloadingrange-player-)
    + [Musician.Registry.PlayerIsInRange(player)](#musicianregistryplayerisinrange-player-)
    + [Musician.Registry.GetPlayerGUID(player)](#musicianregistrygetplayerguid-player-)
    + [Musician.Registry.SendHello()](#musicianregistrysendhello)
    + [Musician.Registry.PlayerIsRegistered(player)](#musicianregistryplayerisregistered-player-)
    + [Musician.Registry.PlayerIsRegisteredWithVersion(player)](#musicianregistryplayerisregisteredwithversion-player-)
  * [Live](#live)
    + [Musician.Live.Enable(enabled)](#musicianliveenable-enabled-)
    + [Musician.Live.IsEnabled()](#musicianliveisenabled)
    + [Musician.Live.IsPlayingLive()](#musicianliveisplayinglive)
    + [Musician.Live.CanStream()](#musicianlivecanstream)
    + [Musician.Live.NoteOn(key, layer, instrument, isChordNote)](#musicianlivenoteon-key--layer--instrument--ischordnote-)
    + [Musician.Live.NoteOff(key, layer, instrument, isChordNote)](#musicianlivenoteoff-key--layer--instrument--ischordnote-)
    + [Musician.Live.AllNotesOff(onlyForLayer)](#musicianliveallnotesoff-onlyforlayer-)
    + [Musician.Live.InsertNote(noteOn, key, layer, instrument)](#musicianliveinsertnote-noteon--key--layer--instrument-)
    + [Musician.Live.IsBandSyncMode()](#musicianliveisbandsyncmode)
    + [Musician.Live.SetBandSyncMode(enabled)](#musicianlivesetbandsyncmode-enabled-)
    + [Musician.Live.ToggleBandSyncMode()](#musicianlivetogglebandsyncmode)
    + [Musician.Live.IsPlayerSynced(player)](#musicianliveisplayersynced-player-)
    + [Musician.Live.BandNote(noteOn, key, layer, instrument)](#musicianlivebandnote-noteon--key--layer--instrument-)
  * [Utility functions](#utility-functions)
    + [Musician.Utils.Print](#musicianutilsprint)
    + [Musician.Utils.Debug](#musicianutilsdebug)
    + [Musician.Utils.PlaySoundFile](#musicianutilsplaysoundfile)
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
    + [Musician.Utils.NoteName](#musicianutilsnotename)
    + [Musician.Utils.NoteKey](#musicianutilsnotekey)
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
    + [Musician.Utils.GetInstrumentName](#musicianutilsgetinstrumentname)
    + [Musician.Utils.GetSoundFile](#musicianutilsgetsoundfile)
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
    + [Musician.Utils.GetInstrumentData](#musicianutilsgetinstrumentdata)
    + [Musician.Utils.GetSampleId](#musicianutilsgetsampleid)
    + [Musician.Utils.PlayNote](#musicianutilsplaynote)
    + [Musician.Utils.PreloadNote](#musicianutilspreloadnote)
    + [Musician.Utils.DeepCopy](#musicianutilsdeepcopy)
    + [Musician.Utils.DeepMerge](#musicianutilsdeepmerge)
    + [Musician.Utils.FlipTable](#musicianutilsfliptable)
    + [Musician.Utils.GetOs](#musicianutilsgetos)
    + [Musician.Utils.EasyMenu](#musicianutilseasymenu)
    + [Musician.Utils.EasyMenu_Initialize](#musicianutilseasymenu-initialize)
    + [Musician.Utils.SetFontStringTextFixedSize](#musicianutilssetfontstringtextfixedsize)	
- [Classes](#classes)
  * [Musician.Song](#musiciansong)
  * [Musician.VolumeMeter](#musicianvolumemeter)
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
Returns true if the player is muted
```lua
isMuted = Musician.PlayerIsMuted(playerName)
```
**Arguments**
* **playerName** _(string)_

**Returns**
* **isMuted** _(boolean)_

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

### Utility functions

#### Musician.Utils.Print
Display a message in the console
```lua
Musician.Utils.Print(msg)
```

**Arguments**
* **msg** __(string)__

#### Musician.Utils.Debug
Print debug stuff in the console
```lua
Musician.Utils.Debug(module, ...)
```

**Arguments**
* **module** __(string)__
* **...** __(string)__

#### Musician.Utils.PlaySoundFile
Safely play a sound file, even if the sound file does not exist.
```lua
willPlay, soundHandle = Musician.Utils.PlaySoundFile(soundFile, channel)
```

**Arguments**
* **soundFile** __(string)__
* **channel** __(string)__

**Returns**
* **willPlay** __(boolean)__
* **soundHandle** __(int)__

#### Musician.Utils.PrintError
Display an error message in the console
```lua
Musician.Utils.PrintError(msg)
```

**Arguments**
* **msg** __(string)__

#### Musician.Utils.Error
Display an error message in a popup
```lua
Musician.Utils.Error(msg)
```

**Arguments**
* **msg** __(string)__

#### Musician.Utils.Popup
Display a message in a popup
```lua
Musician.Utils.Popup(msg, callback, force)
```

**Arguments**
* **msg** __(string)__
* **callback** __(function)__
* **force** __(boolean)__

#### Musician.Utils.Highlight
Highlight text
```lua
highlightedText = Musician.Utils.Highlight(text, color)
```

**Arguments**
* **text** __(string)__
* **color** __(string|Color)__

**Returns**
* **highlightedText** __(string)__

#### Musician.Utils.GetColorCode
Get color code from RGB values
```lua
colorCode = Musician.Utils.GetColorCode(r, g, b)
```

**Arguments**
* **r** __(number)__ 0-1
* **g** __(number)__ 0-1
* **b** __(number)__ 0-1

**Returns**
* **colorCode** __(string)__

#### Musician.Utils.FormatText
Format text, adding highlights etc.
```lua
formattedText = Musician.Utils.FormatText(text)
```

**Arguments**
* **text** __(string)__

**Returns**
* **formattedText** __(string)__

#### Musician.Utils.GetLink
Get hyperlink
```lua
link = Musician.Utils.GetLink(command, text, ...)
```

**Arguments**
* **command** __(string)__
* **text** __(string)__
* **...** __(string)__

**Returns**
* **link** __(string)__

#### Musician.Utils.GetPlayerLink
Get player hyperlink
```lua
playerLink = Musician.Utils.GetPlayerLink(player)
```

**Arguments**
* **player** __(string)__

**Returns**
* **playerLink** __(string)__

#### Musician.Utils.FormatPlayerName
Get player name for display
```lua
formattedPlayerName = Musician.Utils.FormatPlayerName(player)
```

**Arguments**
* **player** __(string)__

**Returns**
* **formattedPlayerName** __(string)__

#### Musician.Utils.GetChatIcon
Return the code to insert an icon in a chat message or a text string
```lua
chatIcon = Musician.Utils.GetChatIcon(path, r, g, b)
```

**Arguments**
* **path** __(string)__
* **r** __(number)__ 0-1 __(optional)__
* **g** __(number)__ 0-1 __(optional)__
* **b** __(number)__ 0-1 __(optional)__

**Returns**
* **chatIcon** __(string)__

#### Musician.Utils.DisplayEmote
Display a faked emote
```lua
Musician.Utils.DisplayEmote(player, playerGUID, message)
```

**Arguments**
* **player** __(string)__
* **playerGUID** __(string)__
* **message** __(string)__

#### Musician.Utils.RemoveChatMessage
Remove a chat message by its line ID
```lua
Musician.Utils.RemoveChatMessage(lineID)
```

**Arguments**
* **lineID** __(int)__

#### Musician.Utils.NoteName
Return the note name corresponding its MIDI key
```lua
name = Musician.Utils.NoteName(key)
```

**Arguments**
* **key** __(int)__ MIDI key index

**Returns**
* **name** __(string)__ from Musician.NOTE_NAMES

#### Musician.Utils.NoteKey
Return the MIDI key of the note name
```lua
key = Musician.Utils.NoteKey(noteName)
```

**Arguments**
* **noteName** __(string)__ from Musician.NOTE_NAMES

**Returns**
* **key** __(int)__

#### Musician.Utils.ReadBytes
Read some bytes from a string and remove them
```lua
data, str = Musician.Utils.ReadBytes(str, bytes)
```

**Arguments**
* **str** __(string)__
* **bytes** __(int)__

**Returns**
* **data** __(string)__ read bytes
* **str** __(string)__ new string

#### Musician.Utils.PackNumber
Pack an integer number into a string
```lua
data = Musician.Utils.PackNumber(num, bytes)
```

**Arguments**
* **num** __(int)__ integer to pack
* **bytes** __(int)__ number of bytes

**Returns**
* **data** __(string)__

#### Musician.Utils.UnpackNumber
Unpack a string into an integer number
```lua
num = Musician.Utils.UnpackNumber(data)
```

**Arguments**
* **data** __(string)__

**Returns**
* **num** __(int)__

#### Musician.Utils.Base64Decode
Decode base 64 string

Lua 5.1+ base64 v3.0 (c) 2009 by Alex Kloss <alexthkloss@web.de>

licensed under the terms of the LGPL2

http://lua-users.org/wiki/BaseSixtyFour
```lua
str = Musician.Utils.Base64Decode(data)
```

**Arguments**
* **data** __(string)__

**Returns**
* **str** __(string)__

#### Musician.Utils.PackTime
Pack a time or duration in seconds into a string
```lua
data = Musician.Utils.PackTime(seconds, bytes, fps)
```

**Arguments**
* **seconds** __(float)__
* **bytes** __(int)__ Number of bytes
* **fps** __(float)__ Precision in frames par second

**Returns**
* **data** __(string)__

#### Musician.Utils.UnpackTime
Unpack a string into a time or duration in seconds
```lua
seconds = Musician.Utils.UnpackTime(data, fps)
```

**Arguments**
* **data** __(string)__
* **fps** __(float)__ Precision in frames par second

**Returns**
* **seconds** __(float)__

#### Musician.Utils.PackPlayerGuid
Pack player GUID into a 6-byte string
```lua
data = Musician.Utils.PackPlayerGuid()
```

**Returns**
* **data** __(string)__

#### Musician.Utils.UnpackPlayerGuid
Unpack player GUID from string
```lua
guid = Musician.Utils.UnpackPlayerGuid(data)
```

**Arguments**
* **data** __(string)__

**Returns**
* **guid** __(string)__

#### Musician.Utils.PackPlayerPosition
Pack player position into a 18-byte chunk string
```lua
data = Musician.Utils.PackPlayerPosition()
```

**Returns**
* **data** __(string)__

#### Musician.Utils.UnpackPlayerPosition
Unpack player position from chunk string
```lua
posY, posX, posZ, instanceID, guid = Musician.Utils.UnpackPlayerPosition(str)
```

**Arguments**
* **str** __(string)__

**Returns**
* **posY** __(number)__
* **posX** __(number)__
* **posZ** __(number)__
* **instanceID** __(int)__
* **guid** __(string)__

#### Musician.Utils.FromHex
Convert hex string to string
```lua
str = Musician.Utils.FromHex(hex)
```

**Arguments**
* **hex** __(string)__

**Returns**
* **str** __(string)__

#### Musician.Utils.ToHex
Convert string to hex string
```lua
hex = Musician.Utils.ToHex(str)
```

**Arguments**
* **str** __(string)__

**Returns**
* **hex** __(string)__

#### Musician.Utils.GetInstrumentName
Return instrument name from its MIDI ID
```lua
instrumentName = Musician.Utils.GetInstrumentName(instrument, key)
```

**Arguments**
* **instrument** __(int)__
* **key** __(int)__

**Returns**
* **instrumentName** __(string)__ used as key in Musician.INSTRUMENTS

#### Musician.Utils.GetSoundFile
Get the path to a sound file for an instrument and a key.

Also returns the instrument data from Musician.INSTRUMENTS

and all other suitable sound file paths for randomization.
```lua
filePath, instrumentData, soundFiles = Musician.Utils.GetSoundFile(instrument, key)
```

**Arguments**
* **instrument** __(int)__ MIDI instrument index
* **key** __(int)__ MIDI key

**Returns**
* **filePath** __(string)__ file path to be played
* **instrumentData** __(table)__ from Musician.INSTRUMENTS
* **soundFiles** __(table)__ all suitable file paths for this instrument and note

#### Musician.Utils.SongIsPlaying
Return true if a song is actually playing and is audible
```lua
isPlaying = Musician.Utils.SongIsPlaying()
```

**Returns**
* **isPlaying** __(boolean)__

#### Musician.Utils.MuteGameMusic
Start or stop the actual game music if a song can actually be heard
```lua
Musician.Utils.MuteGameMusic(force)
```

**Arguments**
* **force** __(boolean)__

#### Musician.Utils.GetNormalizedRealmName
Return the normalized realm name the player belongs to

Safer than the standard GetNormalizedRealmName() that may return nil sometimes
```lua
realmName = Musician.Utils.GetNormalizedRealmName()
```

**Returns**
* **realmName** __(string)__

#### Musician.Utils.GetRealmLocale
Return the short locale code of the realm the player belongs to
```lua
locale = Musician.Utils.GetRealmLocale()
```

**Returns**
* **locale** __(string)__ 'en', 'fr' etc.

#### Musician.Utils.NormalizePlayerName
Return the normalized player name, including realm slug
```lua
normalizedPlayerName = Musician.Utils.NormalizePlayerName(playerName)
```

**Arguments**
* **playerName** __(string)__

**Returns**
* **normalizedPlayerName** __(string)__

#### Musician.Utils.SimplePlayerName
Return the simple player name, including the realm slug if needed
```lua
simpleName = Musician.Utils.SimplePlayerName(playerName)
```

**Arguments**
* **playerName** __(string)__

**Returns**
* **simpleName** __(string)__

#### Musician.Utils.PlayerRealm
Return the player realm slug
```lua
realmSlug = Musician.Utils.PlayerRealm(playerName)
```

**Arguments**
* **playerName** __(string)__

**Returns**
* **realmSlug** __(string)__

#### Musician.Utils.PlayerIsInGroup
Return true if the player is in my party or raid
```lua
isInMyGroup = Musician.Utils.PlayerIsInGroup(playerName)
```

**Arguments**
* **playerName** __(string)__

**Returns**
* **isInMyGroup** __(boolean)__

#### Musician.Utils.PlayerIsMyself
Return true if the provided player name is myself
```lua
isMyself = Musician.Utils.PlayerIsMyself(playerName)
```

**Arguments**
* **playerName** __(string)__

**Returns**
* **isMyself** __(boolean)__

#### Musician.Utils.PlayerIsOnSameRealm
Return true if the provided player name is on the same realm or connected realm as me
```lua
isOnSameRealm = Musician.Utils.PlayerIsOnSameRealm(playerName)
```

**Arguments**
* **playerName** __(string)__

**Returns**
* **isOnSameRealm** __(boolean)__

#### Musician.Utils.PlayerGuidIsVisible
Return true if the player whose GUID is provided is visible (loaded) by the game client
```lua
isVisible = Musician.Utils.PlayerGuidIsVisible(guid)
```

**Arguments**
* **guid** __(string)__

**Returns**
* **isVisible** __(boolean)__

#### Musician.Utils.GetPromoEmote
Return the "Player is playing music" emote with promo message
```lua
promoEmote = Musician.Utils.GetPromoEmote()
```

**Returns**
* **promoEmote** __(string)__

#### Musician.Utils.HasPromoEmote
Return true if the message contains the promo emote, in any language
```lua
hasPromoEmote, isFullPromoEmote = Musician.Utils.HasPromoEmote(message)
```

**Arguments**
* **message** __(string)__

**Returns**
* **hasPromoEmote** __(boolean)__
* **isFullPromoEmote** __(boolean)__ true if the emote contains the part invinting other players to install Musician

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
* **version** __(string)__

#### Musician.Utils.VersionCompare
Compare two version numbers
```lua
difference = Musician.Utils.VersionCompare(versionA, versionB)
```

**Arguments**
* **versionA** __(string)__
* **versionB** __(string)__

**Returns**
* **difference** __(number)__ 0 if A = B, 1 if A > B, -1 if A < B

#### Musician.Utils.PaddingZeros
Add padding zeros
```lua
formattedNumber = Musician.Utils.PaddingZeros(number, zeros)
```

**Arguments**
* **number** __(int)__
* **zeros** __(int)__

**Returns**
* **formattedNumber** __(string)__

#### Musician.Utils.FormatTime
Format time to mm:ss.ss format
```lua
formattedTime = Musician.Utils.FormatTime(time, simple)
```

**Arguments**
* **time** __(number)__
* **simple** __(boolean)__

**Returns**
* **formattedTime** __(string)__

#### Musician.Utils.ParseTime
Parse time in seconds from mm:ss.ss format
```lua
seconds = Musician.Utils.ParseTime(timestamp)
```

**Arguments**
* **timestamp** __(string)__

**Returns**
* **seconds** __(number)__

#### Musician.Utils.GetInstrumentData
Return instrument data for given MIDI key number
```lua
instrumentData = Musician.Utils.GetInstrumentData(instrumentName, key)
```

**Arguments**
* **instrumentName** __(string)__
* **key** __(int)__ MIDI key number

**Returns**
* **instrumentData** __(table)__ from Musician.INSTRUMENTS

#### Musician.Utils.GetSampleId
Return sample ID for note and instrument data
```lua
sampleId = Musician.Utils.GetSampleId(instrumentData, key)
```

**Arguments**
* **instrumentData** __(table)__ as returned by Musician.Utils.GetSoundFile()
* **key** __(int)__ MIDI key number

**Returns**
* **sampleId** __(string)__

#### Musician.Utils.PlayNote
Start playing a note

Returns true if sound will actually be played, sound handle and instrument data
```lua
willPlay, soundHandle, instrumentData = Musician.Utils.PlayNote(instrument, key)
```

**Arguments**
* **instrument** __(int)__ MIDI instrument
* **key** __(int)__

**Returns**
* **willPlay** __(boolean)__
* **soundHandle** __(int)__
* **instrumentData** __(table)__ from Musician.INSTRUMENTS

#### Musician.Utils.PreloadNote
Preload note
```lua
hasSample, preloadTime = Musician.Utils.PreloadNote(instrument, key)
```

**Arguments**
* **instrument** __(int)__
* **key** __(int)__

**Returns**
* **hasSample** __(boolean)__
* **preloadTime** __(number)__ in seconds

#### Musician.Utils.DeepCopy
Deep copy a table

http://lua-users.org/wiki/CopyTable
```lua
copy = Musician.Utils.DeepCopy(orig)
```

**Arguments**
* **orig** __(table)__

**Returns**
* **copy** __(table)__

#### Musician.Utils.DeepMerge
Deep merge two tables
```lua
merged = Musician.Utils.DeepMerge(merged, orig)
```

**Arguments**
* **merged** __(table)__
* **orig** __(table)__

**Returns**
* **merged** __(table)__

#### Musician.Utils.FlipTable
Flip a table
```lua
flipped = Musician.Utils.FlipTable(orig)
```

**Arguments**
* **orig** __(table)__

**Returns**
* **flipped** __(table)__

#### Musician.Utils.GetOs
Return operating system name
```lua
os = Musician.Utils.GetOs()
```

**Returns**
* **os** __(string)__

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
* **fontString** __(FontString)__
* **text** __(string)__

## Classes
### Musician.Song
### Musician.VolumeMeter

## Events
### Musician.Events.Frame
Fired at every screen refresh. OnUpdate functions can be attached to this event without needing to create a new frame.

**Arguments**
* **elapsed __(number)__** Time in seconds since last frame

### Musician.Events.RegistryReady
Fired when the player registry is ready to use.

### Musician.Events.CommChannelUpdate
Fired when the status of the communication channel has changed

**Arguments**
* **isConnected __(boolean)__** True when connected to the channel

### Musician.Events.CommSendAction
Fired when a communication action has been initiated

**Arguments**
* **action __(string)__** Action name, from Musician.Comm.action

### Musician.Events.CommSendActionComplete
Fired when a communication action has been completed

**Arguments**
* **action __(string)__** Action name, from Musician.Comm.action

### Musician.Events.SongPlay
Fired when a song starts playing

**Arguments**
* **song __(Musician.Song)__**

### Musician.Events.SongStop
Fired when a song stops playing

**Arguments**
* **song __(Musician.Song)__**

### Musician.Events.SongChunk
Fired when a song chunk has been received

**Arguments**
* **sender __(string)__** Player name
* **mode __(number)__** Song mode (Musician.Song.MODE_DURATION or Musician.Song.MODE_LIVE)
* **songId __(number)__**
* **chunkDuration __(number)__** in seconds
* **playtimeLeft __(number)__** in seconds
* **posY __(number)__** Player world position Y
* **posX __(number)__** Player world position X
* **posZ __(number)__** Player world position Z
* **instanceID __(number)__** Player instance ID
* **guid __(string)__** Player GUID

### Musician.Events.StreamStart
Fired when a song starts streaming

**Arguments**
* **song __(Musician.Song)__**

### Musician.Events.StreamStop
Fired when a song stops streaming

**Arguments**
* **song __(Musician.Song)__**

### Musician.Events.SongCursor
Fired when the song cursor position has changed

**Arguments**
* **song __(Musician.Song)__**

### Musician.Events.SongInstrumentChange
Fired when the instrument of a song track has changed in the song editor

**Arguments**
* **song __(Musician.Song)__**
* **track __(table)__** Track object of the song
* **midiId __(number)__** MIDI id of the instrument

### Musician.Events.NoteOn
Fired when a song note starts playing and is audible

**Arguments**
* **song __(Musician.Song)__**
* **track __(table)__** Track object of the song
* **key __(number)__** MIDI key of the note

### Musician.Events.NoteOff
Fired when a song note stops playing

**Arguments**
* **song __(Musician.Song)__**
* **track __(table)__** Track object of the song
* **key __(number)__** MIDI key of the note

### Musician.Events.VisualNoteOn
Fired when a song note starts playing, even when it's not audible (track muted, note dropped due to low polyphony etc.)

Used for visual feedback

**Arguments**
* **song __(Musician.Song)__**
* **track __(table)__** Track object of the song
* **key __(number)__** MIDI key of the note
* **play __(boolean)__** true when the note is audible

### Musician.Events.VisualNoteOff
Fired when a song note stops playing, even when it was not audible (track muted, note dropped due to low polyphony etc.)

Used for visual feedback

**Arguments**
* **song __(Musician.Song)__**
* **track __(table)__** Track object of the song
* **key __(number)__** MIDI key of the note

### Musician.Events.LiveNoteOn
Fired when a note on event is being sent in live mode

**Arguments**
* **key __(number)__** MIDI key of the note
* **layer __(number)__** Keyboard layer from Musician.KEYBOARD_LAYER
* **instrumentData __(table)__** Instrument data from Musician.INSTRUMENTS
* **isChordNote __(boolean)__** true when note is a power chord

### Musician.Events.LiveNoteOff
Fired when a note off event is being sent in live mode

**Arguments**
* **key __(number)__** MIDI key of the note
* **layer __(number)__** Keyboard layer from Musician.KEYBOARD_LAYER
* **isChordNote __(boolean)__** true when note is a power chord

### Musician.Events.NoteDropped
Fired when one or more note have been dropped due to a lack of polyphony during one frame while playing

**Arguments**
* **song __(Musician.Song)__**
* **totalDrops __(number)__** Total dropped notes since the song has been created
* **drops __(number)__** Number of notes dropped during the same frame

### Musician.Events.PreloadingProgress
Fired when the preloading process is making progress

**Arguments**
* **progress __(number)__** Progression between 0 and 1

### Musician.Events.PreloadingComplete
Fired when the preloading process is complete and all samples are now in disk cache

### Musician.Events.SongImportStart
Fired when the song importing process is starting

**Arguments**
* **song __(Musician.Song)__**

### Musician.Events.SongImportProgress
Fired when the song importing process is making progress

**Arguments**
* **song __(Musician.Song)__**
* **progress __(number)__** Progression between 0 and 1

### Musician.Events.SongImportComplete
Fired when the song importing process is complete, regardless if it failed or not

**Arguments**
* **song __(Musician.Song)__**

### Musician.Events.SongImportSucessful
Fired when the song importing process is complete successfully

**Arguments**
* **song __(Musician.Song)__**

### Musician.Events.SongImportFailed
Fired when the song importing process failed

**Arguments**
* **song __(Musician.Song)__**

### Musician.Events.SourceSongLoaded
Fired when the source song Musician.sourceSong has been successfully loaded

### Musician.Events.PromoEmote
Fired when a "promo" emote has been received and filtered in the chat

**Arguments**
* **isPromoEmoteSuccessful __(boolean)__** true if the music can be heard
* **msg __(string)__**
* **fullPlayerName __(string)__**
* **... __(string)__** Other arguments provided by ChatFrame_AddMessageEventFilter() (languageName, channelName...)

### Musician.Events.Bandwidth
Fired when bandwidth limit indicator has changed while streaming a song

**Arguments**
* **bandwidth __(number)__** Equals to 0 when < Musician.BANDWIDTH_LIMIT_MIN and > 1 when exceeding Musician.BANDWIDTH_LIMIT_MAX

### Musician.Events.BandPlay
Fired when a player of the party or raid starts playing a song as a band

**Arguments**
* **sender __(string)__** Player name
* **songCrc32 __(number)__** The song CRC32 that will play

### Musician.Events.BandStop
Fired when a player of the party or raid stops playing a song as a band

**Arguments**
* **sender __(string)__** Player name
* **songCrc32 __(number)__** The song CRC32 that will be stopped

### Musician.Events.BandPlayReady
Fired when a player of the party or raid is ready (or no longer ready) for band play

**Arguments**
* **player __(string)__** Player name
* **songCrc32 __(number)__** The song CRC32 the player has loaded
* **isReady __(boolean)__** Player is ready when true
* **eventPrefix __(string)__** Message prefix from Musician.Comm.event

### Musician.Events.BandReadyPlayersUpdated
Fired every time the list of players ready for band play should be updated

### Musician.Events.LiveBandSync
Fired when a player of the party or raid is synchronized (or no longer synchronized) for band play in live mode

**Arguments**
* **player __(string)__** Player name
* **isSynced __(boolean)__**

