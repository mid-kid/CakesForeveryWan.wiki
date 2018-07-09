Features: 

 - As a short introduction: CakesFW is a modular CFW for the Nintendo 3DS (also supports 2DS, new3DS, and new2ds of course).

 - What do I mean by 'modular'? It means that patches are stored in a specific format (.cake files) that Cakes reads in your '/cakes/patches' directory and applies only those that you select.
Want to use an emuNAND but don't like signature patches? Just don't select signature patches and that's it!

It also decrypts its firmware files on-the-fly, which means no illegal file downloading at all, everything is downloaded from the official Nintendo CDN.

 - Features AGB and TWL FIRM patching, to play unsigned titles.

 - Can patch FIRM modules, which means 3ds_injector-like replacements can be instantly applied to Cakes, with pretty much no effort required at all!

Requirements

 - CakesFW requires either a 9.2 3DS + The Homebrew Launcher or one that has [arm9loaderhax](https://github.com/delebile/arm9loaderhax). If you're interested in installing it, check out [Plailect's guide](https://github.com/Plailect/Guide/wiki).
Or use the new exploit boot9strap follow https://3ds.hacks.guide to install it(keep in mind Cakesfw using boot9strap only supports n3ds at the moment.)
 - Supports both new 3DS as well as regular 3DS / 2DS (XL vs non-XL doesn't make a difference.(this is for other exploits that aren't boot9strap/sighax)

 - You need the correct firmware files for your model, which can be found [here](https://github.com/mid-kid/CakesForeveryWan/blob/master/firmurls), as well as the cetk file. Just drop it in the '/cakes' directory in your SD card.

 - In case you want to play non-signed AGB (GBA) or TWL (DSi) titles you also have to get the AGB_FIRM or TWL_FIRM files, from the link above as well. Download the specific one for your model and rename it to 'agb_firmware.bin' and 'agb_cetk' or 'twl_firmware.bin' and 'twl_cetk'.

When you have all of this ready, check out the Running page.