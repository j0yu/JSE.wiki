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