Song links module

- [Functions](#functions)
  * [Musician.SongLinks:SendCommMessage](#musiciansonglinkssendcommmessage)
  * [Musician.SongLinks:SendIndexedCommMessage](#musiciansonglinkssendindexedcommmessage)
  * [Musician.SongLinks:RegisterBNetComm](#musiciansonglinksregisterbnetcomm)
  * [Musician.SongLinks:RegisterIndexedComm](#musiciansonglinksregisterindexedcomm)
  * [Musician.SongLinks:RegisterIndexedBNetComm](#musiciansonglinksregisterindexedbnetcomm)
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
  * [Musician.SongLinks.PreventChatCloseOnFocus](#musiciansonglinkspreventchatcloseonfocus)

# Functions
## Musician.SongLinks:SendCommMessage
Simplified version of AceComm's SendCommMessage that only supports short (not multipart) communication messages but supports Battle.net.
```lua
Musician.SongLinks:SendCommMessage(prefix, text, distribution, target, [prio], [callbackFn], [callbackArg])
```
**Arguments**
* **prefix** _(string)_ A printable character (\032-\255) classification of the message (typically AddonName or AddonNameEvent)
* **text** _(string)_ Data to send, nils (\000) not allowed. Any length.
* **distribution** _(string)_ Addon channel, e.g. "RAID", "GUILD", etc; see SendAddonMessage API
* **target** _(string)_ Destination for some distributions; see SendAddonMessage API or valid Battle.net game account ID
* **[prio]** _(string)_ OPTIONAL: ChatThrottleLib priority, "BULK", "NORMAL" or "ALERT". Defaults to "NORMAL".
* **[callbackFn]** _(function)_ OPTIONAL: callback function to be called as each chunk is sent. receives 3 args: the user supplied arg (see next), the number of bytes sent so far, and the number of bytes total to send.
* **[callbackArg]** _(any)_ : OPTIONAL: first arg to the callback function. nil will be passed if not specified.

## Musician.SongLinks:SendIndexedCommMessage
Alternative to AceComm's SendCommMessage() to support Battle.net and avoid problems when the chunks are received in the wrong order.
```lua
Musician.SongLinks:SendIndexedCommMessage(prefix, text, distribution, target, [prio], [callbackFn], [callbackArg])
```
**Arguments**
* **prefix** _(string)_ A printable character (\032-\255) classification of the message (typically AddonName or AddonNameEvent)
* **text** _(string)_ Data to send, nils (\000) not allowed. Any length.
* **distribution** _(string)_ Addon channel, e.g. "RAID", "GUILD", etc; see SendAddonMessage API
* **target** _(string)_ Destination for some distributions; see SendAddonMessage API or valid Battle.net game account ID
* **[prio]** _(string)_ OPTIONAL: ChatThrottleLib priority, "BULK", "NORMAL" or "ALERT". Defaults to "NORMAL".
* **[callbackFn]** _(function)_ OPTIONAL: callback function to be called as each chunk is sent. receives 3 args: the user supplied arg (see next), the number of bytes sent so far, and the number of bytes total to send.
* **[callbackArg]** _(any)_ : OPTIONAL: first arg to the callback function. nil will be passed if not specified.

## Musician.SongLinks:RegisterBNetComm
Handler for short (not multipart) Battle.net messages, similar to AceComm's RegisterComm().
```lua
Musician.SongLinks:RegisterBNetComm(prefix, method)
```
**Arguments**
* **prefix** _(string)_ A printable character (\032-\255) classification of the message (typically AddonName or AddonNameEvent), max 16 characters
* **method** _(function)_ Callback to call on message reception: Function reference, or method name (string) to call on self. Defaults to "OnCommReceived"

## Musician.SongLinks:RegisterIndexedComm
Same as AceComm's RegisterComm but for multipart communication message with indexed chunks. Supports Battle.net messages.
```lua
Musician.SongLinks:RegisterIndexedComm(prefix, method, [isBnet])
```
**Arguments**
* **prefix** _(string)_ A printable character (\032-\255) classification of the message (typically AddonName or AddonNameEvent), max 16 characters
* **method** _(function)_ Callback to call on message reception: Function reference, or method name (string) to call on self. Defaults to "OnCommReceived"
* **[isBnet]** _(boolean)_ Register Battle.net messages when true

## Musician.SongLinks:RegisterIndexedBNetComm
Same as RegisterIndexedComm but for Battle.net messages only.
```lua
Musician.SongLinks:RegisterIndexedBNetComm(prefix, method)
```
**Arguments**
* **prefix** _(string)_ A printable character (\032-\255) classification of the message (typically AddonName or AddonNameEvent), max 16 characters
* **method** _(function)_ Callback to call on message reception: Function reference, or method name (string) to call on self. Defaults to "OnCommReceived"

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

## Musician.SongLinks.PreventChatCloseOnFocus
Prevent the chat edit box from closing when the button is clicked.
```lua
Musician.SongLinks.PreventChatCloseOnFocus(button)
```
**Arguments**
* **button** _(Button)_

