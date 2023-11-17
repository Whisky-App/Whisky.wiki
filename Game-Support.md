Many games will work out of the box, but some are more tricky. Things that frequently cause issues with Wine are 3rd party launchers, anti-cheats, and online services. Some of these games have workarounds, and some do not.

## Honaki: Star Rail
- Create a new Window 10 bottle
- Install Honkai: Star Rail as normal
- `Rm9sbG93IHRoZSBpbnN0cnVjdGlvbnMgYXQ6IGh0dHBzOi8vY29kZWJlcmcub3JnL21rcnN5bTEvamFkZWl0ZQ==`

## Genshin Impact
- Create a new Windows 10 bottle
  > **Note**\
  > It is recommended to use specific launchers to make the patching process easier (Yaagl).
- Install Genshin Impact as normal
- `Rm9sbG93IHRoZSBpbnN0cnVjdGlvbnMgYXQ6IGh0dHBzOi8vbm90YWJ1Zy5vcmcvS3JvY2svZGF3bg==`

## Cities: Skylines 2
- Create a new Windows 10 bottle
- Install in Steam as normal
- Go back to Whisky, and press File > Kill All Bottles
- On your bottle click `Winetricks...`
- Run the following command\
  `dotnet48 win10`
  > **Note**\
  > This WILL require user interaction and will likely take a rather long time to complete
- Find `Bottle/drive_c/Program Files (x86)/Steam/steamapps/common/Cities Skylines II/Cities2_Data/Plugins/x86_64/cohtml_Unity3DPlugin.dll`
- Change value in `cohtml_Unity3DPlugin.dll` at offset `0xBC0E` from `0x0F84` -> `0x0F85` using a hex editor of your choice.
  > **Note**\
  > If the value at this offset has changed, please wait for the instructions to be updated accordingly.
- Start Cities: Skylines 2 from Steam as normal
  > **Warning**
  > - Tabbing out will cause the game to become unresponsive and require it to be restarted. Do **not** change window focus while playing.
  > - Subsequent launches may fail to open the Paradox Launcher. This can be resolved temporarily by deleting the `Paradox Interactive` folder in `Program Files`. Reinstalling the launcher may also be required.

## Counter-Strike 2
- Create a new Windows 10 bottle
- Install in Steam as normal
- Right-click > Properties...
- Add `-nojoy` as launch option
  > **Note**\
  > This WILL disable controller input, but improves the FPS from 10 -> 100
- Start CS2 from Steam as normal

## Elden Ring
- Create a new Windows 10 bottle
- Install in Steam as normal
- In Whisky, find `elden_ring.exe` in the Program list and press `Show in Finder`
- Rename `start_protected_game.exe` to something else, and rename `elden_ring.exe` to `start_protected_game.exe`
  > **Note**\
  > This will disable online play features
- Start Elden Ring from Steam as normal

## Diablo IV - Battle.net Version
- Create a new Windows 10 bottle
- Go to Config
  - Change Windows Version to 19042 (Make sure to press enter to submit the change)
  - Change Enhanced Sync mode to `ESync`
- Install Battle.net
- On the Battle.net login screen, press the cog icon in the top right. Click on `Advanced`, and disable `Use hardware acceleration when available`
- Go back to Whisky. Click on `File` > `Kill All Bottles`
- Restart Battle.net
- Login and install Diablo IV as normal

## Star Wars Jedi: Fallen Order
- Create a new Windows 10 bottle
- Install in Steam as normal
- In Whisky, find `SwGame-Win64-Shipping.exe` in the Program list and run it

## Horizon Zero Dawn
- Create a new Windows 10 Bottle
- Install Horizon Zero Dawn as normal
- On your bottle click `Config` then `Open Registry Editor`
- Navigate to `HKEY_LOCAL_MACHINE > Hardware > Description > System > CentralProcessor > 0`
- Double-click to edit the `~MHz` key
- Change the base to `Decimal` and type the value `1100`
- Press `OK`, then close the Registry Editor
- Start Horizon Zero Dawn as normal

## Skyrim SE
- Create a new Windows 10 bottle
- Install in Steam as normal
- In Whisky, find `SkyrimSELauncher.exe` in the Program list and press `Show in Finder`
- Rename `SkyrimSELauncher.exe` to something else, and rename `SkyrimSE.exe` to `SkyrimSELauncher.exe`
- On your bottle click `Winetricks...`
- Run the following command\
  `dotnet48 vcrun2019 dxvk1103 d3dx11_43 d3dcompiler_43 d3dcompiler_47 faudio`
  > **Note**\
  > This WILL require user interaction and will likely take a rather long time to complete
- Start Skyrim from Steam as normal

## Elite Dangerous - NOT WORKING
- Create a new Windows 10 bottle
- On your bottle click `Winetricks...`
- Run the following command\
  `arial corefonts cjkfonts vcrun2019 d3dcompiler_43 d3dcompiler_47 d3dx9 ie8 dotnet452 win10`
  > **Note**\
  > This WILL require user interaction and will likely take a rather long time to complete
- Install Steam
- Install Elite Dangerous
- Run Elite Dangerous *from Steam*.
  > **Warning**\
  > You will be unable to log in if you do not launch from Steam