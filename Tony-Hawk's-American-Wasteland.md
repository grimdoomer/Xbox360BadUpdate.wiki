A modified version of the [Tony Hawk's Pro Strcpy](https://github.com/grimdoomer/TonyHawksProStrcpy) exploit can be used with the Xbox 360 version of Tony Hawk's American Wasteland to run the bad update exploit. The following sections contain information on how to run and compile the Tony Hawk's American Wasteland game save files for use with the bad update exploit.

> [!NOTE]
> The exploit is based around the release version of the game. I don't believe a title update was every released for this game but if one was you'll need to clear that from your HDD before running the exploit.

# Compatible Versions
> [!IMPORTANT]
> The exploit only works with the Xbox 360 version of Tony Hawk's American Wasteland. The Original Xbox version will **not** work for this.

You can tell if your version of the game is compatible by checked the disc ID printed on the right side of the disc underneath the trademark text:

![image](https://github.com/user-attachments/assets/ffecf53f-9e91-455c-953b-58ea074b540a)

The following versions/regions of the game have been confirmed to work (XX indicates the country code and can be ignored):
- NTSC/PAL 81053.101.XX
- NTSC/PAL 81053.206.XX

>[!TIP]
> If your version/region of the game isn't listed above it may still work with the exploit but it hasn't been confirmed. The only way to know is to **try it yourself**. If you run the exploit and the LEDs reach the [stage 2 indicator](https://github.com/grimdoomer/Xbox360BadUpdate/wiki/How-To-Use#stage-2) or further then it's most likely compatible and will work.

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

**Save file status MUST be unpacked or the patch will not apply correctly**.

## Step 2: Patching
Next you can apply the patch using the following XePatcher command:
```
XePatcher.exe -p <Stage1\TonyHawksAmericanWasteland\BadUpdateExploit.asm> -proc ppc -bin <hack_xbox.prk file> --defsym <build flavor>=1 --defsym TONY_HAWK_AW=1 --include "<common folder>"

Ex: XePatcher.exe -p "X:\Xbox360BadUpdate\Stage1\TonyHawksAmericanWasteland\BadUpdateExploit.asm" -proc ppc -bin "X:\Xbox360BadUpdate\Stage1\TonyHawksAmericanWasteland\Retail\hack_xbox.prk" --defsym RETAIL_BUILD=1 --defsym TONY_HAWK_AW=1 --include "X:\Xbox360BadUpdate\Common"
```
See [Build Configuration](https://github.com/grimdoomer/Xbox360BadUpdate/wiki/Compiling#build-configuration) for possible values for the `build flavor` parameter.

## Step 3: Re-packing and rebuilding the save file
Next you must re-pack and fix the checksums on the save file using the following command:
```
python TonyHawkSaveSigner.py thaw xbox360 <hack_xbox.prk file>
```

You should get the following output:
```
Save status: unpacked
Save is now packed
Header checksum: Valid
Data checksum: Fixed
Successfully signed 'hack_xbox.prk'
```

> [!WARNING]
> Once you repack the hack_xbox.prk save file you cannot re-apply the patch to it without first unpacking it. If you need to apply the patch multiple times (i.e.: during development/testing) it's recommended to use the -o parameter for XePatcher to save the patched file with a new name (leaving the original bin file untouched).

Finally, you can use your Xbox 360 container/game save tool to inject the hack_xbox.prk file back into the "Hack Xbox-Park" container file. Note the file inside of the container must have its original file name (ie: you want to replace the file in the container and not inject the hack_xbox.prk file as a new file). **You MUST also resign the container file after modifying it or it will show up as damaged/corrupted.**

# Game Save Signing
Xbox 360 game saves are stored in a container file that has a strong cryptographic signature applied. To resign the game save files you'll need an Xbox 360 container/save game tool that can extract/inject files into Xbox 360 game saves and resign them. These tools also require an Xbox 360 keyvault file to resign game save files and will typically come with a retail keyvault file included. Additionally, the game save and Xbox 360 gamer profile must have matching profile IDs or else the game save won't get detected.

This repository is not focused on how to resign the game save files and assumes you already have knowledge of how to do this. The profile/game save files included in the repo are already patched and resigned and only need to be copied to a USB stick to use on your console.