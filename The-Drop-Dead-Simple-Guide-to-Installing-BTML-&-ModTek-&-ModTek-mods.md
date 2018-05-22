# Installing BattleTech Mod Loader

BTML releases are hosted on GitHub [here](https://github.com/Mpstark/BattleTechModLoader/releases). Make sure that you are downloading the actual release (will be something like "BattleTechModLoader-v0.2.0.zip") instead of the source. Check the zip file, it should contain an `.exe` and a couple `.dll`s.

Find where BattleTech has been installed to. You're looking for a folder called `BATTLETECH`. Default paths are:

* Steam: `Steam\steamapps\common\BATTLETECH\`
* GOG Galaxy: `GOG Galaxy\Games\BATTLETECH\`

In this directory, there will be a directory: `BATTLETECH\BattleTech_Data\Managed\`. It will have lots of `.dll` files in it, including the one that we'll be injecting into: `Assembly-CSharp.dll`.

Drag all of the files from the downloaded BTML zip into this folder. There should be `0Harmony.dll`, `BattleTechModLoader.dll` and `BattleTechModLoaderInjector.exe`.

Run `BattleTechModLoaderInjector.exe` after it has been moved into the directory `BATTLETECH\BattleTech_Data\Managed\`. It'll pop open a console window and inject into `Assembly-CSharp.dll` after backing it up. The file may be a little smaller after injecting, that's normal.

Whatever you do, do not ever put `BattleTechModLoader.dll` or `0Harmony.dll` into the `BATTLETECH\Mods` folder. This will create an infinite loop of BTML loading itself -- it's not pretty.

BTML is now installed.

# ModTek

Download `ModTek.dll` from the GitHub Releases page [here](https://github.com/Mpstark/ModTek/releases). This is not in a zip folder or compressed, it's just a `.dll` file.

Navigate back to `BATTLETECH\`. If there isn't a `BATTLETECH\Mods\` folder, create it. Move `ModTek.dll` into the `BATTLETECH\Mods\` folder.

ModTek is now installed. If BTML is also installed and injected, ModTek will add a "/W MODTEK" with the ModTek version number to the games main menu version number in the bottom left.

# Installing a ModTek Mod

Download the ModTek mod that you want to install. It'll probably in a zip file as a single folder. Extract the folder to `BATTLETECH\Mods\`.

The resulting mod-folder must have a `mod.json` file in the first level -- something like this: `BATTLETECH\Mods\ModThatYouJustDownloaded\mod.json`. If it does not, then something is wrong, maybe your mod-folder contains the actual mod folder. If this is the case, just move the contents down a level.

Your ModTek mod is now installed.