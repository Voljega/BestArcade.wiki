# MAIN DATs update

Update the DATS from those specific links:
- FBNeo: https://github.com/libretro/FBNeo/blob/master/dats/FinalBurn%20Neo%20(ClrMame%20Pro%20XML%2C%20Arcade%20only).dat
- Mame: https://www.progettosnaps.net/dats/MAME/

# Handhelds & TVGames DAT

Because **Arcade Database (ArcadeItalia)** groups dedicated LCD/VFD handhelds, tabletops, mini-arcades, and Plug n' Play TV consoles together under the **`Handheld`** genre, you can export the entire combined set in one step:

1. **Open the Handheld Genre Page**
   Navigate to the [Arcade Database Handheld Search](https://arcadeitalia.net) (already filtered to **Genre: `Handheld`** with **`MameCab only`** unchecked).

2. **Adjust Optional Filters**
   * **Emulation Status**:
     * Leave on **`All`** to include every dumped handheld and Plug n' Play TV game (including `Preliminary` SunPlus/GeneralPlus units).
     * Expand **Additional filters -> General** and set **Emulation** to **`Working and imperfect`** (or check **`Exclude not working`** in the export panel) to include only playable machines.
   * **Parents / Clones**:
     * Leave on **`Parents and clones`** (default) to include regional variants and bootlegs, or select **`Parents only`** at the top if you want a smaller set.
   * *(If you changed any filter above, click **Search** to refresh the list before exporting).*

3. **Configure the Export Options**
   click on **Options / Export results** section at the bottom of the search options and set:
   * **Title**: `MAME Handheld & TV Games 0.289` *(sets the `<description>` tag in the XML header)*
   * **Format**: Select **`MAME (xml)`**
   * **Release**: Leave on **`(select)`** to preserve standard `merge="..."` attributes, or choose **`Non-merged set`**
   * **Other options**: Check **`Exclude mechanical games`** if you want to omit mechanical units (such as *Dark Tower*).

4. **Download the DAT**