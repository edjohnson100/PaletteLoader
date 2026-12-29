# PaletteLoader
**Version:** 1.2.0

**Author:** Ed Johnson (Making With An EdJ)

**Batch import custom colors into Fusion from a CSV file.**

<img src="PaletteLoaderAppIcon.png" alt="Palette Loader App Icon" width="300">

**Introduction: The "Why" and "What"**
Creating custom appearances in Fusion one by one is a slow process—especially if you have a specific palette of manufacturer colors or filaments you want to visualize. **PaletteLoader** is a simple utility designed to automate this workflow. It reads a CSV list of color data (Hex or RGB), duplicates a base material, and creates a new named appearance for every row in your spreadsheet. As a bonus, if you have a 3D body in your design, it creates a "visual preview" loop, applying each color for half a second so you can see them in action.

* **Bulk Import:** Create dozens of materials in seconds using a simple CSV file.
* **Hex Code Support:** No need to manually calculate RGB values; just paste your Hex codes.
* **Visual Preview:** Automatically cycles through the imported colors on your active design body for a quick visual check.

---
## ✨ What's New in v1.2.0

* **Documentation & Manifest Updates:** Updated Fusion manifest metadata and standardized manual ZIP installation instructions.

*For older release notes, please see the **[CHANGELOG](CHANGELOG.md)**.*

## Installation

### Manual Installation Options

This script requires a quick manual installation. You can choose to install it in Fusion's default directory or a custom folder of your choice.

#### Option 1: Install in the Default Fusion Directory
1. **Download:** Download the latest release ZIP (`PaletteLoader-vX.Y.Z.zip`) from the [Latest Release](https://github.com/edjohnson100/PaletteLoader/releases/latest) and extract the `PaletteLoader` folder (it is already named correctly for Fusion).
   *(Alternatively, download the [PaletteLoader Main Branch](https://github.com/edjohnson100/PaletteLoader/archive/refs/heads/main.zip) or use the green `Code` button → **Download ZIP**, then extract and rename `PaletteLoader-main` to `PaletteLoader` — Fusion requires the folder name to match the script name exactly.)*
2. **Move the Folder:** Move the entire `PaletteLoader` folder into your native Fusion Scripts directory:
   * **Windows:** `%appdata%\Autodesk\Autodesk Fusion 360\API\Scripts`
     * *Note: This path is hidden by default in Windows. Copy and paste the entire path above into the File Explorer address bar to navigate there directly, bypassing the need to toggle hidden files/folders on.*
   * **Mac:** `~/Library/Application Support/Autodesk/Autodesk Fusion 360/API/Scripts`
     * *Note: `~/Library` is hidden by default on macOS as well. In Finder, press `Cmd+Shift+G` (Go to Folder), paste the path above, and press Enter to navigate there directly.*
3. **Open Fusion:** Press `Shift + S` to open the **Scripts and Add-Ins** dialog.
4. **Run the Script:** Make sure the **Scripts** filter checkbox is checked. You should see **PaletteLoader** in the list of scripts. Click the **Run** icon to execute the script.

#### Option 2: Install in a Custom Directory
1. **Download:** Download the latest release ZIP (`PaletteLoader-vX.Y.Z.zip`) from the [Latest Release](https://github.com/edjohnson100/PaletteLoader/releases/latest) and extract the `PaletteLoader` folder (it is already named correctly for Fusion).
   *(Alternatively, download the [PaletteLoader Main Branch](https://github.com/edjohnson100/PaletteLoader/archive/refs/heads/main.zip) or use the green `Code` button → **Download ZIP**, then extract and rename `PaletteLoader-main` to `PaletteLoader` — Fusion requires the folder name to match the script name exactly.)*
2. **Organize:** Create a dedicated folder on your computer for your Fusion tools (e.g., `Documents\Fusion_Tools`) and move the `PaletteLoader` folder inside it.
3. **Open Fusion:** Press `Shift + S` to open the **Scripts and Add-Ins** dialog.
4. **Add the Script:** Click the grey **"+"** icon next to the search box at the top of the dialog and select **Script or add-in from device**.
5. **Locate:** Navigate to your custom folder, select the `PaletteLoader` folder, and click **Select Folder**.
6. **Run the Script:** Make sure the **Scripts** filter checkbox is checked. You should see **PaletteLoader** in the list of scripts. Click the **Run** icon to execute the script.

### Using PaletteLoader

**Resources & Templates**
To make things easier, I have included a `resources` folder in this repository containing a master spreadsheet and ready-to-use samples.

* **Master Spreadsheet:** `Palette_Loader_Script_Companion.xlsx`. This Excel file contains a **Template** tab you can duplicate to build your own lists, as well as instructions on how to export them to CSV.
* **Bambu Lab Samples:** I've done the work for you if you use Bambu Lab filaments! The folder includes ready-to-import CSV files for:
    * Bambu Lab Basic PLA
    * Bambu Lab Matte PLA
    * Bambu Lab Silk PLA
    * Bambu Lab HF PETG
    * Bambu Lab Translucent PETG

**Importing Your Colors**
1. **Prepare your CSV:** Use the provided Excel template or create a file with the following columns:
    * **Short Format (Recommended):** `BaseMaterialName, NewColorName, HexCode`
    * **Full Format:** `BaseMaterialName, NewColorName, Hex, R, G, B, A`. The `A` column uses `0` for fully opaque and `255` for fully transparent. Short-format imports default to fully opaque.
2. **Run the Script:** Press **Shift+S**, select **PaletteLoader**, and click **Run**.
3. **Select File:** A system file dialog will appear. Select one of the sample CSVs (like `BL-BasicPLA.csv`) or your own custom file.

**The Script Logic:**
* **File Selection:** The standard OS file window asks you to pick your `.csv`.
* **Processing:** The script reads the file row by row. It looks for the "BaseMaterialName" in your Fusion Appearance Library to use as a template (e.g., "Plastic - Matte (Yellow)").
* **Creation:** It duplicates that material and applies the Hex/RGB values. If "NewColorName" already exists in the design, it updates that appearance in place.
* **Preview Mode:** If you have a body in your active component, the script will apply the new color to that body and pause for 0.5 seconds—giving you a slideshow of your new palette!

### Tech Stack
For the fellow coders and makers out there, here is how PaletteLoader was built:

* **Language:** Python (Fusion API)
* **Interface:** Native OS File Dialog (Script-based interaction)
* **Data:** Standard Python `csv` library for parsing
* **Math:** Custom Hex-to-RGB conversion logic

### Acknowledgements & Credits
* **Developer:** Ed Johnson (Making With An EdJ)
* **AI Assistance:** Developed with coding assistance from Google's Gemini.

**Lucy (The Cavachon Puppy): Chief Wellness Officer & Director of Mandatory Breaks**
Thank you for ensuring I maintained healthy circulation by interrupting my deep coding sessions with urgent requests for play.

**License:** Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License.
---

## Support the Maker (and Lucy!)

I develop these tools to improve my own parametric workflows and love sharing them with the community. If you find PaletteLoader useful and want to say thanks, feel free to **[buy Lucy a dog treat on Ko-fi](https://ko-fi.com/makingwithanedj)**! This is completely optional and supports my Chief Wellness Officer in maintaining mandatory play breaks. Your appreciation and feedback are more than enough.

***

Happy Making!  
— EdJ
