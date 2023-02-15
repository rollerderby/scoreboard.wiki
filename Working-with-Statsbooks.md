## Importing WFTDA Statsbooks

If you have a prepared WFTDA statsbook (2019 version) for an upcoming game, you can prepare the game in CRG by importing this statsbook.
In order to do so:

- Open the "Games / Teams / Rulesets" page (from the "Manage  Data" section of the index page).
- "Show" the Upload section at the top.
- Either drag and drop the statsbook file to the area around the "Choose File" button or click "Choose File" and select the statsbook in the dialog that opens.
- Click "Import Statsbook".
- Wait for the software to process the file. (There will be a spinner indicating that processing is going on - depending on your computer this can take from a few seconds to a few minutes.)
- Once the file is processed, the game should show up in the games section below.
  - If it doesn't, something went wrong. See [Getting Help](#getting-help) below.

## Exporting WFTDA Statsbooks

You can both export a statsbook pre-game in order to print sheets for the game and export the full stats after the game for evaluation or submitting to a governing body. The export process is the same for both scenarios.

**Note**: It is recommended to check the exported statsbook before sending it off to a governing body.

### Setting up a Blank Statsbook

This has to be done only once. The blank statsbook file will then be reused for all exports.
**Note**: Having imported a game from a Statsbook does **NOT** allow you to skip this step.

- Download a copy of the 2019 statsbook from the [WFTDA resources page](https://resources.wftda.org/competition/wftda-games-and-tournament-policies/statsbook/). Either paper format works, as do copies where you adjusted the margins.
- Put the file somewhere where CRG can access it. The easiest is to put it in the main CRG folder (where scoreboard-Windows is located).
- Go to the settings page (or the settings tab of the operator screen) and enter the relative path and filename of the statsbook file into the "Blank Statsbook File" field.
  - If you put the file into the main CRG folder, you only have to enter the filename (including the `.xlsx` at the end that your computer may hide).
- If CRG can access the file, a green Checkmark should show up next to the input box.

### Exporting a Game

- Open the game in the "Games / Teams / Rulesets" page and navigate to the IGRF tab.
  - If the game is currently loaded in the operator screen, you can also use the IGRF tab there.
- In the "Game Files" row near the top click "Update".
- Wait for the software to process the file. (There will be a spinner indicating that processing is going on - depending on your computer this can take from a few seconds to a few minutes.)
- Once processing is done, the "Last Updated" timestamp should be updated to the current date and time.
  - If it isn't, something went wrong. See [Getting Help](#getting-help) below.
- If you want to redownload a statsbook later, you can also find it in the "Game Files" section of the files screen.
  - This copy will also remain after you delete the game data from internal storage.

## JRDA statsbooks

CRG does not directly support JRDA statsbooks, as CRG can't directly read/write google docs and converting forth and back is likely to break formulas. But you can still get the data into and out of the statsbook faster than typing everything manually.

### Export

- Export to a WFTDA statsbook as described above.
- Open the statsbook with a suitable program and copy all the cells from the "Score", "Penalties", and "Lineups" tabs that you would usually type.
  - Make sure to use "Paste Value", so you don't break formatting or formulas.
  - Make sure to not overwrite cells with formulas.
- You can also copy team and officials rosters.
- If your game had a jam that was continued after an injury call-off:
  - On the "Lineups" tab, merge any box trip entries on an INJ* row into the row above and clear the INJ* row.
  - On the "Score" tab adjust the numbers of the jams following the continued one.

### Import

You can copy a complete team/NSO/referee roster at once and paste it into one of the textboxes for adding a new skater/official.

## Getting Help

If you can't get the im/export working even after stopping and restarting CRG, you may want to ask for help on the Facebook group or open an issue on github.

Try to have the following information:

- Does the problem appear for all games/statsbooks or only for a specific one?
- Any output in the scorebaord-Windows window (or the console when running on linux or apple).
  - It's best if you can save it into a text file. Otherwise make a screenshot or Photo. If there is more output than fits in the window, even after resizing, make multiple screenshots. (If it's too much to grab everything, the part at the top is usually most helpful.)
- For specific imports: The statsbook you are trying to import.
- For specific exports: The JSON file of the game you are trying to export.
- If all im/exports are affected: The complete ScoreBoard JSON you can get with the "All Data" button in the download section of the "Games / Teams / Rulesets" page.
  - Avoid giving out your autosave file. It may contain sensitive data that is filtered from the "All Data" export.
