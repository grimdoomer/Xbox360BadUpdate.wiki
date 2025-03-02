This section contains information on how to run the exploit and what the various LED patterns mean while it's running. This exploit can be triggered using one of the following games:
- Tony Hawk's American Wasteland (NTSC)

## Running the Exploit
To run the exploit you will need the following:
- An Xbox 360 console on dashboard version 17559.
- A USB stick.
- One of the supported games listed above.

### Setting up the USB stick
Start by plugging the USB stick in a PC and formatting it to FAT32. Next download the Xbox360BadUpdate-Retail-USB.zip file from the releases section and extract the files. Copy the contents of the folder matching the game you want to use for the exploit to the root of the USB stick. Ex: if you're using Tony Hawk's American Wasteland copy the contents of the Tony Hawk's American Wasteland folder to the root of the USB stick. The root of the USB stick should contain the following files/folders: BadUpdatePayload, Content, name.txt.  

![image](https://github.com/user-attachments/assets/879610da-3f67-44de-bbef-9660743ec6e6)

Next you'll need to place your unsigned executable file into the BadUpdatePayload folder and name it "default.xex" (replace any existing file that may be there). This can be any executable file you want (ex: FreeStyleDash, etc.), ideally someone would eventually write a post-exploit payload to add in all the quality of life patches you get when using the RGH exploit and you'd use this executable. **Regardless of what executable you use it must be in retail format and have all restrictions removed from it**. You can achieve this by using the following XexTool command:
```
XexTool.exe -m r -r a <xex file>
```

For demonstration purposes a sample unsigned executable file has been provided in the BadUpdatePayload folder.

### Loading the Hacked Game Save
Next plug the USB stick into your Xbox 360 console, power it on, sign into the player 1 profile, and launch the game you'll be using for the exploit. The next steps are game specific so follow the steps for the game you're using. Once the exploit process starts the ring of light on the console will flash different colors and patterns

#### Tony Hawk's American Wasteland
1. Run Tony Hawk's American Wasteland. Once at the main menu select "High Score/Free Skate", if you're asked to load last game progress select "no". Continue through the menu screens until you get to the level select screen. 

2. Once there scroll to the very end of the list and select the "Created Park" option, and then "Load Park". When asked if you want to replace unsaved park, select yes. The game will scan your storage devices for save files and you should see "Hack Xbox" in the list of available custom parks. Select the "Hack Xbox" park file, after the save file is loaded select the "Play Park" option and the exploit process will begin.

## LED Patterns and Meanings
While the exploit is running it will flash different colors and patterns on the console's ring of light to indicate progress. The following section breaks down what the different patterns and colors mean. Note: if you're running this on a slim console the ring of light doesn't have orange LEDs so the patterns will always be green in color. However, the meaning of the patterns are still valid (just ignore the colors).

