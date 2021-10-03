Simulate a volume meter for visual feedback

- [Fields](#fields)
  * [level](#level)
  * [time](#time)
  * [cursor](#cursor)
  * [envelope](#envelope)
  * [entropy](#entropy)
  * [gain](#gain)
- [Functions](#functions)
  * [Musician.VolumeMeter.create](#musicianvolumemetercreate)
  * [Musician.VolumeMeter:Reset](#musicianvolumemeterreset)
  * [Musician.VolumeMeter:NoteOn](#musicianvolumemeternoteon)
  * [Musician.VolumeMeter:NoteOff](#musicianvolumemeternoteoff)
  * [Musician.VolumeMeter:GetLevel](#musicianvolumemetergetlevel)
  * [Musician.VolumeMeter:AddElapsed](#musicianvolumemeteraddelapsed)

# Fields
* **level** _(number)_  Current level
* **time** _(number)_  Current time, from noteOn
* **cursor** _(number)_  Cursor envelope position
* **envelope** _(table)_  Envelope points (time, level)
* **entropy** _(number)_  Vibration entropy
* **gain** _(number)_  Overall gain to be applied to the level
# Functions
## Musician.VolumeMeter.create
Volume meter
```lua
Musician.VolumeMeter.create()
```

## Musician.VolumeMeter:Reset
Reset
```lua
Musician.VolumeMeter:Reset()
```

## Musician.VolumeMeter:NoteOn
Note on
```lua
Musician.VolumeMeter:NoteOn(instrument, key)
```
**Arguments**
* **instrument** _(table)_ instrument data from Musician.INSTRUMENTS
* **key** _(int)_ MIDI key number _(optional)_

## Musician.VolumeMeter:NoteOff
Note off
```lua
Musician.VolumeMeter:NoteOff()
```

## Musician.VolumeMeter:GetLevel
Get current level
```lua
level = Musician.VolumeMeter:GetLevel()
```

**Returns**
* **level** _(number)_

## Musician.VolumeMeter:AddElapsed
Add elapsed seconds after previous frame
```lua
Musician.VolumeMeter:AddElapsed(elapsed)
```
**Arguments**
* **elapsed** _(number)_

