Worker manager

- [Functions](#functions)
  * [Musician.Worker.Set](#musicianworkerset)
  * [Musician.Worker.Remove](#musicianworkerremove)
  * [Musician.Worker.OnUpdate](#musicianworkeronupdate)

# Functions
## Musician.Worker.Set
Set worker function
```lua
Musician.Worker.Set(worker, onError)
```
**Arguments**
* **worker** _(function)_
* **onError** _(function)_ _(optional)_

## Musician.Worker.Remove
Remove worker function
```lua
Musician.Worker.Remove(worker)
```
**Arguments**
* **worker** _(function)_

## Musician.Worker.OnUpdate
Run workers on each frame
```lua
Musician.Worker.OnUpdate(elapsed)
```
**Arguments**
* **elapsed** _(number)_

