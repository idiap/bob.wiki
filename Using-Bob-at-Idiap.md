First, you need to choose between one of the environments that we have available here:

```sh
$ ls /idiap/group/torch5spro/conda/envs/
 bob-2.2.0-py27_0
 bob-2.2.0-py35_0
```
Then, you would have to activate the environment that you want to use. For example:
```sh
$ source /idiap/group/torch5spro/conda/bin/activate bob-2.2.0-py27_0
```

> Note: you need to activate the environment each time you have a new terminal open and you want to use this environment.

Once you have activated your environment, you can start using this environment by typing `python`.

You can also use `IPython` if you prefer (this is recommended for beginners). [IPython](http://ipython.org) offers automatic TAB completion and an interactive plotting environment (thanks to [Matplotlib](http://matplotlib.sourceforge.net/)): 

```sh
$ ipython
...
```

You can create self configured python scripts with this simple framework:

```python
#!/usr/bin/env /idiap/group/torch5spro/conda/envs/bob-2.2.0-py27_0/bin/python

import bob
```

Don't forget to make your new script executable (`chmod a+x myscript.py`) and you should be set to go.

Proceed and read other detailed information in our [user guide](http://www.idiap.ch/software/bob/) from our website. In particular, you may find interesting to learn [how to package and distribute your own Bob extensions into "satellite packages"](https://pythonhosted.org/bob.extension/index.html).