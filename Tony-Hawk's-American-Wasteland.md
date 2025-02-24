A modified version of the [Tony Hawk's Pro Strcpy](https://github.com/grimdoomer/TonyHawksProStrcpy) can be used with the Xbox 360 version of Tony Hawk's American Wasteland to run the bad update exploit. The following sections contain information on how to run and compile the Tony Hawk's American Wasteland game save files for use with the bad update exploit.

> [!NOTE]
> Currently only the NTSC version of Tony Hawk's American Wasteland is supported.

> [!NOTE]
> The exploit is based around the release version of the game. I don't believe a title update was every released for this game but if one was you'll need to clear that from your HDD before running the exploit.

## Save Game Exploit
To run the bad update exploit using the pre-made exploit files found in the releases section follow these steps:
1. Plug a USB stick into your PC and format it as Fat32. Warning: this will erase all data currently on the USB stick.
2. Download the BadUpdateExploit-USB-Retail.zip archive from the releases section and extract the contents to the root of the USB stick. The Content and BadUpdatePayload folders should be in the root of the USB stick.
3. Copy your homebrew default.xex file into the BadUpdatePayload folder on the USB stick. The xex file must be in retail format and have all restrictions removed.
4. Plug the USB stick into your Xbox 360 console, sign into the "Player 1" profile, and launch Tony Hawk's American Wasteland. If the "Player 1" profile doesn't show up you either formatted the USB stick incorrectly or the folder structure is incorrect (the Content and BadUpdatePayload folders should be in the root of the USB stick).
5. At the main menu choose "Free skate" and once you get to the level select screen go to the very bottom of the level list and choose "custom park" and load the "Hack Xbox" park file.
6. Press "start game" and the exploit should trigger during the loading screen. It can take up to 20 minutes for the exploit to run before launching your homebrew default.xex file. See TODO for information on what the ring of light colors mean and how to tell if the exploit was successful or not.

# Compiling
To compile the patch file and build the game save files you'll need XePatcher 3.1 (or newer) which can be found in the Tools.zip archive in the Releases section, and the TonyHawkSaveSigner.py python script found in the [Tony Hawk's Pro Strcpy](https://github.com/grimdoomer/TonyHawksProStrcpy) repository. 

You'll also need an Xbox 360 container/save game tool that can extract/inject files into Xbox 360 game saves and resign them. See the [Game Save Signing](#game-save-signing) section for more information. This repository is not focused on how to resign the game save files and assumes you already have knowledge of how to do this.

## Step 1: Extracting the save file
Open the `Stage1\TonyHawksAmericanWasteland\Retail\E00000A95A946494\415607D4\00000001\Hack Xbox-Park` file in an Xbox 360 container tool. Extract the "Hack Xbox-Park" file inside of the container (I'll refer to the extracted file as "hack_xbox.prk" from here on).

Unpack the hack_xbox.prk save file (byte flip) using the following command:
```
python TonyHawkSaveSigner.py thaw xbox360 <hack_xbox.prk file> -u
```

You should get the following output:
```
Save status: packed
Save is now unpacked
```

Save file status MUST be unpacked or the patch will not apply correctly.

## Step 2: Patching
Next you can apply the patch using the following XePatcher command:
```
XePatcher.exe -p <Stage1\TonyHawksAmericanWasteland\BadUpdateExploit.asm> -proc ppc --defsym <build flavor>=1 --defsym TONY_HAWK_AW=1 --include "<common folder>"

Ex: XePatcher.exe -p "X:\Xbox360BadUpdate\Stage1\TonyHawksAmericanWasteland\BadUpdateExploit.asm" -proc ppc --defsym RETAIL_BUILD=1 --defsym TONY_HAWK_AW=1 --include "X:\Xbox360BadUpdate\Common"
```
See [Build Configuration](https://github.com/grimdoomer/Xbox360BadUpdate/wiki/Compiling#build-configuration) for possible values for the `build flavor` parameter.

## Step 3: Re-packing and rebuilding the save file
Next you must re-pack and fix the checksums on the save file using the following command:
```
python TonyHawkSaveSigner.py thaw xbox360 <save file>
```

You should get the following output:
```
Save status: unpacked
Save is now packed
Header checksum: Valid
Data checksum: Fixed
Successfully signed 'hack_xbox.prk'
```

Finally, you can use your Xbox 360 container/game save tool to inject the hack_xbox.prk file back into the "Hack Xbox-Park" container file. Note the file inside of the container must have its original file name (ie: you want to replace the file in the container and not inject the hack_xbox.prk file as a new file). **You MUST also resign the container file after modifying it or it will show up as damaged/corrupted.**

# Game Save Signing
Xbox 360 game saves are stored in a container file that has a strong cryptographic signature applied. To resign the game save files you'll need an Xbox 360 container/save game tool that can extract/inject files into Xbox 360 game saves and resign them. These tools also require an Xbox 360 keyvault file to resign game save files and will typically come with a retail keyvault file included. Additionally, the game save and Xbox 360 gamer profile must have matching profile IDs or else the game save won't get detected.

This repository is not focused on how to resign the game save files and assumes you already have knowledge of how to do this. The profile/game save files included in the repo are already patched and resigned and only need to be copied to a USB stick to use on your console.