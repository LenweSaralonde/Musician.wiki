As you may expect, there is no native support for MIDI keyboards in WoW.
The trick is to use an external software that emulates keyboard keystrokes from a MIDI keyboard.

[![Live play with a MIDI keyboard](video/midi-keyboard-test.jpeg)](https://youtu.be/FWOUyOMQJIk)

## Configure in-game keyboard

The easiest solution is to create a patch using the **Horizontal > Chromatic** layout as it provides 44 keys (22 per layer).

In the example below, the **Lower** section is mapped from **G#2** to **F4** and **Upper** from **F#4** to **D#6** but you can change it as you like. The important is to avoid overlapping the sections.

![In-game layout for chromatic keyboard](img/chromatic-keyboard.png)

## Download and install Bome MIDI Translator Pro

To translate MIDI keyboard notes into PC keyboard keystrokes, I recommend using **Bome MIDI Translator Pro** as it's available for Windows and Mac.

It's a paid application (€59) but you can stick with the free trial version as you just need to restart it every 20 minutes.

[Download Bome MIDI Translator Pro](https://www.bome.com/products/miditranslator#downloads)

If you're on Windows only, you can use the lightweight [Classic version](https://www.bome.com/products/mtclassic) instead. 
You can get a free licence if you send the devs a postcard :)

## Create preset for Bome MIDI Translator Pro

Download the empty preset : [Musician empty preset.bmtp](attachments/Musician%20empty%20preset.bmtp)

All MIDI keyboard keys (C0 to C8) are mapped to the spacebar.

Disable the translators (rules) you don't need then set the **Outgoing** **Key Stroke** keyboard key for each note that corresponds to your in-game keyboard mapping.
There are 2 rules per key (one for note on/key down and one for note off/key up).

![Translator Outgoing Key Stroke example](img/midi-key-stroke.png)

Configure the **Project default MIDI ports** then check the **MIDI INPUT** that corresponds to your MIDI keyboard.

Save your preset, launch WoW, open the keyboard then check all the mappings.

### Using a non QWERTY keyboard on MacOS

The MacOS version of Bome MIDI Translator Pro (v1.8.3) has problems with non-QWERTY keyboards and you may struggle configuring the translator rules (keys at wrong location, duplicates etc).

The workaround is to add a QWERTY keyboard in MacOS (British English keyboard should be suitable for most AZERTY and QWERTZ keyboards) and switch to it when playing live and configuring.