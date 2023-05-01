# Summary
Voice over files (VO) are a number of different files coordinated via Unity and Ink.

## Requirements
1. Tags in ink script with unique numbers
2. Recording Script
3. Folders that match the Knot names of the Ink scenes
4. `.wav` files that match the tags in the ink files
5. `.asset` LipSync files that reference the `.wav` files

Let’s break down how each of requirements and how they are created as well as the tools that are in place to avoid mistakes.


# Ink Todo List

This tool is used to discover missing things by combining regex matches in the ink scripts with the asset buckets.




![ink_todo](https://user-images.githubusercontent.com/12089633/235526610-06144658-26c4-461c-a41c-a2b5563a5f1b.png)



1. The ‘VO’ section will show you all the lines that are tagged, but don’t have a matching LipSync file.
2. The ‘Missing Tags’ section shows you all the lines that aren’t tagged.
3. The other sections match for various types of assets and will show up red with there is an asset reference that doesn’t have a matching asset. This is great for finding typos or assets missing from the asset buckets.



# Tags
Before you record VO, you’ll need to tag the VO lines so that they’ll have a unique ID. Luckily, you don’t need to add tags manually.

Note: Close Inky before tagging files, or you’ll revert all the tags the next time you save in Inky.

To tag a VO file:
1. Open the  Unity project
2. Close Inky if it’s open.
3. Find the ink script file you want to tag in the Project window
4. Right-click and select ‘Tag Ink Lines’



![ink_tag](https://user-images.githubusercontent.com/12089633/235526681-1a7362fe-be66-4d02-8734-7ec983c2e5a2.png)



The Ink script should compile and you should see unique tag IDs added to each of the VO lines in the ink script file.

The tagging system is aware of existing tags both from commented out lines in the script as well as existing VO files in the VO bucket and will avoid using those tags.


# Recording Script
Now that the ink script file is tagged, you can get the audio recording script for the entire project or each individual scene.

## Project-wide Recording Script
For the missing lines across the whole project, use Window > Rogo Digital > Export Missing Tagged Lines to HTML.


![export_missing_html](https://user-images.githubusercontent.com/12089633/235526762-fe861579-e962-4b82-b8df-c49935a17773.png)




This gives you a script-like summary of the lines separated by Knot, stitch, and character and each line has it’s unique ID appended and it’s emotion and amount if specified before the line.

The exported file is created in <project>/Exports/ folder and is automatically opened in the web browser.

Menu Options:
* **Export Transcript** - This exports the all lines to a format that can be copy/pasted into a Google Spreadsheet.
* **Export Transcript to HTML** - This exports all lines to a format ready to be read by a VO artist.
* **Export Missing Tagged Lines** - This exports all tagged lines that don’t have a LipSync file to a format that can be copy/pasted into a Google Spreadsheet.
* **Export Missing Tagged Lines to HTML** - This exports all tagged lines that don’t have a LipSync file to a format ready to be ready to read by a VO artist.



## Scene-Specific Recording Script
For the missing lines for a specific scenario:
1. Find the specific ink script file you want to get the recording script for in the Project window
2. Right-click on the file
3. Select ‘Export Missing Lines to HTML’


![scene_export_missing_html](https://user-images.githubusercontent.com/12089633/235526863-36196e92-8df9-486c-b2b0-b41686cd209e.png)



Just like the project-wide version, this gives you a script-like summary of all the missing lines separated by Knot, stitch, and character and each line has it’s unique ID appended and it’s emotion and amount if specified before the line.


# Folders


The tags are [‘namespaced’](https://en.wikipedia.org/wiki/Namespace) via the knot names in Ink, so when a new knot is created, the numbering can start over from #01. It’s best practice to use a single knot name for a given scene. You can still use stitch names to separate out sections within a scene.

To keep the file creation simple, we use just these numbers for the audio and lipsync file names and use the folders to separate out these files. That means the VO folders inside <project>/Assets/_VO/ must match the knot names in ink. If you aren’t sure what the folder name should be, note that the Ink Todo List window will show these missing VO files after the ink file has been tagged. (e.g. ‘yuki_intro.266’ means that file ‘266.asset’ LipSync file is missing from the <project>/Assets/_VO/yuki_intro folder)


# Audio Files
## Recording
To create the audio files, it’s best to have the VO artist record a single 32-bit 48000 Hz mono .wav of all the lines in a given knot name and have them pause for a second between each line so they can be easily marked for export.

## Filter
Use these filters to standardize the volume of the audio and make it ready for marking.

1. Open the file in Adobe Audition. (This can also be done in Audacity with equivalent filters/tools.)
2. Select Filter > DeNoise… and adjust the effect until any background hum is removed
3. Click Apply
4. Open the ‘Match Loudness’ window.
5. Select ‘Match To: ITU-R BS.1770-3 Loudness’
6. Click Run


## Marking
To mark up the audio file:
1. Open the ‘Diagnostics’ window
2. Select the ‘Mark Audio’ effect
3. Open settings. These will need to be adjusted based on the audio recorded and the spacing of the voice over artist’s pauses. Use the find levels function, let the computer do the thinking for you.

![marking](https://user-images.githubusercontent.com/12089633/235527912-b77e1275-be2a-41ed-9dc4-cb3f20adb5d3.png)




4. Click ‘Scan’
5. Test the scanned audio to make sure it separated out properly and isn’t cutting off any of the VO pieces. Adjust settings and re-scan until the separation feels right. (Note: Some will need to be adjusted manually; and that's okay.)
6. Click ‘Mark All’


## Numbering
You’ll now need to number the individual marked pieces to match the numbers in the script.
1. Keep the recording script open in a separate window for easy reference.
2. Open the Markers window
3. Double-click on the first marker
4. Hit the spacebar to play the selected audio and make sure it matches a line in the script.
5. If it doesn’t match a line, remove the marker with ‘Delete’
6. If it is a duplicate line, keep the marker that sounds best and remove the others
7. If the line was said slightly differently, be sure to update and save the Ink script since the LipSync system will be using the text to generate the phonemes.
8. Use ‘/’ to edit the marker name and type in the number at the end of the VO line
9. ‘alt + l/r’ key allows for jumping between markers. Very useful shortcut, it becomes muscle memory in no time.

Note: If you want more than one take of the same line, the Unity supports randomizing between multiple versions. There is a tool to rename the `filenumber_(copy)` that windows generates on export. It's quite common to have 3 takes of the same line. Why discard good work?


## Exporting
Now that all the markers have been either numbered or removed, you are ready to export the lines.
1. In the Markers window, select all the markers to be exported
2. Click on the ‘Export’ icon at the top of the Markers window



![export_markers](https://user-images.githubusercontent.com/12089633/235528708-08af9f6b-7963-4143-9740-934b92f821d2.png)



3. Update the Location to your desired destination. I think it's a good habit to export markers into a separate folder first, then drag-and-drop into Unity.
4. Makes sure the export is 32-bit 48000 Hz Mono .ogg and doesn’t include metadata.
![ogg](https://user-images.githubusercontent.com/12089633/235529064-95fdce70-6d48-450e-9a0e-c0400afd3116.png)


5. Click 'Export'.

Note: Be sure to save the tagged original .wav file with metadata so you can keep your tags in case you need to re-export the audio for some reason.


# LipSync Files
Now that the project has the proper audio files in the right place, it’s time to create the LipSync files. Luckily, this too has been automated.

First, make sure that the Lip Sync system is set up. This should be a one-time setup process:
1. Select Window > Rogo Digital > LipSync Pro > AutoSync Setup Wizard
2. Click ‘Auto-Detect Path’
3. Make sure the SoX Sound Exchange Path is set to:
Assets/Rogo Digital/LipSync Pro/AutoSync/SoX Sound Exchange/sox-(version Number)-win32/sox.exe
4. Click ‘Continue’
5. Click ‘Continue’
6. Make sure the MFA Aligner Application Path is set to:
Assets/Rogo Digital/LipSync Pro/AutoSync\Editor\Modules\Montreal Forced Aligner\montreal-forced-aligner-win\bin\mfa_align.exe
7. Click ‘Finish’



Let’s also make sure the LipSync Transcript Table is assigned. This table allows the LipSync system to use alternate words for words it doesn’t recognize:
1. Select Window > Rogo Digital > LipSync Pro > Batch Process
2. Select the ‘AutoSync Settings’ tab on the top.
3. Select ‘Default (English)’ in the list of Presets
4. Make sure the Conversion Table (.csv) is set to ‘LipSync Transcript Table’. If not, drag it in from the root of the <project>/Assets/_VO folder.

![table](https://user-images.githubusercontent.com/12089633/235529342-053eb1c1-7661-4eb7-b97c-cc464a5a7400.png)



1. Select Window > Rogo Digital > Create Missing Lip Sync Files in the Unity project



![create_lipsync](https://user-images.githubusercontent.com/12089633/235529372-1db8bda9-3dfc-4701-936b-b812dad0e1de.png)


2. Verify the list of .wav files that are to be Lip Synced and if it looks good, select ‘Create’.

![mfa_goes_brr](https://user-images.githubusercontent.com/12089633/235530360-fa9071d0-ad29-4967-af5d-5910c7559cb4.png)


3. Wait for the Lip Sync process to complete.
Protip: If you click away from Unity, the LipSync process **will** stop. You must re-focus Unity for it to continue. Time to get some water.

Once all that processing is done, you should now have LipSync files for all your .wav files.

Note: Sometimes LipSync will fail and give a mysterious ‘MFA Application Failed’ error message. Try running ‘Create Missing Lip Sync Files’ again. No idea why, but it doesn’t ‘take’ sometimes.

Note: Very small audio files will sometimes return ‘MFA Application Failed’ error and never create a Lip Sync file. In this case, you’ll need to manually create one. Use [Rogo Digital’s documentation](https://rogodigital.gitbook.io/lipsync-pro/editor-windows-and-inspectors/clip-editor) on how to manually create Lip Sync files.


VO with yells or wordless expressions will often LipSync incorrectly and won’t have proper mouth movement during those wordless expressions. You’ll need to manually edit the Lip Sync files for these VO types.(Or fudge the Ink script until Unity processes it, then change the word back in the Ink script. Nobody will notice, if the lips are slightly wonky for just one line of dialogue, riiiiight?)

If there is an unknown word, an error message will say so. No need to edit the ink script. Instead, add that word to the LipSync Transcript Table.csv file and re-run ‘Create Missing Lip Sync Files’.(Sometimes, you'll be fighting with the transcript table for much longer than is reasonable. Hmmmmmm. Fudge it again, boss)




# VO Delays
Delays are automatically added between voice-over dialog based on the punctuation at the end of a line.

**NOTE:** `\` is special. It is removed from the subtitle text, but tells the dialog system to ADD in a 0.8 second delay.

**NOTE:** `/` is special. It is removed from the subtitle text, but tells the dialog system to REMOVE the delay.

**Last Character**---	**Delay**

`a-z`---0.0 seconds

`-`---0.0 seconds

`.`---0.8 seconds

`?`---0.8 seconds

`”`---0.8 seconds

`’`---0.8 seconds

`~`---0.8 seconds

`;`---0.8 seconds

`:`---0.8 seconds

`)`---0.8 seconds

`]`---0.8 seconds

`other`---0.4 seconds