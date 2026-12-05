# MAIN DATs update

Update the DATS from those specific links:
- FBNeo: https://github.com/libretro/FBNeo/blob/master/dats/FinalBurn%20Neo%20(ClrMame%20Pro%20XML%2C%20Arcade%20only).dat
- Mame: https://www.progettosnaps.net/dats/MAME/

# Handhelds & TVGames DAT

## Generating an Updated MAME Handheld & TV Games XML DAT (via Arcade Database)

To generate an updated **MAME XML DAT** containing playable dedicated LCD/VFD/LED handhelds, cartridge handhelds, and Plug n' Play TV consoles (matching the `<mame>` `-listxml` format), use **Arcade Database (ArcadeItalia)**:

1. **Open the Handheld Genre Search Page**
   Navigate to the [Arcade Database Handheld Search](https://arcadeitalia.net) (pre-filtered to **Genre: `Handheld`** with **`MameCab only`** disabled).

2. **Filter to Playable Sets (Avoids Server Export Timeouts)**
   > **Note:** Exporting the unfiltered `Handheld` genre (1,500+ machines) exceeds ArcadeItalia's export limit and returns a `No games found` error. Filtering out `Preliminary` (unplayable) dumps keeps the list compact and ensures every exported machine actually runs in MAME.
   * Ensure **`MameCab only`** is **unchecked** (both in the top bar and directly below the `Genre` dropdown).
   * Expand **Additional filters** -> **General**.
   * Set **Emulation** to **`Working and imperfect`**.
   * Click **Search** to apply the filter and refresh the active session.

3. **Export the MAME XML File**
   * Directly above the results list, click **Options** -> **Export the results**.
   * In the **Export to a file** panel, set:
     * **Title**: `MAME Handheld & TV Games 0.289`
     * **Format**: **`MAME (xml)`**
     * **Release**: Leave on **`(select)`** (default) or choose **`Non-merged set`**
   * Click **Export** to download the `.xml` file *(ensure pop-ups and session cookies are enabled for `adb.arcadeitalia.net`)*.

4. **Using the Exported DAT**
   * Load the downloaded `.xml` directly into **ClrMamePro**, **RomCenter**, or **RomVault**.
   * Because cartridge-based handhelds (*Game Boy*, *GBA*, *Game Gear*, *Lynx*, *NeoGeo Pocket*, *WonderSwan*) are included under the `Handheld` genre, your ROM manager will expect their small system BIOS `.zip` archives alongside the standalone LCD/TV game ROMs.
