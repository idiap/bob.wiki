## Using pre-built releases at Idiap

```sh
$ /idiap/group/torch5spro/releases/bob-stable/py27/bin/python
```

> Note: If you are compiling and working against `bob-stable` builds, please remember these builds "shift" on a 
> release basis. You may be more confortable working against one of the releases marked by a date:
> $ ls /idiap/group/torch5spro/releases/

You can also use `IPython` if you prefer (this is recommended for beginners). [IPython](http://ipython.org) offers automatic TAB completion and an interactive plotting environment (thanks to [Matplotlib](http://matplotlib.sourceforge.net/)): 

```sh
$ /idiap/group/torch5spro/releases/bob-stable/py27/bin/ipython
...
```

You can create self configured python scripts with this simple framework:

```python
#!/usr/bin/env /idiap/group/torch5spro/releases/bob-stable/py27/bin/python

import bob
print bob.version
```

Don't forget to make your new script executable (`chmod a+x myscript.py`) and you should be set to go.

Proceed and read other detailed information in our [user guide](http://www.idiap.ch/software/bob/) from our website. In particular, you may find interesting to learn [how to package and distribute your own Bob extensions into "satellite packages"](Virtual-Work-Environments-with-Buildout).