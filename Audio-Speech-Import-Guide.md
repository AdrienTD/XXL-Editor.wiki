# Introduction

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

It can be accessed by clicking the **"speech bubble" toolbar button**.

Select a Sekens at the left side of the editor to view it:

<img width="937" height="690" alt="image" src="https://github.com/user-attachments/assets/803d6d74-c9bf-4f38-8a45-8992c7d62141" />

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
1. Install [foobar2000](https://www.foobar2000.org/).
2. Install the [vgmstream decoder](https://www.foobar2000.org/components/view/foo_input_vgmstream) extension for foobar2000.
3. Open foobar2000 and open the file `<Remaster game folder>\XXL1Resources\Audio\Bank\VOICE_*.bank` (any language you want).

   You should get a list of sounds similar to this:

   ![image](https://github.com/user-attachments/assets/166d0e90-6894-483f-8287-558f482026d3)

4. Select all the sounds, right-click and choose **Convert** > **...**.

   ![image](https://github.com/user-attachments/assets/34e35e68-d6f4-4382-ba1c-cb049273ed7b)

   The Conversion Setup dialog box appears.

   ![image](https://github.com/user-attachments/assets/4b6ae9b1-8be7-4d78-b21a-b2828b2c6ab5)

5. Click the **Output format** link, and select the **WAV** format.

6. Click the **Destination** link, and select **"Convert each track to an individual file"**, and as the Name format type:  `%stream_name%`

   ![image](https://github.com/user-attachments/assets/00dcabf7-532e-4078-a0e1-b8e26ce39840)

   Verify in the Preview list that each filename shows up as a 4-digit number followed by .wav like in the screenshot above.

7. Finally, click the **Convert** button. After selecting a folder, all speech lines will be converted and saved to this folder.