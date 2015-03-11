## Creating Shelf Item
1. `Maya Window Menu` :arrow_right:  `Settings/Preferences` :arrow_right: `Shelf Editor` (3rd from bottom)
2. Choose a shelf to put the shortcut in e.g. `Shelves Tab` :arrow_right: `Shelves` :arrow_right: `Custom` 
3. `Shelves Tab` :arrow_right: `Shelf Contents` :arrow_right: `New Item (icon button)` (top right corner, left of the grey bin)
   * This will greate a new "User Script". Give it a better name, icon label, etc.
4. `Command Tab` :arrow_right: `Language` :arrow_right: set to `Python`
5. Replace the script in the script section with that of the **Standard windowed** script (see [Launch Scripts](https://github.com/j0yu/JSE/wiki/Commands#launch-scripts))
6. `Double click Command Tab` :arrow_right: `Language` :arrow_right: set to `Python`
7. Replace the script in the script section with that of the **Dockable version** script (see [Launch Scripts](https://github.com/j0yu/JSE/wiki/Commands#launch-scripts))
8. `Popup Menu Items Tab` :arrow_right: `Menu Items` :arrow_right: `New Menu Item (icon button)` (top middle, left of to the grey bin)
9. Rename it "Standard Windowed" (`Popup Menu Items Tab` :arrow_right: `Menu Items` :arrow_right: `Rename`)
10. Change language to `Python` (`Popup Menu Items Tab` :arrow_right: `Menu Item Command` :arrow_right: `Language` :arrow_right: `Python`)
11. Replace the script in the script section with that of the **Debug mode for windowed** script (see [Launch Scripts](https://github.com/j0yu/JSE/wiki/Commands#launch-scripts))
12. Repeat from and including _setp 8_ to and including _step 11_ for other [launch scripts](https://github.com/j0yu/JSE/wiki/Commands#launch-scripts) and maybe even the [debug functions and scripts](https://github.com/j0yu/JSE/wiki/Commands))

## Usage (for shelf icon/item):
Shelf Icon Action | Usage
---|---
`Single click` | standard windowed script editor
`Double click` | standard dockable script editor
`Right click` :arrow_right: `Debug mode for windowed` | windowed script editor in debug mode
`Right click` :arrow_right: `Debug mode for dockable` | windowed script editor in debug mode
`Right click` :arrow_right: `WipeOptionVars` | wipe script editor preferences, especially useful when thing go wrong
`Right click` :arrow_right: `Clean and Reload JSE Module` | re-compile and reload JSE module, especially useful when thing go wrong