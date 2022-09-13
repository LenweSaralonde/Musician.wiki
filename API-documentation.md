This is the documentation for the main components of the Musician API. The full API documentation is available in the repository `doc` folder.

# API Version

The `Musician.API_VERSION` constant determines the version of the Musician API. It increments every time some significant changes are made in the add-on. It's set in the [Musician.Constants.lua](https://github.com/LenweSaralonde/Musician/search?q=Musician.API_VERSION) file.

If you make you own plugins for Musician in the form of add-ons or Weak Auras, you can check the value of `Musician.API_VERSION` to make sure your plugins are compatible with the current version of Musician.

# Functions
- [Main functions](API-Main)
- [Sampler](API-Sampler)
- [Communication](API-Communication)
- [Registry](API-Registry)
- [Live](API-Live)
- [SongLinks](API-SongLinks)
- [Worker manager](API-Worker)
- [Utility functions](API-Utility-functions)

# Classes
- [Musician.Song](API-Song)
- [Musician.VolumeMeter](API-VolumeMeter)

# Events
- [Event list](API-Events)