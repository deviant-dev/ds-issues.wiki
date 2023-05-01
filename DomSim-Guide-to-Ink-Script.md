# Ink Script Commands
These are the custom commands added to Ink Script. For more information on Ink itself, see the Inkle’s how-to guide.

If you want to pull down and modify the DomSim ink scripts, have a look at the DomSim Guide to Github for more information.

Note: You can use all of these in the in-game debug console. While playing, press **Tab** to bring up the console, then type the command. You can also use `help` in the console to show all the available commands.

***


### `/action <action_name>`

Triggers custom GameEvents that specific scenes or systems know about.

Currently supported actions include:

**<action_name>**---	**Description**

* open_journal---	Opens the player’s journal.

* close_journal---	Closes the player’s journal.

* raise_curtains---	Raises the curtains in the Head Mistress’ auditorium.

* force_dice---	Forces the dice to all cups so Nega can cheat.

* equip_cock---	Equips the player’s penis or strap-on, depending on gender.

* restart---	Restart the demo.


### `/ambient <track>`

Sets the ambient audio loop. Options are found in the Audio Ambient Bucket. 

For a complete list: `/list ambient`.

**<**track**>**---	**Description**

* crowd---	Murmuring crowd sounds used in the Auditorium.

* orgy---	Orgy sounds used in the Goddess’ intro.

* rain---	Rain sounds used in the Goddess’ bedchamber and entry.

* none or off---	Turns off the ambient sound.


### `/character <name> [<perform> [<emotion> [<intensity>]]]`

Selects a character to focus on and optionally set their current performance and emotion. For a complete list: **/list characters**. 

For performance options, see **/perform** and for emotion options, see **/emotion** below.


### `/emotion <emotion> [<intensity>]`

Sets the focused characters current facial expression. 

If set, **<intensity>** will determine the amount of the expression to apply over neutral. 
(Range from 1 to 100. Default is 100)






### `/list <bucket>`

Lists out the items in a specific bucket of assets.

**<**bucket**>**---	**Description**

* actions---	List of actions available for the `/action` command.

* ambient---	List of ambient audio tracks available for the `/ambient <track>` command.

* music---	List of music audio tracks for the `/music <track>` command.

* characters---	List of available characters available for the `/character <character_name>` command.

* choices---	List of all `[choice]` options available for scripting.

* commands---	List of all `/command` options available for scripting.

* performances---	List of all available performances for the `/perform <performance>` command.

* poses---	List of all available player poses for the `/pose <pose_name>` command.

* scenes---	List of all available scenes for the `/scene <room>.<staging>` command.

* vo---	List of all available VO lines available. (Warning: Very long).


### `/load [<save_slot>]`

Loads the most recent save or the specified save slot.


### `/log <message>`

Displays <message> in the console.


### `/logWarning <message>`

Displays <message> in the console as a warning.


### `/logError <message>`

Displays <message> in the console as an error.


### `/lookat <target>`

Tells the focused character to look at the specified target. Current targets include ‘player’ or a character name.


### `/music <track>`

Sets the music audio loop. Options are found in the Audio Music Bucket. 

For a complete list: `/list music`.

**<**track**>**---	**Description**

* entry---	Music used in the intro and entryway.

* goddess---	Goddess’ theme music.

* headmistress---	Headmistress’ theme music.

* nega---	Nega’s theme music.

* nega-reward---	Nega’s reward theme music.

* yuki---	Yuki’s theme music.

* none or off---	Turns off the music.


### `/notify title="<title>" [text="<text>"]`

Puts up a notification box with a title and optional text. 

Best to have it include a question like “Understood?” and have a **[yes]** choice immediately after so the player can read it at their own speed.


### `/open_link <url>`

This opens a web page to the specified **<url>**. 

This is currently used to open the page with the access code when trying to enter an early access area.


### `/perform <performance> [<emotion> [<intensity>]]`

This tells the focused character to perform an animation. 

This can also sometimes include sounds, such as performances of the ‘crowd’ character in the Headmistress’ auditorium. 

See `/list performances` for a complete list.

Additionally, you can add an optional emotion and emotion intensity. See `/emotion` above.


### `[pose:<pose_name>]`

When this choice is available, the player is shown Pose Tracker UI so they see how close they are to the proper pose. 

When the player holds the pose for a second, the associated **[pose]** choice is chosen.

