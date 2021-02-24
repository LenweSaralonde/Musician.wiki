Frequently asked questions
- [Where can I find music to play with Musician ?](#where-can-i-find-music-to-play-with-musician)
- [Importing a MIDI file every time I want to play a song is a hassle. Can't I keep my songs in game ?](#importing-a-midi-file-every-time-i-want-to-play-a-song-is-a-hassle-cant-i-keep-my-songs-in-game)
- [Can I convert a MP3 or a YouTube video into MIDI ?](#can-i-convert-a-mp3-or-a-youtube-video-into-midi)
- [I'm trying to configure my keyboard to play live but some keys are missing. What should I do ?](#im-trying-to-configure-my-keyboard-to-play-live-but-some-keys-are-missing-what-should-i-do)
- [How to update my add-on ?](#how-to-update-my-add-on)
- [Why don't we see any animation on my character while playing ?](#why-dont-we-see-any-animation-on-my-character-while-playing)
- [Where can I find a free MIDI editor ?](#where-can-i-find-a-free-midi-editor)
- [I get the error "*Invalid music code*" for every MIDI file I try to import. What's going on?](#i-get-the-error-invalid-music-code-for-every-midi-file-i-try-to-import-whats-going-on)

## Where can I find music to play with Musician ?

Musician works with MIDI files, which are basically electronic sheet music. You can search for MIDI files on the web by adding the keyword `midi`.

Finally, the [#cool-midi](https://discord.gg/HjFyCWY) channel on [Discord](https://discord.gg/HjFyCWY) is a good place to find some music to start with!

## Importing a MIDI file every time I want to play a song is a hassle. Can't I keep my songs in game ?

Yes, you can!

Just install the optional add-on [MusicianList](https://wow.curseforge.com/projects/musicianlist) and you'll be able to save the songs you import in game and load them again.

## Can I convert a MP3 or a YouTube video into MIDI ?

No. Unlike MP3 tracks and YouTube videos which are a recordings of sound, MIDI files are sequences of notes, sort of like sheet music for computers.

Transcribing an audio recording into sheet music is a very difficult task, even for professional composers. Some online tools propose to convert MP3 into MIDI but the result is terrible and still needs to be reworked by hand in a music software.

## I'm trying to configure my keyboard to play live but some keys are missing. What should I do ?

Musician is designed to work with all the keyboard layouts in the world, it's why you have to configure your own keyboard before playing.

Some keyboards have more keys than the others and the shape of the keys can also be different, for example the Backspace, Enter and Shift keys. If a key is "missing", it's likely to be merged with one of these.

Follow this [video tutorial](https://youtu.be/9LaQg39bcaY) to learn more.

## How to update my add-on ?

1. Shut the game off so you don't make things break. Download Musician's latest update from [musician.lenwe.io](https://musician.lenwe.io) and open the zip folder.
2. Delete `Musician` in your `World of Warcraft\_retail_\Interface\AddOns` directory. Replace it with the contents in the zip folder so it looks just as it did before. (Sometimes you can just drag and drop to replace the files, but I find it safer to delete everything and replace so nothing leftover stays around.)

Alternatively, you can use the [Twitch Client](https://www.curseforge.com/twitch-client) that will keep all your add-ons up to date.

## Why don't we see any animation on my character while playing ?

It's technically not feasible for an add-on such as Musician to interact with your character model and make it hold a musical instrument.

For a more immersive roleplay experience, you can use toys such as the [Blingtron's Circuit Design Tutorial](https://www.wowhead.com/item=132518/blingtrons-circuit-design-tutorial) to make your character's hands to move while playing or the [Fae Harp](https://www.wowhead.com/item=184489/fae-harp).

Check the [[Tips and tricks]] section to learn more.

## Where can I find a free MIDI editor ?

On MacOS, you can get [Garage Band](https://www.apple.com/mac/garageband/) from the App Store.

On Windows and Linux, you can use [MidiEditor](https://www.midieditor.org/) that you can download for free in [midieditor.org](https://www.midieditor.org/).

Once installed, all you have to do is to configure it to use Windows' synthesizer.

1. Click Midi > Settings

    ![MIDI Editor settings](img/MidiEditor-settings1.png)
    
2. Check **Microsoft GS Wavetable Synth 0** as **Midi output** then click **Close**

    ![MIDI I/O settings](img/MidiEditor-settings2.png)

## I get the error "*Invalid music code*" for every MIDI file I try to import. What's going on?

![Invalid music code error](img/invalid-music-code-error.jpg)

Be sure you run the latest version of the add-on. Check that the version number shown in-game is the same as the one shown at the bottom of the [MIDI import page](https://musician.lenwe.io/import/) at [musician.lenwe.io/import](https://musician.lenwe.io/import/).

![Check version on MIDI import page](img/check-version.png)

If you use the Twitch Client, it has a bug that sometimes incorrectly shows your add-ons as "up-to-date" while they're not.
Head to [musician.lenwe.io](https://musician.lenwe.io/) to download the latest version and install it manually see [How to update my add-on ?](#how-to-update-my-add-on-) above.
