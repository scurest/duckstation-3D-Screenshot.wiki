Instruction for DuckStation-3D-Screenshot, a version of the DuckStation PS1 emulator that can save 3D screenshots as OBJ files.

> [!IMPORTANT]
> PS1 3D ripping is fairly touch-and-go.
> Expect games not to work, or work imperfectly.  \
> Btw, if your game doesn't work, tweaking the settings will almost certainly NOT fix it.

## Taking 3D Screenshots

1. Download the [latest release]().
   Extract and run the included DuckStation.
   Do any normal setup (install BIOS files, setup controllers).
2. Play a game until something you want to shoot is on-screen.
3. From the top menu, pick **3D Screenshot** ‣ **Show 3D Screenshotter**.

   ![](imgs/instructions-menu.png)
4. The "3D Screenshot" window will appear in the emulation area. Click **Take Screenshot** in it.

   (Note: Screenshots aren't instantaneous. It needs to warm up for 2-3 frames. So if the game is paused, it won't work until you unpause it.)
5. A message should be shown on success.
   The screenshot is saved as an OBJ/MTL file in the folder `<DATA_DIRECTORY>/screenshots_3d/<GAME_NAME>`.

   Pick **Tools** ‣ **Open Data Directory** from the menu to quickly get to your data directory.

   You can change the location where 3D screenshots are saved from **Settings** ‣ **Folders** if you like.
6. Import the OBJ file into your favorite 3D modeling program.
7. (Blender users only.)
   You can run [this script](https://raw.githubusercontent.com/scurest/blender-ps1-shader/master/ps1ify.py) after import to automatically fix up the vertex color shaders to be more PS1-accurate.
   Transparency and sorting issues may remain.

   ![](imgs/instructions-blender-fixed-shaders.jpg)


## Using the Freecam

A freecam is included to pan around the scene, zoom out to get more in view, etc.

From the top menu, pick **3D Screenshot** ‣ **Show Freecam** to show its window.
Tick the **Enable** box, then use the sliders to adjust the camera position and rotation.
