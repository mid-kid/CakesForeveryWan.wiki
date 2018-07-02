In order to make CakesFW work you need the following files:
* [The latest version of Cakes](https://github.com/mid-kid/CakesForeveryWan/releases)
* [firmware.bin and cetk for Old3DS](https://raw.githubusercontent.com/mid-kid/CakesForeveryWan/master/firmurls) (Rename the `00000050` file into `firmware.bin`)
* [firmware.bin and cetk for New3DS](https://raw.githubusercontent.com/mid-kid/CakesForeveryWan/master/firmurls) (Rename the `0000001F` file into `firmware.bin`)

***

## Step 1: Setup your SD card
Copy all the files from the cakes.zip file into the root of the SD card. Next place the `slot0x11key96.bin` and `slot0x05KeyY.bin` into the root of the SD card, the `firmware.bin`, `cetk` and `firmkey.bin` files in the cakes folder and remove all the .here files.

## Step 2: Launch CakesFW
The most common way to launch a CFW is with the [Homebrew Launcher](http://smealum.github.io/3ds/). (However you can use other exploids like MSET or A9LH too.)
Boot into the Homebrew Launcher with the entrypoint of your choice, and simply select the CakesFW icon. (If you nothing but a blackscreen, you might want to repeat this step.)

## Step 3: Setup the CFW
Now you see the Cakes menu, now you can do the following things;
* `Boot CFW` Select this to boot into the CFW.
* `Select Patches` Here you can enable/disable all the installed .cake patches. [More info](https://github.com/mid-kid/CakesForeveryWan/wiki/The-.cake-patches)
* `More options...` Here you can toggle some simple options like autobooting and select what Emunand you like to boot.
* `Version info` This is nothing special, it just tells you what version of CakesFW you are using and your NATIVE_FIRM verison.