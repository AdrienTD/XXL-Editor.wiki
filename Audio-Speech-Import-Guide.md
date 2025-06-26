# Introduction

WIP

This guide shows how to import custom speech audio streams into the game.

At the moment, only XXL1 PC and XXL2 PC are supported.

# Folder structure

Create in the modded game folder (input path) a new folder named **Speech**, then there create folders 0, 1, 2, etc. for each language (or only 1 if you just need English).

In these folders you will then put WAV files for the speech lines. Each WAV is named as a 4-digit number that corresponds to a text line in the game's localized text table, as seen below:

![image](https://github.com/user-attachments/assets/67f9f974-cb06-4dab-b242-ee7a05f2a80c)

You don't need to have everything. However if a WAV file is missing, the speech would be silent when you export the audio of a Sekens that uses the text ID.

WAV files need to be in one of the following formats:
- uncompressed PCM 8-bit unsigned
- uncompressed PCM 16-bit signed
- IEEE-754 floating point PCM

Also be sure to have a consistent sample rate. Otherwise, the editor will try to resample all audio to the samplerate of the first line, with a bad quality algorithm.

# Access the Sekens window

The Sekens window allows you to modify dialogues, especially used in cutscenes. There you can generate the stream files for the dialogues from the WAV files.

It can be accessed by clicking the **"triangle" toolbar button** then **"Sekens"**.

Select a Sekens at the left side of the editor to view it:

![image](https://github.com/user-attachments/assets/cac9eb21-92e0-4de8-9eab-1ef80da6628c)

You can see that in the Localized text column, you see "Please open the Localization window first.". This is because the localized text is not loaded by the editor yet. It will load if you open the Localization window:

![image](https://github.com/user-attachments/assets/8787146d-86d2-4a52-9c2b-3fa7f98bf5f7)

It is important to have the localized text loaded before exporting the streams.

# Update the streams

To convert the WAV files and export the stream files, you just need to click on the **"Update stream files (.RWS)"** button at the top of the Sekens window.

The conversion is done for the selected Sekens and for every language.

After exporting, you also **HAVE TO** save the Localization files, by clicking the **"Save all"** button in the Localization window. This is important, because the LLOC files contain information about the duration of the speech audio, which need to be updated. Otherwise the game may cut the speech line too early.

Then you also save the current level with the **"Save"** button on the Main window.

# Extracting speech audio from XXL1 Remaster

The XXL1 Romastered game has a few unused speech audio, especially from Sam the spy, and Asterix "bing bing wahoo".
These could be interesting to be used in mods.

To extract the audio:
- Install [foobar2000](https://www.foobar2000.org/).
- Install the [vgmstream decoder](https://www.foobar2000.org/components/view/foo_input_vgmstream) extension for foobar2000.
- Open foobar2000 and open the file `<Remaster game folder>\XXL1Resources\Audio\Bank\VOICE_*.bank` (any language you want).
- ....