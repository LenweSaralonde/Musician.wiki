Communication module

- [Functions](#functions)
  * [Musician.Comm.UseCommChannel](#musiciancommusecommchannel)
  * [Musician.Comm.Init](#musiciancomminit)
  * [Musician.Comm.JoinChannel](#musiciancommjoinchannel)
  * [Musician.Comm.GetGroupChatType](#musiciancommgetgroupchattype)
  * [Musician.Comm.BroadcastCommMessage](#musiciancommbroadcastcommmessage)
  * [Musician.Comm.GetChannel](#musiciancommgetchannel)
  * [Musician.Comm.ChannelIsReady](#musiciancommchannelisready)
  * [Musician.Comm.InChatMessagingLockdown](#musiciancomminchatmessaginglockdown)
  * [Musician.Comm.CanBroadcast](#musiciancommcanbroadcast)
  * [Musician.Comm.CanPlay](#musiciancommcanplay)
  * [Musician.Comm.PlaySong](#musiciancommplaysong)
  * [Musician.Comm.TogglePlaySong](#musiciancommtoggleplaysong)
  * [Musician.Comm.StreamSongChunk](#musiciancommstreamsongchunk)
  * [Musician.Comm.StreamCompressedSongChunk](#musiciancommstreamcompressedsongchunk)
  * [Musician.Comm.GetBandwidthColor](#musiciancommgetbandwidthcolor)
  * [Musician.Comm.ProcessChunk](#musiciancommprocesschunk)
  * [Musician.Comm.OnChunk](#musiciancommonchunk)
  * [Musician.Comm.StopSong](#musiciancommstopsong)
  * [Musician.Comm.IsSongPlaying](#musiciancommissongplaying)
  * [Musician.Comm.OnStopSong](#musiciancommonstopsong)
  * [Musician.Comm.GetReadyBandPlayers](#musiciancommgetreadybandplayers)
  * [Musician.Comm.OnGroupJoined](#musiciancommongroupjoined)
  * [Musician.Comm.QueryBandReady](#musiciancommquerybandready)
  * [Musician.Comm.OnBandReadyQuery](#musiciancommonbandreadyquery)
  * [Musician.Comm.OnGroupLeft](#musiciancommongroupleft)
  * [Musician.Comm.OnRosterUpdate](#musiciancommonrosterupdate)
  * [Musician.Comm.GetCurrentSongCrc32](#musiciancommgetcurrentsongcrc32)
  * [Musician.Comm.UpdateCurrentSongCrc32](#musiciancommupdatecurrentsongcrc32)
  * [Musician.Comm.OnSongLoaded](#musiciancommonsongloaded)
  * [Musician.Comm.IsBandPlayReady](#musiciancommisbandplayready)
  * [Musician.Comm.ToggleBandPlayReady](#musiciancommtogglebandplayready)
  * [Musician.Comm.SetBandPlayReady](#musiciancommsetbandplayready)
  * [Musician.Comm.OnBandPlayReady](#musiciancommonbandplayready)
  * [Musician.Comm.PlaySongBand](#musiciancommplaysongband)
  * [Musician.Comm.OnBandPlay](#musiciancommonbandplay)
  * [Musician.Comm.StopSongBand](#musiciancommstopsongband)
  * [Musician.Comm.OnBandStop](#musiciancommonbandstop)
  * [Musician.Comm.OnSongPlay](#musiciancommonsongplay)
  * [Musician.Comm.OnSongStop](#musiciancommonsongstop)
  * [Musician.Comm.OnDead](#musiciancommondead)

# Functions
## Musician.Comm.UseCommChannel
Indicates whenever the communication channel should be used.

@return (boolean)
```lua
Musician.Comm.UseCommChannel()
```

## Musician.Comm.Init
Initialize communication
```lua
Musician.Comm.Init()
```

## Musician.Comm.JoinChannel
Join the communication channel and keep it joined
```lua
Musician.Comm.JoinChannel()
```

## Musician.Comm.GetGroupChatType
Return communication chat type for group
```lua
chatType = Musician.Comm.GetGroupChatType()
```

**Returns**
* **chatType** _(string)_

## Musician.Comm.BroadcastCommMessage
Broadcast communication message using appropriate channels
```lua
Musician.Comm.BroadcastCommMessage(message, type, groupType)
```
**Arguments**
* **message** _(string)_
* **type** _(string)_
* **groupType** _(string)_ _(optional)_

## Musician.Comm.GetChannel
Return the communication channel ID
```lua
channelId = Musician.Comm.GetChannel()
```

**Returns**
* **channelId** _(string)_

## Musician.Comm.ChannelIsReady
Return true if the communication channel is ready
```lua
isReady = Musician.Comm.ChannelIsReady()
```

**Returns**
* **isReady** _(boolean)_

## Musician.Comm.InChatMessagingLockdown
Return true if the game is in messaging lockdown (ie during a boss fight in a dungeon)
```lua
inLockdown = Musician.Comm.InChatMessagingLockdown()
```

**Returns**
* **inLockdown** _(boolean)_

## Musician.Comm.CanBroadcast
Return true if the player can broadcast via the channel or the group chat
```lua
canBroadcast = Musician.Comm.CanBroadcast()
```

**Returns**
* **canBroadcast** _(boolean)_

## Musician.Comm.CanPlay
Return true if the player can play music
```lua
canPlay = Musician.Comm.CanPlay()
```

**Returns**
* **canPlay** _(boolean)_

## Musician.Comm.PlaySong
Play song
```lua
success = Musician.Comm.PlaySong(sendPromoEmote)
```
**Arguments**
* **sendPromoEmote** _(boolean)_ Send the promo emote. Requires a hardware event. _(default=false)_

**Returns**
* **success** _(boolean)_

## Musician.Comm.TogglePlaySong
Toggle play song
```lua
Musician.Comm.TogglePlaySong()
```

## Musician.Comm.StreamSongChunk
Stream a packed song chunk
```lua
Musician.Comm.StreamSongChunk(packedChunk)
```
**Arguments**
* **packedChunk** _(string)_

## Musician.Comm.StreamCompressedSongChunk
Stream a compressed song chunk
```lua
success = Musician.Comm.StreamCompressedSongChunk(compressedChunk)
```
**Arguments**
* **compressedChunk** _(string)_

**Returns**
* **success** _(boolean)_

## Musician.Comm.GetBandwidthColor
Get bandwidth color
```lua
r, g, b = Musician.Comm.GetBandwidthColor(bandwidth, blink)
```
**Arguments**
* **bandwidth** _(number)_
* **blink** _(boolean)_

**Returns**
* **r** _(number)_
* **g** _(number)_
* **b** _(number)_

## Musician.Comm.ProcessChunk
Process a packed chunk
```lua
Musician.Comm.ProcessChunk(packedChunk, sender)
```
**Arguments**
* **packedChunk** _(string)_
* **sender** _(string)_

## Musician.Comm.OnChunk
Receive compressed chunk
```lua
Musician.Comm.OnChunk()
```

## Musician.Comm.StopSong
Stop song
```lua
success = Musician.Comm.StopSong()
```

**Returns**
* **success** _(boolean)_

## Musician.Comm.IsSongPlaying
Indicate if the player song is playing
```lua
isSongPlaying = Musician.Comm.IsSongPlaying()
```

**Returns**
* **isSongPlaying** _(boolean)_

## Musician.Comm.OnStopSong
Stop a song
```lua
Musician.Comm.OnStopSong()
```

## Musician.Comm.GetReadyBandPlayers
Return the list of ready band players for the current source song
```lua
readyPlayers = Musician.Comm.GetReadyBandPlayers()
```

**Returns**
* **readyPlayers** _(table)_

## Musician.Comm.OnGroupJoined
OnGroupJoined
```lua
Musician.Comm.OnGroupJoined()
```

## Musician.Comm.QueryBandReady
QueryBandReady
```lua
Musician.Comm.QueryBandReady()
```

## Musician.Comm.OnBandReadyQuery
OnBandReadyQuery
```lua
Musician.Comm.OnBandReadyQuery()
```

## Musician.Comm.OnGroupLeft
OnGroupLeft
```lua
Musician.Comm.OnGroupLeft()
```

## Musician.Comm.OnRosterUpdate
OnRosterUpdate
```lua
Musician.Comm.OnRosterUpdate()
```

## Musician.Comm.GetCurrentSongCrc32
Return current song CRC32
```lua
songCrc32 = Musician.Comm.GetCurrentSongCrc32()
```

**Returns**
* **songCrc32** _(number)_

## Musician.Comm.UpdateCurrentSongCrc32
Update current song CRC32
```lua
Musician.Comm.UpdateCurrentSongCrc32(songCrc32)
```
**Arguments**
* **songCrc32** _(number)_

## Musician.Comm.OnSongLoaded
OnSongLoaded
```lua
Musician.Comm.OnSongLoaded()
```

## Musician.Comm.IsBandPlayReady
Indicate if the player is ready for band play
```lua
isBandPlayReady = Musician.Comm.IsBandPlayReady()
```

**Returns**
* **isBandPlayReady** _(boolean)_

## Musician.Comm.ToggleBandPlayReady
Toggle band play ready
```lua
Musician.Comm.ToggleBandPlayReady()
```

## Musician.Comm.SetBandPlayReady
Set band play ready
```lua
success = Musician.Comm.SetBandPlayReady(isReady)
```
**Arguments**
* **isReady** _(boolean)_

**Returns**
* **success** _(boolean)_

## Musician.Comm.OnBandPlayReady
Receive band ready or not ready message
```lua
Musician.Comm.OnBandPlayReady()
```

## Musician.Comm.PlaySongBand
Play song as a band
```lua
success = Musician.Comm.PlaySongBand(sendPromoEmote)
```
**Arguments**
* **sendPromoEmote** _(boolean)_ Send the promo emote. Requires a hardware event. _(default=false)_

**Returns**
* **success** _(boolean)_

## Musician.Comm.OnBandPlay
OnBandPlay
```lua
Musician.Comm.OnBandPlay()
```

## Musician.Comm.StopSongBand
Stop song as a band
```lua
success = Musician.Comm.StopSongBand()
```

**Returns**
* **success** _(boolean)_

## Musician.Comm.OnBandStop
OnBandStop
```lua
Musician.Comm.OnBandStop()
```

## Musician.Comm.OnSongPlay
OnSongPlay
```lua
Musician.Comm.OnSongPlay()
```

## Musician.Comm.OnSongStop
OnSongStop
```lua
Musician.Comm.OnSongStop()
```

## Musician.Comm.OnDead
OnDead

Stop music when dead
```lua
Musician.Comm.OnDead()
```

