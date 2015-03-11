#### Creating Shelf Item
1. `Maya Window Menu` / `Settings/Preferences` / `Shelf Editor` (3rd from bottom)
2. Choose a shelf to put the shortcut in e.g. `Shelves Tab` / `Shelves` / `Custom` 
3. `Shelves Tab` / `Shelf Contents` / `New Item (icon button)` (top right corner, left of the grey bin)
--* This will greate a new "User Script". Give it a better name, icon label, etc.
4. `Command Tab` / `Language` / set to `Python`
5. Replace the script in the script section with that of the **Standard windowed** script (above)
6. `Double click Command Tab` / `Language` / set to `Python`
7. Replace the script in the script section with that of the **Dockable version** script (above)
8. `Popup Menu Items Tab` / `Menu Items` / `New Menu Item (icon button)` (top middle, left of to the grey bin)
9. Rename it "Standard Windowed" (`Popup Menu Items Tab` / `Menu Items` / `Rename`)
10. Change language to `Python` (`Popup Menu Items Tab` / `Menu Item Command` / `Language` / `Python`)
11. Replace the script in the script section with that of the **Debug mode for windowed** script (above)
12. Repeat from and including _setp 8_ to and including _step 11_ for the **Debug mode for dockable**, **WipeOptionVars**, **WipeJSEfiles** and **Reload JSE Module** scripts (all can be found above)

Usage (for shelf icon/item):
* `Single click` for standard windowed script editor
* `Double click` for standard dockable script editor
* `Right click` / `Debug mode for windowed` for windowed script editor in debug mode
* `Right click` / `Debug mode for dockable` for windowed script editor in debug mode
* `Right click` / `WipeOptionVars` to wipe script editor preferences, especially useful when thing go wrong
* `Right click` / `Reload JSE Module` to reload editor module, especially useful when thing go wrong