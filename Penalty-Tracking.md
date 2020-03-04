This page has been updated for Version 4
***

For penalty tracking tablets with about 10" screen diagonal and a 1080 resolution generally work quite well.

## Basic procedure

* When a penalty is issued, click on the corresponding skater's number or an empty cell in their row and in the popup click on the corresponding penalty code.
  * If you didn't get the penalty code, you can use the "?" placeholder code and after you found out the correct code later click on the penalty and then click on the correct code.
* When a penalty is removed, click on the penalty and click *Delete*.

## Screen Layout
![Screenshot_20200304_182614](https://user-images.githubusercontent.com/34135287/75905739-b293b380-5e45-11ea-96b6-bbd80a180139.png)

The screen follows the penalty tracking sheet from the [WFTDA statsbook](https://resources.wftda.com/stats) with the two teams side by side. Each row represents a skater. The columns have the following functions:

* **#** - The number of the skater. Is highlighted in green, when the skater is in the current lineup. Different positions use different shades of green. Clicking on the number allows entering a new penalty for the skater.
* **Penalty cells** - Denote penalty codes and jams. Clicking on a cell with a penalty allows editing or deleting the penalty, clickig on an empty cell allows entering a new penalty. Color codes:
  * Light Blue (and an exclamation mark next to the penalty code) - This penalty has not yet been served. The skater should be no their way to the box or in the queue. (If the marker is in error, you can mark the penalty served in the edit popup - see below.)
  * Green (and a dash next to the penalty code) - The skater (or a substitute) is currently serving this penalty.
  * Yellow/Orange/Red (whole row, where not blue or green) - This skater is on 5/6/7 penalties. Red is also used to mark expelled skaters.
* **FO_Ex** - View, edit, add, or remove a foul out or expulsion. Starting in Version 4.1 foul outs will be maintained automatically.
* **Penalty Count** - Lists the number of penalties for each skater. The header gives the total number of penalties for the team.

### Edit popup
![Screenshot_20200304_184639](https://user-images.githubusercontent.com/34135287/75907484-aa894300-5e48-11ea-816e-d531f70592aa.png)

From top to bottom the elements are:

* **Period/Jam selectors** - Set the period and jam for which the penalty is recorded. When adding a new penalty this is pre-filled with the current jam or, between jams, the previous jam. If you are recording a penalty for an older or the upcoming jam, you can change this accordingly. **Note**: When editing period/jam for an existing penalty the edit will only be stored after you click *Set Period/Jam* or a penalty code. If you close the popup with the X in the top right corner your change will be discarded.
* **Penalty codes** - Click these to select the penalty code. When editing the current code will be highlighted.
* **Served** - Indicates if this penalty has beeen served. Click to toggle. This will be automatically marked, once the skater is marked in the box. (If they are curretnly sitting or lineup tracking is disabled, it will be marked right away.) If you are entering a penalty after the skater has left the box, set this manually.
* **Delete** - Deletes the penalty or aborts creating a new one.