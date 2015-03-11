# Contents
1. **[Launch Scripts](https://github.com/j0yu/JSE/wiki/Commands#launch-scripts)**
   1. [Parameters for `run()` explained](https://github.com/j0yu/JSE/wiki/Commands#parameters-for-run-explained)
   1. [Severity Levels examples](https://github.com/j0yu/JSE/wiki/Commands#severity-levels-examples)
1. **[Debug Scripts/Functions](https://github.com/j0yu/JSE/wiki/Commands#wrench-debug-wrench)**
   1. [Combined wipe then reload script](https://github.com/j0yu/JSE/wiki/Commands#combined-wipe-then-reload-script)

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
#####_:wrench: Debug mode for windowed :wrench:_
```python
import JSE
JSE.run(0,JSE.logging.DEBUG)
```
#####_:wrench: Debug mode for dockable :wrench:_
```python
import JSE
JSE.run(1,JSE.logging.DEBUG)
```


_[Back to top :arrow_up_small: (may need to refresh)](https://github.com/j0yu/JSE/wiki/Commands#contents)_

---

### Parameters for `run()` explained

The `run()` command takes 2 parameters, i.e. `run(isDockable, loggingLevel)`:

Parameter | Value | Usage
----------|-------|--------
`isDockable` (boolean) | **False** (default) | The standard [`cmds.showWindow()`](http://help.autodesk.com/cloudhelp/2015/ENU/Maya-Tech-Docs/CommandsPython/showWindow.html) to display custom UI in a window within the Maya application
 | True |  Attaches the custom UI window in a [dockable control](http://help.autodesk.com/cloudhelp/2015/ENU/Maya-Tech-Docs/CommandsPython/dockControl.html) within the Maya application which can be snapped into the main interface's window (behaving much like, for example, the attribute editor)
`loggingLevel` (integer) | 20 (default, [enumerated as INFO](https://docs.python.org/2/library/logging.html#logging-levels)) | Amount of output messages the script editor should print to [cmdScrollFieldReporter or script output](http://help.autodesk.com/cloudhelp/2015/ENU/Maya-Tech-Docs/CommandsPython/cmdScrollFieldReporter.html). The various "severity" levels [can be found here](https://docs.python.org/2/library/logging.html#logging-levels) 


_[Back to top :arrow_up_small: (may need to refresh)](https://github.com/j0yu/JSE/wiki/Commands#contents)_

---

### Severity Levels examples
Generally in my code, I use the "worded" severity levels e.g. `JSE.logging.ERROR` rather than `40` for readability. I used the logger to help me debug, passing in `JSE.logging.DEBUG` severity to see debug messages when I want to test code and `JSE.logging.INFO` to turn it off i.e. for typical user usage.

Severity Level (examples) | What happens
---------------|--------------
`JSE.logging.ERROR` or `40` | Only messages **from the script editor's running processes** with severity level of **error** or above (i.e. **critical**) will be output (search for `logger.CRITICAL` in `JSE.py` for examples of messages)
`10` or `JSE.logging.DEBUG` | Messages of severity level of `DEBUG` or higher is output, which there are a boat load of in order to help debug


_[Back to top :arrow_up_small: (may need to refresh)](https://github.com/j0yu/JSE/wiki/Commands#contents)_

---

# :wrench: Debug :wrench: 
#####WipeOptionVars
```python
import JSE
JSE.wipeOptionVars()
```

This wipes the [variables that are stored by Maya](http://help.autodesk.com/cloudhelp/2015/ENU/Maya-Tech-Docs/CommandsPython/optionVar.html) that belongs to JSE. These variables/settings include things such as the **tab labels**, **tab's file location**, **tab language/purpose** (Python, MEL, Expressions), etc. that are similar to those used by the default Maya script editor. Search for `c.optionVar(` in the `JSE.py` for usage examples. 

#####WipeJSEfiles:
```python
import JSE
JSE.wipeJSEfiles()
```

This wipes the files in `maya/20XX(-x64)/prefs/JSE/` that are used by JSE i.e. the **text buffers** and **output snapshots**. This may be of help when debugging and trying to simulate a clean install/first run of JSE.


#####Clean and Reload JSE Module:
```python
JSE.c.sysFile( JSE.melEval("getenv MAYA_APP_DIR")+"/scripts/JSE.pyc", delete=True )
reload(JSE)
```

This removed the bytecode that Python generates for JSE then reloads the JSE Module, compiling a new `JSE.pyc` bytecode which Maya Python then uses to run the JSE script editor. This forces a new compilation of the `JSE.py` source code file and especially useful when debugging as `reload()` can load from the existing `.pyc` file instead of compiling a new one from (your modified) source code `.py` file.


## Combined wipe then reload script

So combining a the scripts to one and setting turning on the debug messages, the combined script would be:

```python
import JSE
JSE.logger.setLevel(JSE.logging.DEBUG)
JSE.wipeOptionVars()
JSE.wipeJSEfiles()
JSE.c.sysFile( JSE.melEval("getenv MAYA_APP_DIR")+"/scripts/JSE.pyc", delete=True )
reload(JSE)
```


_[Back to top :arrow_up_small: (may need to refresh)](https://github.com/j0yu/JSE/wiki/Commands#contents)_