Note: You can have more than one **[pose]** choice. These will show up as two or more pose trackers and the name of the pose will appear under each tracker.

Here are some examples. For a full list, see the DomSim Guide to Player Poses or use **/list poses**.


### `/quit`

Immediately quits the game.


### `/recenter`

Recenters the player or the last used **[move]** or starting spawn point.


### `/scene <room>.<staging>`

Loads the two Unity scenes that make up a fully assembled scene in the game. 

The `<room>` part of the name is the room that the scene takes place in. 

The `<staging>` part of the name is the name of the staged scene that contains the layout of elements in the room like the player’s spawn location, move location, and starting scene characters.

Note: You can use `/scene none` to load an empty scene. 

This is sometimes necessary if you want to transition back to the spawn point of the existing scene (such as for replaying a scene for testing purposes).


### `/sound <sound_name>`

Plays a one-off audio file. 

Options are found in the Sound Bucket. 

For a complete list: `/list sounds`.

**<sound_name>**---	**Description**

slap	The slap sound used for inappropriate touching.

### `/wait [<seconds>]`

Waits for a set amount of time before continuing. 

This is the equivalent of using the `[continue]` choice. 

`<seconds>` determines how long to wait. 

If not included, `/wait` will pause for 1 second.


## Ink Script Choices


### `[character-choice:<choice>]`

Determines the player’s gender choice in the Hallway scene. 

Currently, the options are ‘male’ and ‘female’. 

Eventually, we hope to include ‘futa’ and break out pronouns and voice as separate options.

**<**choice**>**---	**Description**
* male---	Chooses the male voice, body, and pronouns.
* female---	Chooses the female voice, body, and pronouns.
* pet--- (in-progress)	Chooses the female voice, body, and pronouns, but with a penis.


### `[continue] / [continue:<seconds>]`

A ‘wait’ choice that is usually used represents no pause. Waits for **<seconds>** then selects the **[continue]** choice. Default is 0 seconds.

This is sometimes used in the middle of a long section of dialog to break up the text when testing in the editor. It is also used to ‘scope’ choices.

For example, the **[yes]** and **[no]** choices will be tracked and detected before the character has finished speaking. If there is a lot of dialog, then the player might accidentally trigger **[yes]** or **[no]** earlier than desired. By using a **[continue]** choice, the **[yes]** and **[no]** are scoped down to just the lines after the **[continue]** choice.


### `[distracted] / [pay-attention]`

These two choices are driven by the Focused Character’s head and whether or not it is inside an area around the center of the player’s field of view. A 1-second timer determines if they are ‘distracted’ (looking away from the Focused Character for more than 1 second) or ‘paying attention’ looking at the Focused Character for more than 1 second).
* **[distracted]** - If this choice is available, it is triggered by the player looking away from the Focused Character for more than 1 second.
* **[pay-attention]** - If this choice is available, it is triggered by the player looking at the Focused Character for more than 1 second. This is usually used after the player has triggered the **[distracted]** choice to see when they look back.


### `[hold] / [roll]`
These two are used in Nega’s dice game.
* **[hold]** is selected when the player grabs the dice from Nega by pulling the trigger/pressing the mouse button.
* **[roll]** is selected when the player releases the dice to roll them by releasing the trigger or mouse button.


### `[move] / [move:<location>] / [move:<location> (<status>)]`

Triggered when the player moves to a location. The choice itself also determines if the move location is visible. All move locations are hidden until a **[move]** is available. If **<location>** is specified, then only those locations matching the **<location>** name are visible. When a player move to those locations, it selects the associated **[move]** choice.

The <status> portion allows the move location to show it’s current status. If the [move] choice isn’t there at all, then it is invisible and disabled.

**<**status**>**---	**Description**
* unlocked---	Available for the player to use it. (default)
* under_construction---	Currently unavailable with a lock on it and an ‘under construction’ tag.
* early_access---	Shows with the ‘early access’ tag. Available if the early access code has been entered or will ask for the code if it hasn’t been entered yet.


### `[react-success] / [react-fail]`

This is used for testing the player for a ‘sudden jerk’ such as testing it the player is reacting appropriately to being slapped or spanked.

* **[react-success]** is chosen when the player reacts in time.

* **[react-fail]** is chosen when the player fails to react in time. (Like a very short [timeout].)


### `[timeout] / [timeout:<seconds>]`

