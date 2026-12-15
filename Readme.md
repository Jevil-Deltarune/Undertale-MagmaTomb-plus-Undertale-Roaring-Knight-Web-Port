# Undertale Web Ports

Browser-based ports for Undertale mods, with a separate launcher folder for
each game.

## Magma-Tomb

Open [Magma-Tomb/index.html](./Magma-Tomb/index.html) and select the
`Magma-Tomb` folder when prompted.

## Undertale: The Roaring Knight

Open [Undertale-Knight/index.html](./Undertale-Knight/index.html) and select
the `Undertale-Knight` folder when prompted. The launcher includes its own
game data, runner, and runtime manifest. You can optionally load matching
Undertale music and sound effects from your own folders.

Both launchers support browser saves and save export/import. In supported
browsers, selecting a game folder with write access also stores saves in its
`Game-Save` subfolder.

## Magma-Tomb setup

1. Download and extract the
   [Magma-Tomb ZIP](https://github.com/Jevil-Deltarune/Undertale-MagmaTomb-Web-Port/releases/download/Magma/Magma-Tomb.zip).
   **Extract it before playing**; the game will not run from inside the archive.
2. Open `index.html` in a modern desktop browser, such as Chrome or Edge.
3. On the loading screen, choose **UPLOAD GAME FOLDER** and select the
   extracted `Magma-Tomb` folder.
4. To add audio, choose **UPLOAD MUSIC FOLDER** and/or
   **UPLOAD SOUND EFFECTS FOLDER**, then select folders containing your
   corresponding audio files.
5. When the game files finish loading, click **START GAME**.

Use **EXPORT SAVE** to back up your progress as a file, or **IMPORT SAVE** to
restore a save. Browser saves are kept in that browser's storage on that
device.

## Undertale-Knight setup

1. Open `Undertale-Knight/index.html` in a modern desktop browser.
2. Choose **UPLOAD GAME FOLDER** and select the extracted `Undertale-Knight`
   folder.
3. Optionally select your music and sound-effect folders.
4. When the game files finish loading, click **START GAME**.

Press **1** during gameplay to hide page buttons; press **1** again to show
them. Buttons in the controls menu remain visible. Press **2** during gameplay
to open the remappable game controls menu.
Select **USE DEFAULT CONTROLS** or **USE MY KEYBINDS** in that menu to switch
between control sets. To change your keybinds, select a control and click one
of the visible key buttons. Press **3** during gameplay to toggle the control
sets without opening the menu. Use the save buttons to export or import
Undertale-Knight saves. Pause is bound to **P** by default. Saves are stored
separately from Magma-Tomb saves.

## Credits and licenses

Magma-Tomb was created by
[Story_Of_Undertale](https://gamebanana.com/mods/708798). Undertale-Knight's
mod page is listed in its [NOTICE.txt](./Undertale-Knight/NOTICE.txt). The
Magma-Tomb and Undertale-Knight game files came from
[Toby-Web](https://github.com/Camzzz-vrgt/Toby-Web/).

Both packages use Butterscotch, an open-source Undertale runner licensed under
AGPL-3.0, and the `coi-serviceworker` helper, licensed under MIT. See each
folder's `NOTICE.txt` and license files for details. Any additional music
(`.ogg`) or sound effects (`.wav` and/or `.ogg`) must be provided from your own legally obtained files.