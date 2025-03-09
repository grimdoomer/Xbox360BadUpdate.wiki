This section contains information on how to run the exploit and what the various LED patterns mean while it's running. This exploit can be triggered using one of the following games:
- Tony Hawk's American Wasteland (NTSC/PAL/RF see [here](https://github.com/grimdoomer/Xbox360BadUpdate/wiki/Tony-Hawk's-American-Wasteland#compatible-versions) for how to identify your version/region)
- Rock Band Blitz (arcade trial or full game, see [here](https://github.com/grimdoomer/Xbox360BadUpdate/wiki/Rock-Band-Blitz) for more information)

## Running the Exploit
To run the exploit you will need the following:
- An Xbox 360 console on dashboard version 17559.
- A USB stick.
- One of the supported games listed above.

### Setting up the USB stick
Start by plugging the USB stick in a PC and formatting it to FAT32. Next download the Xbox360BadUpdate-Retail-USB.zip file from the releases section and extract the files. Copy the contents of the folder matching the game you want to use for the exploit to the root of the USB stick. Ex: if you're using Tony Hawk's American Wasteland copy the contents of the Tony Hawk's American Wasteland folder to the root of the USB stick. The root of the USB stick should contain the following files/folders: BadUpdatePayload, Content, name.txt.  

![image](https://github.com/user-attachments/assets/879610da-3f67-44de-bbef-9660743ec6e6)

Next you'll need to place your unsigned executable file into the BadUpdatePayload folder and name it "default.xex" (replace any existing file that may be there). This can be any executable file you want (ex: BootXell.xex, etc.), ideally someone would eventually write a post-exploit payload to add in all the quality of life patches you get when using the RGH exploit and you'd use this executable. 

**Regardless of what executable you use it must be in retail format and have all restrictions removed from it**. You can achieve this by using the following XexTool command:
```
XexTool.exe -m r -r a <xex file>
```

For demonstration purposes a sample unsigned executable file has been provided in the BadUpdatePayload folder.

### Disconnecting from Xbox Live
Running this exploit while you are connected to Xbox Live can result in a permanent console ban.

Before running this exploit, unplug any ethernet cables and forget any saved Wi-Fi network from the Network Settings in the Dashboard.

### Loading the Hacked Game Save
Next plug the USB stick into your Xbox 360 console, power it on, sign into the player 1 profile, and launch the game you'll be using for the exploit. The next steps are game specific so follow the steps for the game you're using. 

* Rock Band Blitz has no "Player 1" profile included, you can sign into any offline/local profile or run the game completely signed out.

Once the exploit process starts the ring of light on the console will flash different colors and patterns which are explained below. When the exploit finishes the ring of light will light up all segments in green and run your unsigned executable file. The exploit only has a 30% success rate and can take up to 20 minutes to trigger successfully. If 20 minutes has passed and the exploit hasn't triggered you'll need to reboot your console and restart the process. You may need to do this a few times before the exploit triggers successfully.

It's possible (although extremely rare) your console will display a system error screen with a number on it. This is a debug feature of the exploit to tell the user something went wrong. The "Error Code" section below will explain what each of the error code values mean.

#### Tony Hawk's American Wasteland
> [!IMPORTANT]
> Regardless of the region of the game used you must set your console's system language to english or the exploit will not work.

1. Run Tony Hawk's American Wasteland. Once at the main menu select "High Score/Free Skate", if you're asked to load last game progress select "no". Continue through the menu screens until you get to the level select screen. 

2. Once there scroll to the very end of the list and select the "Created Park" option, and then "Load Park". When asked if you want to replace unsaved park, select yes. The game will scan your storage devices for save files and you should see "Hack Xbox" in the list of available custom parks. Select the "Hack Xbox" park file, after the save file is loaded select the "Play Park" option and the exploit process will begin.

#### Rock Band Blitz
> [!WARNING]
> If you have a collection of Rock Band 1, 2 or 3 DLC or custom songs, please move them to another drive and keep that drive disconnected when running the exploit.

1. Run Rock Band Blitz. Once you're at the title screen, press A. You should see "Running exploit..." and the exploit process will begin. The menu will continue animating and the music will keep playing.

If it freezes, see the [game-specific page](https://github.com/grimdoomer/Xbox360BadUpdate/wiki/Rock-Band-Blitz) for more information.

## LED Patterns and Meanings
While the exploit is running it will flash different colors and patterns on the console's ring of light to indicate progress. The following section breaks down what the different patterns and colors mean. 

> [!NOTE] 
> If you're running this on a slim console the ring of light doesn't have orange LEDs so the patterns will always be green in color. However, the meaning of the patterns are still valid (just ignore the colors).

The following image shows the number values associated with each LED segment on the ring of light. Regardless of the orientation of your console (standing vs laying flat) the LED segment representing the player 1 controller will always be #1.

![image](https://github.com/user-attachments/assets/46ec3dda-bcfd-4c36-9ea7-b9c9c315c967)

The following ascii pattern will be used to indicate which segments are lit by what colors, where O=orange, G=green, X=not lit. For example, the pattern displayed above where segment #1 is lit green would be indicated by the following pattern:
```
G|X
X|X
```

### Stage 1
```
O|X
X|X
```
Indicates stage 1 (the game save exploit) has achieved ROP execution.

### Stage 2
```
O|O
X|X
```
Indicates stage 2 has started running.

### Stage 3 (part 1)
```
O|O
O|X
```
Indicates stage 3 has started running.

```
O|X  X|O
X|O  O|X
```
Either diagonal segments indicate the block write race condition has been won. When stage 3 is executing it will periodically alternate diagonal patterns to indicate when a block write has occurred. This pattern will likely flash many times before the exploit triggers successfully.

```
G|G
G|X
```
Stage 3 has completed the exploitation process and will attempt to run stage 4 in hypervisor mode.

### Stage 4
```
O|O
O|O
```
Stage 4 payload has started running.

### Stage 3 (part 2)
```
G|G
G|G
```
Stage 4 has completed successfully and the exploit process is completed.

## Error Codes
If something goes wrong during the stage 3 part of the exploit that prevents it from running a system error screen will be shown with a number on it. The meaning of each number is indicated below.

![image](https://github.com/user-attachments/assets/feaeca5a-05fc-46b3-994f-9c378f7719f2)

|Error Code|Meaning|
|----|----|
|00, 01, 02|Failed to open or read update_data.bin from the BadUpdatePayload folder. Most likely the file is missing, corrupt, or the USB stick could not be read.|
|03, 04, 05|Failed to open or read BadUpdateExploit-4thStage.bin from the BadUpdatePayload folder. Most likely the file is missing, corrupt, or the USB stick could not be read.|
|06, 07, 08|Failed to lock and thrash CPU L2 cache.|
|09, 10|Failed to obtain ciphertext for malicious data.|
|11, 12, 13, 14, 15|Out of memory when allocating space for various update buffers.|
|16|Failed to open or read xke_update.bin from the BadUpdatePayload folder. Most likely the file is missing, corrupt, or the USB stick could not be read.|
|17|Failed to create payload worker thread.|
|18|Stage 4 exploit payload failed to run.|

It's extremely rare that these errors will appear and are most likely to missing or corrupt files on the USB stick.