A ‘wait’ choice that is used as a way to tell when the player is indecisive. Waits for **<seconds>** then selects the **[timeout]** choice. Default is 7 seconds.


### `[yes] / [no]`

These two choices are the default yes/no options for the player.

* **[yes]** responds to the player’s head nod (up and down)
* **[no]** responds to the player’s head shake (left and right)


### `[wait] / [wait:<seconds>]`

A ‘wait’ choice that usually represents a short pause or used for explicit timing. Waits for <seconds> then selects the [wait] choice. Default is 1 second. If used as the only choice, this acts exactly the same as using the /wait command.


## Other Ink Script Info

### VO Delays
Delays are automatically added between voice-over dialog based on the punctuation at the end of a line.
**Last Character**	**Delay**
.
?
”
’
\
~
;
:
)
]	0.8 seconds

Note: ‘\’ is special. It is removed from the subtitle text, but tells the dialog system to add in the 0.8 second delay.
a-z
-
/	0 seconds

Note: ‘/’ is special. It is removed from the subtitle text, but tells the dialog system to remove the delay.
other	0.4 seconds



***

**<emotion>**

Neutral---	Default ‘idle’ expression.

![neutral](https://user-images.githubusercontent.com/12089633/235488722-a2504997-d818-4d84-a733-0f37e59f073b.png)


Amused	Soft smile/smirk with soft eyes. One rised eyebrow.

![amused](https://user-images.githubusercontent.com/12089633/235488738-2aa341b8-f79b-4cfc-b055-79e70da7c225.png)


Happy	Smiling with narrowed eyes.

![happy](https://user-images.githubusercontent.com/12089633/235488752-ef5378ad-644f-442a-a6b5-fdba02d9ee73.png)


Excited	Open mouth, eyebrows up, eyes wide.

![excited](https://user-images.githubusercontent.com/12089633/235488765-c3f2bfaa-d395-4382-a277-19dc6bce1d5d.png)


Aroused	Lidded 'hungry' eyes. Mouth parted or bitten lip.

![aroused](https://user-images.githubusercontent.com/12089633/235488780-25ee902d-7e6b-4700-92aa-4cf14af6f970.png)


Skeptical	Pursed lips with raised eyebrow, narrowed eyes.

![skeptical](https://user-images.githubusercontent.com/12089633/235488798-f9741f34-f207-4541-bda6-d0d7dbfccead.png)


Scared	Eyes wide, mouth parted, corners down, eyebrows raised.

![scared](https://user-images.githubusercontent.com/12089633/235488809-450763a4-2101-42a7-8102-dae7310efe69.png)


Disgusted	Furrowed brow, deep frown or curled lip, pinched nose. Pursed mouth.

![disgusted](https://user-images.githubusercontent.com/12089633/235488821-3f2388f3-9fcd-4eca-8766-51b8375cefce.png)


Angry	Furrowed brow. Narrowed eyes. Curled lip.

![angry](https://user-images.githubusercontent.com/12089633/235488896-79bf0ba8-9ba8-4253-a533-512d90bcf6ad.png)


Sad	Inner eyebrows up and furrowed. Frown. Pursed lips.

![sad](https://user-images.githubusercontent.com/12089633/235488922-fb95e50c-1733-4e03-b966-f7ad30de5fc2.png)




***

**<pose_name>**	**Description**	**Picture**

kneel	Kneeling down, hands on thighs, head level

![kneel](https://user-images.githubusercontent.com/12089633/235490373-67f33990-0aca-45a8-b4e3-0dc0d69b5f38.png)


lay_down	Lying face up on floor, hands at side, head on floor

![lay_down](https://user-images.githubusercontent.com/12089633/235490386-8d9ad7e4-c306-4c4a-b9eb-6434aba549ac.png)


prone	Lying face down on ground, hands together above head

![prone](https://user-images.githubusercontent.com/12089633/235490402-d57b72c9-e029-46b9-bfb7-86782c9abfe6.png)


raised_chin	Standing upright, both hands behind back at waist level

![raised_chin](https://user-images.githubusercontent.com/12089633/235490416-a5a8539b-5852-4f4d-8bad-13fccce44034.png)


present_kneel	Kneeling down, hands on top of head, looking forward

![present_kneel](https://user-images.githubusercontent.com/12089633/235490426-44fca65c-2380-492a-972a-a0507657bb3b.png)









