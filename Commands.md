# Launch Scripts
#####Standard windowed
```python
import JSE
JSE.run()
```
#####Dockable version
```python
import JSE
JSE.run(1)
```
#####Debug mode for windowed
```python
import JSE
JSE.run(0,JSE.logging.DEBUG)
```
#####Debug mode for dockable
```python
import JSE
JSE.run(1,JSE.logging.DEBUG)
```

The `run()` command takes 2 parameters, i.e. `run(isDockable, loggingLevel)`:

Parameter | Value | Usage
----------|-------|--------
`isDockable` (boolean) | **False** (default) | The standard [`cmds.showWindow()`](http://help.autodesk.com/cloudhelp/2015/ENU/Maya-Tech-Docs/CommandsPython/showWindow.html) to display custom UI in a window within the Maya application
 | True |  Attaches the custom UI window in a [dockable control](http://help.autodesk.com/cloudhelp/2015/ENU/Maya-Tech-Docs/CommandsPython/dockControl.html) within the Maya application which can be snapped into the main interface's window (behaving much like, for example, the attribute editor)
`loggingLevel` (integer) | 20 (default, [enumerated as INFO](https://docs.python.org/2/library/logging.html#logging-levels)) | Amount of output messages the script editor should print to [cmdScrollFieldReporter or script output](http://help.autodesk.com/cloudhelp/2015/ENU/Maya-Tech-Docs/CommandsPython/cmdScrollFieldReporter.html). The various levels [can be found here](https://docs.python.org/2/library/logging.html#logging-levels) e.g. if `JSE.logging.ERROR` or `40` is passed in, then only messages **from the script editor's running processes** with severity level of **error** or above (i.e. **critical**) will be output; and if `10` is passed in 

# Debug: 
#####WipeOptionVars
```python
import JSE
JSE.wipeOptionVars()
```

#####WipeJSEfiles:
```python
import JSE
JSE.wipeJSEfiles()
```

#####Reload JSE Module:
```python
reload(JSE)
```