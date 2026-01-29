Main module

- [Functions](#functions)
  * [Musician:OnInitialize](#musicianoninitialize)
  * [Musician:OnEnable](#musicianonenable)
  * [Musician.AddModule](#musicianaddmodule)
  * [Musician.InitLocale](#musicianinitlocale)
  * [Musician.ShowTrackEditor](#musicianshowtrackeditor)
  * [Musician.GetCommands](#musiciangetcommands)
  * [Musician.Help](#musicianhelp)
  * [Musician.RunCommandLine](#musicianruncommandline)
  * [Musician.StopPlayerSong](#musicianstopplayersong)
  * [Musician.OnSongPlayed](#musicianonsongplayed)
  * [Musician.ImportSource](#musicianimportsource)
  * [Musician.OnSourceImportSuccessful](#musicianonsourceimportsuccessful)
  * [Musician.OnSourceImportFailed](#musicianonsourceimportfailed)
  * [Musician.OnUpdate](#musicianonupdate)
  * [Musician.MutePlayer](#musicianmuteplayer)
  * [Musician.PlayerIsMuted](#musicianplayerismuted)
  * [Musician.OnHyperlinkEnter](#musicianonhyperlinkenter)
  * [Musician.OnHyperlinkLeave](#musicianonhyperlinkleave)
  * [Musician.OnHyperlinkClick](#musicianonhyperlinkclick)
  * [Musician.EnableHyperlinks](#musicianenablehyperlinks)
  * [Musician.GetPlayerMenuItems](#musiciangetplayermenuitems)
  * [Musician.FilterSenderName](#musicianfiltersendername)
  * [Musician.SetupHooks](#musiciansetuphooks)
  * [Musician.AddTipsAndTricks](#musicianaddtipsandtricks)
  * [Musician.ShowTipsAndTricks](#musicianshowtipsandtricks)

# Functions
## Musician:OnInitialize
OnInitialize
```lua
Musician:OnInitialize()
```

## Musician:OnEnable
OnEnable
```lua
Musician:OnEnable()
```

## Musician.AddModule
Add a module
```lua
Musician.AddModule(moduleName)
```
**Arguments**
* **moduleName** _(string)_

## Musician.InitLocale
Initialize a locale and returns the initialized message table
```lua
msg = Musician.InitLocale(languageCode, languageName, localeCode, ...)
```
**Arguments**
* **languageCode** _(string)_ Short language code (ie 'en')
* **languageName** _(string)_ Locale name (ie "English")
* **localeCode** _(string)_ Long locale code (ie 'enUS')
* **...** _(string)_ Additional locale codes _(optional)_

**Returns**
* **msg** _(table)_ Initialized message table

## Musician.ShowTrackEditor
Show the song editor
```lua
Musician.ShowTrackEditor()
```

## Musician.GetCommands
Get command definitions
```lua
commands = Musician.GetCommands()
```

**Returns**
* **commands** _(table)_

## Musician.Help
Display command-line help
```lua
Musician.Help()
```

## Musician.RunCommandLine
Run command line
```lua
Musician.RunCommandLine(commandLine)
```
**Arguments**
* **commandLine** _(string)_

## Musician.StopPlayerSong
Stop a song playing by a player
```lua
Musician.StopPlayerSong(playerName, remove)
```
**Arguments**
* **playerName** _(string)_
* **remove** _(boolean)_

## Musician.OnSongPlayed
Handle playing song
```lua
Musician.OnSongPlayed(event, song)
```
**Arguments**
* **event** _(table)_
* **song** _(Musician.Song)_

## Musician.ImportSource
Import song from encoded string
```lua
Musician.ImportSource(str)
```
**Arguments**
* **str** _(string)_

## Musician.OnSourceImportSuccessful
Handle successful source import
```lua
Musician.OnSourceImportSuccessful(event, song)
```
**Arguments**
* **event** _(string)_
* **song** _(Musician.Song)_

## Musician.OnSourceImportFailed
Handle failed source import
```lua
Musician.OnSourceImportFailed()
```

## Musician.OnUpdate
Perform all on-frame actions
```lua
Musician.OnUpdate(frame, elapsed)
```
**Arguments**
* **frame** _(Frame)_
* **elapsed** _(number)_

## Musician.MutePlayer
Mute or unmute a player
```lua
Musician.MutePlayer(playerName, isMuted)
```
**Arguments**
* **playerName** _(string)_
* **isMuted** _(boolean)_

## Musician.PlayerIsMuted
Return true if the player is muted
```lua
isMuted = Musician.PlayerIsMuted(playerName)
```
**Arguments**
* **playerName** _(string)_

**Returns**
* **isMuted** _(boolean)_

## Musician.OnHyperlinkEnter
Hyperlink mouse enter handler
```lua
Musician.OnHyperlinkEnter()
```

## Musician.OnHyperlinkLeave
Hyperlink mouse leave handler
```lua
Musician.OnHyperlinkLeave()
```

## Musician.OnHyperlinkClick
Hyperlink click handler
```lua
Musician.OnHyperlinkClick(self, link, text, button)
```
**Arguments**
* **self** _(Frame)_
* **link** _(string)_
* **text** _(string)_
* **button** _(string)_

## Musician.EnableHyperlinks
Enable hyperlinks support on frame
```lua
Musician.EnableHyperlinks(self)
```
**Arguments**
* **self** _(Frame)_

## Musician.GetPlayerMenuItems
Return menu entries for player menu
```lua
items = Musician.GetPlayerMenuItems(unit, chatTarget, name, server)
```
**Arguments**
* **unit** _(string)_
* **chatTarget** _(string)_
* **name** _(string)_
* **server** _(string)_

**Returns**
* **items** _(table)_

## Musician.FilterSenderName
Filter formatted sender name in chat to add the music playing status icon
```lua
formattedPlayerNameWithIcon = Musician.FilterSenderName(event, formattedPlayerName, msg, playerName)
```
**Arguments**
* **event** _(string)_
* **formattedPlayerName** _(string)_
* **msg** _(string)_ Not used
* **playerName** _(string)_

**Returns**
* **formattedPlayerNameWithIcon** _(string)_

## Musician.SetupHooks
Setup hooks
```lua
Musician.SetupHooks()
```

## Musician.AddTipsAndTricks
Add a tips and tricks callback
```lua
Musician.AddTipsAndTricks(callback, priority)
```
**Arguments**
* **callback** _(function)_
* **priority** _(boolean)_ If true, add the tip to the top of the list

## Musician.ShowTipsAndTricks
Show the first tips and tricks
```lua
Musician.ShowTipsAndTricks(callback)
```
**Arguments**
* **callback** _(function)_

