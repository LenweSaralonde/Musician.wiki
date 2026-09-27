Utility functions

- [Functions](#functions)
  * [Musician.Utils.Print](#musicianutilsprint)
  * [Musician.Utils.Debug](#musicianutilsdebug)
  * [Musician.Utils.PrintError](#musicianutilsprinterror)
  * [Musician.Utils.Error](#musicianutilserror)
  * [Musician.Utils.Popup](#musicianutilspopup)
  * [Musician.Utils.Highlight](#musicianutilshighlight)
  * [Musician.Utils.RemoveHighlight](#musicianutilsremovehighlight)
  * [Musician.Utils.GetColorCode](#musicianutilsgetcolorcode)
  * [Musician.Utils.FormatText](#musicianutilsformattext)
  * [Musician.Utils.GetLink](#musicianutilsgetlink)
  * [Musician.Utils.RemoveLinks](#musicianutilsremovelinks)
  * [Musician.Utils.GetPlayerLink](#musicianutilsgetplayerlink)
  * [Musician.Utils.GetUrlLink](#musicianutilsgeturllink)
  * [Musician.Utils.GetFullPlayerName](#musicianutilsgetfullplayername)
  * [Musician.Utils.FormatPlayerName](#musicianutilsformatplayername)
  * [Musician.Utils.IsBattleNetID](#musicianutilsisbattlenetid)
  * [Musician.Utils.GetBattleNetAccountID](#musicianutilsgetbattlenetaccountid)
  * [Musician.Utils.GetBattleNetAccount](#musicianutilsgetbattlenetaccount)
  * [Musician.Utils.GetBattleNetGameAccount](#musicianutilsgetbattlenetgameaccount)
  * [Musician.Utils.GetBattleNetGameAccounts](#musicianutilsgetbattlenetgameaccounts)
  * [Musician.Utils.IsBattleNetGameAccountOnline](#musicianutilsisbattlenetgameaccountonline)
  * [Musician.Utils.GetChatIcon](#musicianutilsgetchaticon)
  * [Musician.Utils.GetPlayerPosition](#musicianutilsgetplayerposition)
  * [Musician.Utils.DisplayEmote](#musicianutilsdisplayemote)
  * [Musician.Utils.RemoveChatMessage](#musicianutilsremovechatmessage)
  * [Musician.Utils.PackNumber](#musicianutilspacknumber)
  * [Musician.Utils.UnpackNumber](#musicianutilsunpacknumber)
  * [Musician.Utils.PackTime](#musicianutilspacktime)
  * [Musician.Utils.UnpackTime](#musicianutilsunpacktime)
  * [Musician.Utils.PackPlayerGuid](#musicianutilspackplayerguid)
  * [Musician.Utils.UnpackPlayerGuid](#musicianutilsunpackplayerguid)
  * [Musician.Utils.PackPlayerPosition](#musicianutilspackplayerposition)
  * [Musician.Utils.UnpackPlayerPosition](#musicianutilsunpackplayerposition)
  * [Musician.Utils.FromHex](#musicianutilsfromhex)
  * [Musician.Utils.ToHex](#musicianutilstohex)
  * [Musician.Utils.SongIsPlaying](#musicianutilssongisplaying)
  * [Musician.Utils.MuteGameMusic](#musicianutilsmutegamemusic)
  * [Musician.Utils.SetInstrumentToysMuted](#musicianutilssetinstrumenttoysmuted)
  * [Musician.Utils.GetMaxPolyphony](#musicianutilsgetmaxpolyphony)
  * [Musician.Utils.GetSoundCacheSize](#musicianutilsgetsoundcachesize)
  * [Musician.Utils.GetCurrentAudioSettings](#musicianutilsgetcurrentaudiosettings)
  * [Musician.Utils.GetNewAudioSettings](#musicianutilsgetnewaudiosettings)
  * [Musician.Utils.UpdateAudioSettings](#musicianutilsupdateaudiosettings)
  * [Musician.Utils.AdjustAudioSettings](#musicianutilsadjustaudiosettings)
  * [Musician.Utils.GetNormalizedRealmName](#musicianutilsgetnormalizedrealmname)
  * [Musician.Utils.GetRealmLocale](#musicianutilsgetrealmlocale)
  * [Musician.Utils.NormalizePlayerName](#musicianutilsnormalizeplayername)
  * [Musician.Utils.NormalizeSongName](#musicianutilsnormalizesongname)
  * [Musician.Utils.SimplePlayerName](#musicianutilssimpleplayername)
  * [Musician.Utils.PlayerRealm](#musicianutilsplayerrealm)
  * [Musician.Utils.PlayerIsInGroup](#musicianutilsplayerisingroup)
  * [Musician.Utils.PlayerIsMyself](#musicianutilsplayerismyself)
  * [Musician.Utils.PlayerIsOnSameRealm](#musicianutilsplayerisonsamerealm)
  * [Musician.Utils.GetUnitName](#musicianutilsgetunitname)
  * [Musician.Utils.Ellipsis](#musicianutilsellipsis)
  * [Musician.Utils.GetMsg](#musicianutilsgetmsg)
  * [Musician.Utils.GetPromoEmote](#musicianutilsgetpromoemote)
  * [Musician.Utils.HasPromoEmote](#musicianutilshaspromoemote)
  * [Musician.Utils.ResetFullPromoEmoteCooldown](#musicianutilsresetfullpromoemotecooldown)
  * [Musician.Utils.OverrideNextFullPromoEmote](#musicianutilsoverridenextfullpromoemote)
  * [Musician.Utils.SendPromoEmote](#musicianutilssendpromoemote)
  * [Musician.Utils.GetVersionText](#musicianutilsgetversiontext)
  * [Musician.Utils.VersionCompare](#musicianutilsversioncompare)
  * [Musician.Utils.PaddingZeros](#musicianutilspaddingzeros)
  * [Musician.Utils.FormatTime](#musicianutilsformattime)
  * [Musician.Utils.ParseTime](#musicianutilsparsetime)
  * [Musician.Utils.ShallowCopy](#musicianutilsshallowcopy)
  * [Musician.Utils.DeepCopy](#musicianutilsdeepcopy)
  * [Musician.Utils.DeepMerge](#musicianutilsdeepmerge)
  * [Musician.Utils.FlipTable](#musicianutilsfliptable)
  * [Musician.Utils.IsMainlineWoW](#musicianutilsismainlinewow)
  * [Musician.Utils.GetOs](#musicianutilsgetos)
  * [Musician.Utils.EasyMenu](#musicianutilseasymenu)
  * [Musician.Utils.EasyMenu_Initialize](#musicianutilseasymenu-initialize)
  * [Musician.Utils.GetDropDownList](#musicianutilsgetdropdownlist)
  * [Musician.Utils.SetFontStringTextFixedSize](#musicianutilssetfontstringtextfixedsize)
  * [Musician.Utils.GetByteReader](#musicianutilsgetbytereader)
  * [Musician.Utils.ForEach](#musicianutilsforeach)
  * [Musician.Utils.GetRandomArgument](#musicianutilsgetrandomargument)
  * [Musician.Utils.CheckModuleDependencies](#musicianutilscheckmoduledependencies)

# Functions
## Musician.Utils.Print
Display a message in the console
```lua
Musician.Utils.Print(msg)
```
**Arguments**
* **msg** _(string)_

## Musician.Utils.Debug
Print debug stuff in the console
```lua
Musician.Utils.Debug(module, ...)
```
**Arguments**
* **module** _(string)_
* **...** _(string)_

## Musician.Utils.PrintError
Display an error message in the console
```lua
Musician.Utils.PrintError(msg)
```
**Arguments**
* **msg** _(string)_

## Musician.Utils.Error
Display an error message in a popup
```lua
Musician.Utils.Error(msg)
```
**Arguments**
* **msg** _(string)_

## Musician.Utils.Popup
Display a message in a popup
```lua
Musician.Utils.Popup(msg, callback, force)
```
**Arguments**
* **msg** _(string)_
* **callback** _(function)_
* **force** _(boolean)_

## Musician.Utils.Highlight
Highlight text
```lua
highlightedText = Musician.Utils.Highlight(text, color)
```
**Arguments**
* **text** _(string)_
* **color** _(string|Color)_

**Returns**
* **highlightedText** _(string)_

## Musician.Utils.RemoveHighlight
Remove text coloring
```lua
text = Musician.Utils.RemoveHighlight(highlightedText)
```
**Arguments**
* **highlightedText** _(string)_

**Returns**
* **text** _(string)_

## Musician.Utils.GetColorCode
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

## Musician.Utils.FormatText
Format text, adding highlights etc.
```lua
formattedText = Musician.Utils.FormatText(text)
```
**Arguments**
* **text** _(string)_

**Returns**
* **formattedText** _(string)_

## Musician.Utils.GetLink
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

## Musician.Utils.RemoveLinks
Remove hyperlinks from text
```lua
text = Musician.Utils.RemoveLinks(textWithLinks)
```
**Arguments**
* **textWithLinks** _(string)_

**Returns**
* **text** _(string)_

## Musician.Utils.GetPlayerLink
Get player hyperlink
```lua
playerLink = Musician.Utils.GetPlayerLink(player)
```
**Arguments**
* **player** _(string)_

**Returns**
* **playerLink** _(string)_

## Musician.Utils.GetUrlLink
Get URL hyperlink
```lua
urlLink = Musician.Utils.GetUrlLink(url)
```
**Arguments**
* **url** _(string)_

**Returns**
* **urlLink** _(string)_

## Musician.Utils.GetFullPlayerName
Get player full name with realm slug or Battle.net account name if a Battle.net game account ID is provided.
```lua
fullPlayerName = Musician.Utils.GetFullPlayerName(playerOrGameAccountID)
```
**Arguments**
* **playerOrGameAccountID** _(string|number)_

**Returns**
* **fullPlayerName** _(string)_

## Musician.Utils.FormatPlayerName
Get player name for display
```lua
formattedPlayerName = Musician.Utils.FormatPlayerName(player)
```
**Arguments**
* **player** _(string)_

**Returns**
* **formattedPlayerName** _(string)_

## Musician.Utils.IsBattleNetID
Return true when the provided player name is a Battle.net account ID or Battle.net game account ID.
```lua
isBattleNetID = Musician.Utils.IsBattleNetID(playerName)
```
**Arguments**
* **playerName** _(string|number)_

**Returns**
* **isBattleNetID** _(boolean)_

## Musician.Utils.GetBattleNetAccountID
Get the Battle.net account ID from the Battle.net game account ID.
```lua
accountID = Musician.Utils.GetBattleNetAccountID(gameAccountID)
```
**Arguments**
* **gameAccountID** _(number)_

**Returns**
* **accountID** _(number)_

## Musician.Utils.GetBattleNetAccount
Get Battle.net account info for provided Battle.net account ID.
```lua
accountInfo = Musician.Utils.GetBattleNetAccount(accountID)
```
**Arguments**
* **accountID** _(number)_

**Returns**
* **accountInfo** _(table)_

## Musician.Utils.GetBattleNetGameAccount
Get Battle.net WoW game account info for provided Battle.net game account ID.
```lua
gameAccountInfo = Musician.Utils.GetBattleNetGameAccount(gameAccountID)
```
**Arguments**
* **gameAccountID** _(number)_

**Returns**
* **gameAccountInfo** _(table)_

## Musician.Utils.GetBattleNetGameAccounts
Get WoW game accounts info for provided Battle.net account ID.
```lua
gameAccountsInfo = Musician.Utils.GetBattleNetGameAccounts(accountID)
```
**Arguments**
* **accountID** _(number)_

**Returns**
* **gameAccountsInfo** _(table)_

## Musician.Utils.IsBattleNetGameAccountOnline
Indicates whenever the provided Battle.net game account ID is online
```lua
isOnline = Musician.Utils.IsBattleNetGameAccountOnline(gameAccountID)
```
**Arguments**
* **gameAccountID** _(number)_

**Returns**
* **isOnline** _(boolean)_

## Musician.Utils.GetChatIcon
Return the code to insert an icon in a chat message or a text string
```lua
chatIcon = Musician.Utils.GetChatIcon(path, r, g, b)
```
**Arguments**
* **path** _(string)_
* **r** _(number)_ 0-1 _(default=0)_
* **g** _(number)_ 0-1 _(default=0)_
* **b** _(number)_ 0-1 _(default=0)_

**Returns**
* **chatIcon** _(string)_

## Musician.Utils.GetPlayerPosition
Get the player position in the 3D world
```lua
posY, posX, posZ, instanceID = Musician.Utils.GetPlayerPosition()
```

**Returns**
* **posY** _(number)_
* **posX** _(number)_
* **posZ** _(number)_ Always 0
* **instanceID** _(number)_

## Musician.Utils.DisplayEmote
Display a faked emote
```lua
Musician.Utils.DisplayEmote(player, playerGUID, message)
```
**Arguments**
* **player** _(string)_
* **playerGUID** _(string)_
* **message** _(string)_

## Musician.Utils.RemoveChatMessage
Remove a chat message by its line ID
```lua
Musician.Utils.RemoveChatMessage(lineID)
```
**Arguments**
* **lineID** _(int)_

## Musician.Utils.PackNumber
Pack an integer number into a string
```lua
data = Musician.Utils.PackNumber(num, bytes)
```
**Arguments**
* **num** _(int)_ integer to pack
* **bytes** _(int)_ number of bytes

**Returns**
* **data** _(string)_

## Musician.Utils.UnpackNumber
Unpack a string into an integer number
```lua
num = Musician.Utils.UnpackNumber(data)
```
**Arguments**
* **data** _(string)_

**Returns**
* **num** _(int)_

## Musician.Utils.PackTime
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

## Musician.Utils.UnpackTime
Unpack a string into a time or duration in seconds
```lua
seconds = Musician.Utils.UnpackTime(data, fps)
```
**Arguments**
* **data** _(string)_
* **fps** _(float)_ Precision in frames par second

**Returns**
* **seconds** _(float)_

## Musician.Utils.PackPlayerGuid
Pack player GUID into a 6-byte string
```lua
data = Musician.Utils.PackPlayerGuid()
```

**Returns**
* **data** _(string)_

## Musician.Utils.UnpackPlayerGuid
Unpack player GUID from string
```lua
guid = Musician.Utils.UnpackPlayerGuid(str)
```
**Arguments**
* **str** _(string)_

**Returns**
* **guid** _(string)_

## Musician.Utils.PackPlayerPosition
Pack player position into a 18-byte chunk string
```lua
data = Musician.Utils.PackPlayerPosition()
```

**Returns**
* **data** _(string)_

## Musician.Utils.UnpackPlayerPosition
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

## Musician.Utils.FromHex
Convert hex string to string
```lua
str = Musician.Utils.FromHex(hex)
```
**Arguments**
* **hex** _(string)_

**Returns**
* **str** _(string)_

## Musician.Utils.ToHex
Convert string to hex string
```lua
hex = Musician.Utils.ToHex(str)
```
**Arguments**
* **str** _(string)_

**Returns**
* **hex** _(string)_

## Musician.Utils.SongIsPlaying
Return true if a song is actually playing and is audible
```lua
isPlaying = Musician.Utils.SongIsPlaying()
```

**Returns**
* **isPlaying** _(boolean)_

## Musician.Utils.MuteGameMusic
Start or stop the actual game music if a song can actually be heard
```lua
Musician.Utils.MuteGameMusic(force)
```
**Arguments**
* **force** _(boolean)_

## Musician.Utils.SetInstrumentToysMuted
Mute or unmute music from instrument toys (Retail only)
```lua
Musician.Utils.SetInstrumentToysMuted(isMuted)
```
**Arguments**
* **isMuted** _(boolean)_

## Musician.Utils.GetMaxPolyphony
Calculate the maximum polyphony depending on the enabled audio channels.
```lua
polyphony = Musician.Utils.GetMaxPolyphony()
```

**Returns**
* **polyphony** _(number)_

## Musician.Utils.GetSoundCacheSize
Get the recommended total sound cache size.
```lua
cacheSize = Musician.Utils.GetSoundCacheSize()
```

**Returns**
* **cacheSize** _(number)_ in MB

## Musician.Utils.GetCurrentAudioSettings
Get the current audio settings.
```lua
audioSettings = Musician.Utils.GetCurrentAudioSettings()
```

**Returns**
* **audioSettings** _(table)_

## Musician.Utils.GetNewAudioSettings
Get the new audio settings that differs from the provided ones.
```lua
newSettings = Musician.Utils.GetNewAudioSettings(oldSettings)
```
**Arguments**
* **oldSettings** _(table)_ as returned by Musician.Utils.GetCurrentAudioSettings()

**Returns**
* **newSettings** _(table)_

## Musician.Utils.UpdateAudioSettings
Update the audio settings to the new provided parameters
```lua
Musician.Utils.UpdateAudioSettings(newSettings, [noSoundSystemRestart=false])
```
**Arguments**
* **newSettings** _(table)_ as returned by Musician.Utils.GetCurrentAudioSettings() or Musician.Utils.GetNewAudioSettings()
* **[noSoundSystemRestart=false]** _(boolean)_ Don't restart sound system when true

## Musician.Utils.AdjustAudioSettings
Automatically adjust the audio settings, if needed.
```lua
Musician.Utils.AdjustAudioSettings([noSoundSystemRestart=false])
```
**Arguments**
* **[noSoundSystemRestart=false]** _(boolean)_ Don't restart sound system when true

## Musician.Utils.GetNormalizedRealmName
Return the normalized realm name the player belongs to

Safer than the standard GetNormalizedRealmName() that may return nil sometimes
```lua
realmName = Musician.Utils.GetNormalizedRealmName()
```

**Returns**
* **realmName** _(string)_

## Musician.Utils.GetRealmLocale
Return the short locale code of the realm the player belongs to
```lua
locale = Musician.Utils.GetRealmLocale()
```

**Returns**
* **locale** _(string)_ 'en', 'fr' etc.

## Musician.Utils.NormalizePlayerName
Return the normalized player name, including realm slug. Normalized player name is a number if a Battle.net account ID or Battle.net game account ID is provided.
```lua
normalizedPlayerName = Musician.Utils.NormalizePlayerName(playerName)
```
**Arguments**
* **playerName** _(string|number)_

**Returns**
* **normalizedPlayerName** _(string|number)_

## Musician.Utils.NormalizeSongName
Return the normalized song name
```lua
normalizedSongName = Musician.Utils.NormalizeSongName(songName)
```
**Arguments**
* **songName** _(string)_

**Returns**
* **normalizedSongName** _(string)_

## Musician.Utils.SimplePlayerName
Return the simple player name, including the realm slug if needed
```lua
simpleName = Musician.Utils.SimplePlayerName(playerName)
```
**Arguments**
* **playerName** _(string)_

**Returns**
* **simpleName** _(string)_

## Musician.Utils.PlayerRealm
Return the player realm slug
```lua
realmSlug = Musician.Utils.PlayerRealm(playerName)
```
**Arguments**
* **playerName** _(string)_

**Returns**
* **realmSlug** _(string)_

## Musician.Utils.PlayerIsInGroup
Return true if the player is in my party or raid
```lua
isInMyGroup = Musician.Utils.PlayerIsInGroup(playerName)
```
**Arguments**
* **playerName** _(string)_

**Returns**
* **isInMyGroup** _(boolean)_

## Musician.Utils.PlayerIsMyself
Return true if the provided player name is myself
```lua
isMyself = Musician.Utils.PlayerIsMyself(playerName)
```
**Arguments**
* **playerName** _(string)_

**Returns**
* **isMyself** _(boolean)_

## Musician.Utils.PlayerIsOnSameRealm
Return true if the provided player name is on the same realm or connected realm as me
```lua
isOnSameRealm = Musician.Utils.PlayerIsOnSameRealm(playerName)
```
**Arguments**
* **playerName** _(string)_

**Returns**
* **isOnSameRealm** _(boolean)_

## Musician.Utils.GetUnitName
Safely gets unit name. Returns nil in case of failure.
```lua
unitName = Musician.Utils.GetUnitName(unit)
```
**Arguments**
* **unit** _(string)_

**Returns**
* **unitName** _(string)_

## Musician.Utils.Ellipsis
Shortens the UTF-8 text with ellipsis if its size in bytes is longer than specified
```lua
ellipsisText = Musician.Utils.Ellipsis(text, maxBytes)
```
**Arguments**
* **text** _(string)_
* **maxBytes** _(int)_

**Returns**
* **ellipsisText** _(string)_

## Musician.Utils.GetMsg
Returns localized message
```lua
localizedMsg = Musician.Utils.GetMsg(msg, locale)
```
**Arguments**
* **msg** _(string)_
* **locale** _(string)_ Defaults to the realm locale _(optional)_

**Returns**
* **localizedMsg** _(string)_

## Musician.Utils.GetPromoEmote
Return the "Player is playing music" emote with promo message
```lua
promoEmote = Musician.Utils.GetPromoEmote()
```

**Returns**
* **promoEmote** _(string)_

## Musician.Utils.HasPromoEmote
Return true if the message contains the promo emote, in any language
```lua
hasPromoEmote, isFullPromoEmote = Musician.Utils.HasPromoEmote(message)
```
**Arguments**
* **message** _(string)_

**Returns**
* **hasPromoEmote** _(boolean)_
* **isFullPromoEmote** _(boolean)_ true if the emote contains the part inviting other players to install Musician

## Musician.Utils.ResetFullPromoEmoteCooldown
Mark the full promo emote as recently seen
```lua
Musician.Utils.ResetFullPromoEmoteCooldown()
```

## Musician.Utils.OverrideNextFullPromoEmote
Override the next full promo emote
```lua
Musician.Utils.OverrideNextFullPromoEmote()
```

## Musician.Utils.SendPromoEmote
Send the "Player is playing music" emote with promo message
```lua
Musician.Utils.SendPromoEmote()
```

## Musician.Utils.GetVersionText
Return the current version as text for the end user
```lua
version = Musician.Utils.GetVersionText()
```

**Returns**
* **version** _(string)_

## Musician.Utils.VersionCompare
Compare two version numbers
```lua
difference = Musician.Utils.VersionCompare(versionA, versionB)
```
**Arguments**
* **versionA** _(string)_
* **versionB** _(string)_

**Returns**
* **difference** _(number)_ 0 if equal, positive value if A > B, negative value if A < B

## Musician.Utils.PaddingZeros
Add padding zeros
```lua
formattedNumber = Musician.Utils.PaddingZeros(number, zeros)
```
**Arguments**
* **number** _(int)_
* **zeros** _(int)_

**Returns**
* **formattedNumber** _(string)_

## Musician.Utils.FormatTime
Format time to mm:ss.ss format
```lua
formattedTime = Musician.Utils.FormatTime(time, simple)
```
**Arguments**
* **time** _(number)_
* **simple** _(boolean)_

**Returns**
* **formattedTime** _(string)_

## Musician.Utils.ParseTime
Parse time in seconds from mm:ss.ss format
```lua
seconds = Musician.Utils.ParseTime(timestamp)
```
**Arguments**
* **timestamp** _(string)_

**Returns**
* **seconds** _(number)_

## Musician.Utils.ShallowCopy
Shallow copy a table

http://lua-users.org/wiki/CopyTable
```lua
copy = Musician.Utils.ShallowCopy(orig)
```
**Arguments**
* **orig** _(table)_

**Returns**
* **copy** _(table)_

## Musician.Utils.DeepCopy
Deep copy a table

http://lua-users.org/wiki/CopyTable
```lua
copy = Musician.Utils.DeepCopy(orig)
```
**Arguments**
* **orig** _(table)_

**Returns**
* **copy** _(table)_

## Musician.Utils.DeepMerge
Deep merge two tables
```lua
merged = Musician.Utils.DeepMerge(merged, orig)
```
**Arguments**
* **merged** _(table)_
* **orig** _(table)_

**Returns**
* **merged** _(table)_

## Musician.Utils.FlipTable
Flip a table
```lua
flipped = Musician.Utils.FlipTable(orig)
```
**Arguments**
* **orig** _(table)_

**Returns**
* **flipped** _(table)_

## Musician.Utils.IsMainlineWoW
Indicates if running mainline WoW
```lua
isMainlineWoW = Musician.Utils.IsMainlineWoW()
```

**Returns**
* **isMainlineWoW** _(boolean)_

## Musician.Utils.GetOs
Return operating system name
```lua
os = Musician.Utils.GetOs()
```

**Returns**
* **os** _(string)_

## Musician.Utils.EasyMenu
Blizzard's EasyMenu using MSA_DropDownMenu
```lua
Musician.Utils.EasyMenu()
```

## Musician.Utils.EasyMenu_Initialize
Blizzard's EasyMenu_Initialize using MSA_DropDownMenu
```lua
Musician.Utils.EasyMenu_Initialize()
```

## Musician.Utils.GetDropDownList
Returns the MSA dropdown list frame based on the level
```lua
dropDownList = Musician.Utils.GetDropDownList(level)
```
**Arguments**
* **level** _(int)_

**Returns**
* **dropDownList** _(Frame)_

## Musician.Utils.SetFontStringTextFixedSize
Set text to a FontString element ensuring the visual text size is respected
```lua
Musician.Utils.SetFontStringTextFixedSize(fontString, text)
```
**Arguments**
* **fontString** _(FontString)_
* **text** _(string)_

## Musician.Utils.GetByteReader
Return byte reader functions for provided data string
```lua
readBytes = Musician.Utils.GetByteReader(data, err)
```
**Arguments**
* **data** _(string)_
* **err** _(string)_ Error to be returned in case of reading error

**Returns**
* **readBytes** _(function)_ , getCursor (function)

## Musician.Utils.ForEach
Call function for each item of the provided table
```lua
Musician.Utils.ForEach(list, func)
```
**Arguments**
* **list** _(table)_
* **func** _(function)_ Takes 3 arguments: value, key and the provided table.

## Musician.Utils.GetRandomArgument
Randomly returns one of the provided arguments
```lua
Musician.Utils.GetRandomArgument()
```

## Musician.Utils.CheckModuleDependencies
Check third party add-on dependencies for a module. Return false and display an error message if the provided check function is not resolved.

@return isValid True if the dependencies are correct.
```lua
Musician.Utils.CheckModuleDependencies(moduleName, checkFunc)
```
**Arguments**
* **moduleName** _(string)_ Name of the module/add-on
* **checkFunc** _(function)_ Returns false or throws an error if the dependencies don't match

