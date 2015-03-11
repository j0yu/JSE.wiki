I do suggest creating only a couple keyboard shortcuts for typical usage e.g. 

Keys | Command
----|----
`F7` | [standard window launch](https://github.com/j0yu/JSE/wiki/Commands#standard-windowed)
`Ctrl-F7` |[standard dockable window](https://github.com/j0yu/JSE/wiki/Commands#dockable-version)

as having others (for debug) can be complicated would probably be easier to use setup a shelf item with specific wipe options, though you can try:

Keys | Command
----|----
`Alt-F7` | [Debug Windowed](https://github.com/j0yu/JSE/wiki/Commands#debug-mode-for-windowed)
`Ctrl-Alt-F7` |[Combined wipe then reload](https://github.com/j0yu/JSE/wiki/Commands#combined-wipe-then-reload-script)

---

#### Creating Keyboard Shortcuts
1. `Maya Window Menu` :arrow_right: `Settings/Preferences` :arrow_right: `Hotkey Editor` (4th from top)
2. Press the `New` button (middle right of the window)
3. Name it `JSE` followed by **Standard windowed**
   * I suggest also setting `Category` to **User**
4. `Language` :arrow_right: set to `Python`
5. Replace the script in the script section with that of the **Standard windowed** script (see [Launch Scripts](https://github.com/j0yu/JSE/wiki/Commands#launch-scripts))
6. `Accept` (Right of the script section)
7. `Assign New Hotkey` :arrow_right: Set your own keyboard shortcuts e.g. `F7`, the press `Assign`
   * Press the `Query` button to see if the keyboard shortcut is already taken
   * Press the `Current Hotkeys`:arrow_right:`List All` button to see a list of unassigned buttons on the right hand side of the `List Hotkeys` Window
8. Repeat from and including _step 2_ to and including _step 7_ for other [launch scripts](https://github.com/j0yu/JSE/wiki/Commands#launch-scripts) and maybe even the [debug functions and scripts](https://github.com/j0yu/JSE/wiki/Commands))

# Usage
Press the keys you assigned!

---

