Song links module

- [Functions](#functions)
  * [Musician.SongLinks.Init](#musiciansonglinksinit)
  * [Musician.SongLinks.NormalizeTitleForLinks](#musiciansonglinksnormalizetitleforlinks)
  * [Musician.SongLinks.GetHyperlink](#musiciansonglinksgethyperlink)
  * [Musician.SongLinks.GetChatLink](#musiciansonglinksgetchatlink)
  * [Musician.SongLinks.HyperlinksToChatLinks](#musiciansonglinkshyperlinkstochatlinks)
  * [Musician.SongLinks.ChatLinksToHyperlinks](#musiciansonglinkschatlinkstohyperlinks)
  * [Musician.SongLinks.ChatLinksToChatBubble](#musiciansonglinkschatlinkstochatbubble)
  * [Musician.SongLinks.OnChatBubbleMsg](#musiciansonglinksonchatbubblemsg)
  * [Musician.SongLinks.AddSong](#musiciansonglinksaddsong)
  * [Musician.SongLinks.AddSongData](#musiciansonglinksaddsongdata)
  * [Musician.SongLinks.GetRequestingSong](#musiciansonglinksgetrequestingsong)
  * [Musician.SongLinks.RequestSong](#musiciansonglinksrequestsong)
  * [Musician.SongLinks.RemoveRequest](#musiciansonglinksremoverequest)
  * [Musician.SongLinks.CancelRequest](#musiciansonglinkscancelrequest)
  * [Musician.SongLinks.OnRequestSong](#musiciansonglinksonrequestsong)
  * [Musician.SongLinks.OnSongError](#musiciansonglinksonsongerror)
  * [Musician.SongLinks.SendSong](#musiciansonglinkssendsong)
  * [Musician.SongLinks.SendSongData](#musiciansonglinkssendsongdata)
  * [Musician.SongLinks.OnSongData](#musiciansonglinksonsongdata)
  * [Musician.SongLinks.OnSongImportProgress](#musiciansonglinksonsongimportprogress)
  * [Musician.SongLinks.OnSongReceived](#musiciansonglinksonsongreceived)

# Functions
## Musician.SongLinks.Init
Initialize song links
```lua
Musician.SongLinks.Init()
```

## Musician.SongLinks.NormalizeTitleForLinks
Normalize song title for links
```lua
normalizedTitle = Musician.SongLinks.NormalizeTitleForLinks(title)
```
**Arguments**
* **title** _(string)_

**Returns**
* **normalizedTitle** _(string)_

## Musician.SongLinks.GetHyperlink
Format song hyperlink
```lua
link = Musician.SongLinks.GetHyperlink(title, playerName)
```
**Arguments**
* **title** _(string)_
* **playerName** _(string)_ _(optional)_

**Returns**
* **link** _(string)_

## Musician.SongLinks.GetChatLink
Format song link for chat
```lua
link = Musician.SongLinks.GetChatLink(title, playerName)
```
**Arguments**
* **title** _(string)_
* **playerName** _(string)_ _(optional)_

**Returns**
* **link** _(string)_

## Musician.SongLinks.HyperlinksToChatLinks
Convert hyperlinks into text links for sending in the chat
```lua
msg = Musician.SongLinks.HyperlinksToChatLinks(text)
```
**Arguments**
* **text** _(string)_

**Returns**
* **msg** _(string)_

## Musician.SongLinks.ChatLinksToHyperlinks
Convert chat text links into hyperlinks
```lua
text = Musician.SongLinks.ChatLinksToHyperlinks(msg, playerName)
```
**Arguments**
* **msg** _(string)_
* **playerName** _(string)_ _(optional)_

**Returns**
* **text** _(string)_

## Musician.SongLinks.ChatLinksToChatBubble
Convert chat links for chat bubbles
```lua
text = Musician.SongLinks.ChatLinksToChatBubble(msg)
```
**Arguments**
* **msg** _(string)_

**Returns**
* **text** _(string)_

## Musician.SongLinks.OnChatBubbleMsg
OnChatBubbleMsg

Replace chat links in chat bubbles
```lua
Musician.SongLinks.OnChatBubbleMsg()
```

## Musician.SongLinks.AddSong
Export and add song for sharing
```lua
Musician.SongLinks.AddSong(song, title, onComplete)
```
**Arguments**
* **song** _(Musician.Song)_
* **title** _(string)_ _(optional)_
* **onComplete** _(function)_ _(optional)_

## Musician.SongLinks.AddSongData
Add song data for sharing
```lua
Musician.SongLinks.AddSongData(songData, title)
```
**Arguments**
* **songData** _(string)_
* **title** _(string)_

## Musician.SongLinks.GetRequestingSong
Returns requestedSong data for the player
```lua
requestedSong = Musician.SongLinks.GetRequestingSong(playerName)
```
**Arguments**
* **playerName** _(string)_

**Returns**
* **requestedSong** _(table)_

## Musician.SongLinks.RequestSong
Request a song for download to a player
```lua
Musician.SongLinks.RequestSong(title, playerName, dataOnly, context)
```
**Arguments**
* **title** _(string)_
* **playerName** _(string)_
* **dataOnly** _(boolean)_ _(default=false)_
* **context** _(table)_ Reference to the module that initiated the song request. _(optional)_

## Musician.SongLinks.RemoveRequest
Remove a song download request
```lua
Musician.SongLinks.RemoveRequest(playerName)
```
**Arguments**
* **playerName** _(string)_

## Musician.SongLinks.CancelRequest
Cancel a song download request
```lua
Musician.SongLinks.CancelRequest(playerName)
```
**Arguments**
* **playerName** _(string)_

## Musician.SongLinks.OnRequestSong
OnRequestSong
```lua
Musician.SongLinks.OnRequestSong()
```

## Musician.SongLinks.OnSongError
OnSongError
```lua
Musician.SongLinks.OnSongError()
```

## Musician.SongLinks.SendSong
Send song to another player by title
```lua
Musician.SongLinks.SendSong(title, playerName)
```
**Arguments**
* **title** _(string)_
* **playerName** _(string)_

## Musician.SongLinks.SendSongData
Send song data to another player
```lua
Musician.SongLinks.SendSongData(title, playerName, songData)
```
**Arguments**
* **title** _(string)_
* **playerName** _(string)_
* **songData** _(string)_

## Musician.SongLinks.OnSongData
OnSongData

Notify download progression
```lua
Musician.SongLinks.OnSongData()
```

## Musician.SongLinks.OnSongImportProgress
OnSongImportProgress

Notify import progression
```lua
Musician.SongLinks.OnSongImportProgress()
```

## Musician.SongLinks.OnSongReceived
OnSongReceived

Song data has been received
```lua
Musician.SongLinks.OnSongReceived()
```

