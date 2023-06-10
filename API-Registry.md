Player registry

- [Functions](#functions)
  * [Musician.Registry.Init](#musicianregistryinit)
  * [Musician.Registry.DisplayPlayerCount](#musicianregistrydisplayplayercount)
  * [Musician.Registry.FetchPlayers](#musicianregistryfetchplayers)
  * [Musician.Registry.UpdatePlayerPositionAndGUID](#musicianregistryupdateplayerpositionandguid)
  * [Musician.Registry.PlayerIsInLoadingRange](#musicianregistryplayerisinloadingrange)
  * [Musician.Registry.PlayerIsInRange](#musicianregistryplayerisinrange)
  * [Musician.Registry.GetPlayerGUID](#musicianregistrygetplayerguid)
  * [Musician.Registry.GetDetailedPlayerTooltipText](#musicianregistrygetdetailedplayertooltiptext)
  * [Musician.Registry.GetPlayerTooltipText](#musicianregistrygetplayertooltiptext)
  * [Musician.Registry.FormatPlayerTooltipVersion](#musicianregistryformatplayertooltipversion)
  * [Musician.Registry.UpdateTooltipInfo](#musicianregistryupdatetooltipinfo)
  * [Musician.Registry.UpdatePlayerTooltip](#musicianregistryupdateplayertooltip)
  * [Musician.Registry.SendHello](#musicianregistrysendhello)
  * [Musician.Registry.SetPlayerVersion](#musicianregistrysetplayerversion)
  * [Musician.Registry.OnHello](#musicianregistryonhello)
  * [Musician.Registry.OnQuery](#musicianregistryonquery)
  * [Musician.Registry.RegisterPlayer](#musicianregistryregisterplayer)
  * [Musician.Registry.UnregisterPlayer](#musicianregistryunregisterplayer)
  * [Musician.Registry.PlayerIsRegistered](#musicianregistryplayerisregistered)
  * [Musician.Registry.PlayerIsRegisteredWithNoVersion](#musicianregistryplayerisregisteredwithnoversion)
  * [Musician.Registry.PlayerIsRegisteredWithVersion](#musicianregistryplayerisregisteredwithversion)
  * [Musician.Registry.GetVersionString](#musicianregistrygetversionstring)
  * [Musician.Registry.ExtractVersionAndProtocol](#musicianregistryextractversionandprotocol)
  * [Musician.Registry.GetPlayerVersion](#musicianregistrygetplayerversion)
  * [Musician.Registry.NotifyNewVersion](#musicianregistrynotifynewversion)

# Functions
## Musician.Registry.Init
Initialize registry
```lua
Musician.Registry.Init()
```

## Musician.Registry.DisplayPlayerCount
Displays the number of other online players with Musician in the chat window.
```lua
Musician.Registry.DisplayPlayerCount()
```

## Musician.Registry.FetchPlayers
Fetch the connected players
```lua
Musician.Registry.FetchPlayers()
```

## Musician.Registry.UpdatePlayerPositionAndGUID
Update player's position and GUID
```lua
Musician.Registry.UpdatePlayerPositionAndGUID(player, posY, posX, posZ, instanceID, guid)
```
**Arguments**
* **player** _(string)_
* **posY** _(number)_
* **posX** _(number)_
* **posZ** _(number)_
* **instanceID** _(string)_
* **guid** _(string)_

## Musician.Registry.PlayerIsInLoadingRange
Return true if the player is in loading range
```lua
isInLoadingRange = Musician.Registry.PlayerIsInLoadingRange(player)
```
**Arguments**
* **player** _(string)_

**Returns**
* **isInLoadingRange** _(boolean)_

## Musician.Registry.PlayerIsInRange
Return true if the player is in listening range
```lua
isInRange = Musician.Registry.PlayerIsInRange(player)
```
**Arguments**
* **player** _(string)_

**Returns**
* **isInRange** _(boolean)_

## Musician.Registry.GetPlayerGUID
Return player GUID
```lua
guid = Musician.Registry.GetPlayerGUID(player)
```
**Arguments**
* **player** _(string)_

**Returns**
* **guid** _(string)_

## Musician.Registry.GetDetailedPlayerTooltipText
Return detailed player tooltip text, including plugin information
```lua
infoText = Musician.Registry.GetDetailedPlayerTooltipText(player, noDetail)
```
**Arguments**
* **player** _(string)_
* **noDetail** _(boolean)_ Don't include plugin information when true

**Returns**
* **infoText** _(string)_

## Musician.Registry.GetPlayerTooltipText
Return player tooltip text, without plugin information
```lua
infoText = Musician.Registry.GetPlayerTooltipText(player)
```
**Arguments**
* **player** _(string)_

**Returns**
* **infoText** _(string)_

## Musician.Registry.FormatPlayerTooltipVersion
Format player tooltip version text
```lua
infoText = Musician.Registry.FormatPlayerTooltipVersion(playerVersion, playerPlugins)
```
**Arguments**
* **playerVersion** _(string)_
* **playerPlugins** _(string)_ Space-separated list of plugins and their version (PluginName=version)

**Returns**
* **infoText** _(string)_

## Musician.Registry.UpdateTooltipInfo
Update missing Musician client version in tooltip, if applicable.
```lua
Musician.Registry.UpdateTooltipInfo(tooltip, player, fontSize, r, g, b)
```
**Arguments**
* **tooltip** _(table)_
* **player** _(string)_
* **fontSize** _(int)_ _(default=nil)_
* **r** _(number)_ _(default=1)_
* **g** _(number)_ _(default=1)_
* **b** _(number)_ _(default=1)_

## Musician.Registry.UpdatePlayerTooltip
Update player tooltip to add missing Musician client version, if applicable.
```lua
Musician.Registry.UpdatePlayerTooltip(player)
```
**Arguments**
* **player** _(string)_

## Musician.Registry.SendHello
Send a Hello to the channel
```lua
Musician.Registry.SendHello()
```

## Musician.Registry.SetPlayerVersion
Set player version
```lua
Musician.Registry.SetPlayerVersion(player, version)
```
**Arguments**
* **player** _(string)_
* **version** _(string)_

## Musician.Registry.OnHello
Receive Hello message
```lua
Musician.Registry.OnHello()
```

## Musician.Registry.OnQuery
Receive Query message
```lua
Musician.Registry.OnQuery()
```

## Musician.Registry.RegisterPlayer
Add player to registry
```lua
Musician.Registry.RegisterPlayer(player)
```
**Arguments**
* **player** _(string)_

## Musician.Registry.UnregisterPlayer
Remove player from registry
```lua
Musician.Registry.UnregisterPlayer(player)
```
**Arguments**
* **player** _(string)_

## Musician.Registry.PlayerIsRegistered
Return true if this player has Musician
```lua
isRegistered = Musician.Registry.PlayerIsRegistered(player)
```
**Arguments**
* **player** _(string)_

**Returns**
* **isRegistered** _(boolean)_

## Musician.Registry.PlayerIsRegisteredWithNoVersion
Return true if this player has Musician but with unknown version number
```lua
isRegisteredWithNoVersion = Musician.Registry.PlayerIsRegisteredWithNoVersion(player)
```
**Arguments**
* **player** _(string)_

**Returns**
* **isRegisteredWithNoVersion** _(boolean)_

## Musician.Registry.PlayerIsRegisteredWithVersion
Return true if this player has Musician with version number
```lua
isRegisteredWithVersion = Musician.Registry.PlayerIsRegisteredWithVersion(player)
```
**Arguments**
* **player** _(string)_

**Returns**
* **isRegisteredWithVersion** _(boolean)_

## Musician.Registry.GetVersionString
Get full version string

Version string contains actual addon version and protocol version
```lua
versionAndProtocol = Musician.Registry.GetVersionString()
```

**Returns**
* **versionAndProtocol** _(string)_

## Musician.Registry.ExtractVersionAndProtocol
Extract version and protocol from received version string
```lua
version, protocol, plugins = Musician.Registry.ExtractVersionAndProtocol(versionString)
```
**Arguments**
* **versionString** _(string)_

**Returns**
* **version** _(string)_
* **protocol** _(number)_
* **plugins** _(string)_ Space-separated list of plugins and their version (PluginName=version)

## Musician.Registry.GetPlayerVersion
Return version and protocol for player
```lua
version, protocol, plugins = Musician.Registry.GetPlayerVersion(player)
```
**Arguments**
* **player** _(string)_

**Returns**
* **version** _(string)_
* **protocol** _(number)_
* **plugins** _(string)_ Space-separated list of plugins and their version (PluginName=version)

## Musician.Registry.NotifyNewVersion
Display a message if a new version of the addon is available
```lua
Musician.Registry.NotifyNewVersion(otherVersion)
```
**Arguments**
* **otherVersion** _(string)_

