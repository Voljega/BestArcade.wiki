# MAIN DATs update

Update the DATS from those specific links:
- FBNeo: https://github.com/libretro/FBNeo/blob/master/dats/FinalBurn%20Neo%20(ClrMame%20Pro%20XML%2C%20Arcade%20only).dat
- Mame: https://www.progettosnaps.net/dats/MAME/

# Handhelds DAT

To generate an updated **MAME Handheld XML DAT** matching the original curated list (excluding Plug n' Play TV games and home consoles), use the **Arcade Database (ArcadeItalia)** search and export tool:

1. **Open the Filtered Search Page**
   Navigate to the [Arcade Database Handheld Search](https://arcadeitalia.net).

2. **Verify Filter Settings**
   * **`MameCab only`**: Keep this checked (enabled by default). This excludes Plug n' Play TV games, educational tablets, and home consoles, leaving only dedicated LCD/VFD/LED handhelds and tabletops.
   * **Emulation Status** *(Optional)*:
     * Leave set to **`All`** to include preliminary sets (e.g., *Basic Fun* mini-arcades).
     * Set to **`Working and imperfect`** (or check **`Exclude not working`** in the export options) to include only playable titles.

3. **Configure the Export Options**
   Scroll down to the **Export to a file** section at the bottom of the page and set the following fields:
   * **Title**: `MAME Handheld 0.289` *(sets the `<description>` tag in the XML header)*
   * **Format**: Select **`MAME (xml)`**
   * **Release**: Leave on **`(select)`** to preserve standard `merge="..."` attributes, or choose **`Non-merged set`**
   * **Other options**:
     * Leave unchecked to include regional/bootleg clones (e.g., *Elektronika* variants).
     * Check **`Exclude clones`** if you only want parent ROMs.

4. **Download the DAT**
   Click **Export** to download the updated XML file *(ensure pop-ups are allowed for `adb.arcadeitalia.net`)*.

# TVGames DAT 

To generate an updated **MAME TV Games XML DAT** (covering JAKKS Pacific, VTech, Lexibook, Radica, and other Plug n' Play TV consoles), use the **Arcade Database (ArcadeItalia)** search and export tool:

1. **Open the Filtered Search Page**
   Navigate to the [Arcade Database Handheld Search](https://arcadeitalia.net) (which loads **Genre: `Handheld`** with **`MameCab only`** disabled).

2. **Filter Specifically to Plug n' Play TV Games**
   * **`MameCab only`**: Ensure this is **unchecked** (disabled), otherwise Plug n' Play TV units and home consoles will be hidden.
   * **Category Filter** *(Recommended to exclude LCD handhelds)*:
     1. Expand **Additional filters** -> **Categories**.
     2. In the **Genre / Category** dropdown, select **`Handheld / Plug n' Play TV Game`** (or leave on **`Handheld`** if you want all TV games, educational pads, and LCD handhelds combined).
   * **Emulation Status** *(Optional)*:
     * Leave set to **`All`** to include all dumped TV games (many SunPlus/GeneralPlus units are marked `Preliminary`).
     * Set to **`Working and imperfect`** (or check **`Exclude not working`** in the export options) to include only playable titles.
   * Click **Search** to apply the updated filters.

3. **Configure the Export Options**
   Scroll down to the **Export to a file** section at the bottom of the page and set the following fields:
   * **Title**: `MAME TV Games 0.289` *(sets the `<description>` tag in the XML header)*
   * **Format**: Select **`MAME (xml)`**
   * **Release**: Leave on **`(select)`** to preserve standard `merge="..."` attributes, or choose **`Non-merged set`**
   * **Other options**:
     * Leave unchecked to include regional variants (e.g., PAL/NTSC or language revisions).
     * Check **`Exclude clones`** if you only want parent ROMs.

4. **Download the DAT**
   Click **Export** to download the updated XML file *(ensure pop-ups are allowed for `adb.arcadeitalia.net`)*.