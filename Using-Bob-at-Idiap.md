First, you need to choose between one of the environments that we have available here:

```sh
$ ls /idiap/group/torch5spro/conda/envs/
 bob-2.3.4-py27_0
 bob-2.3.4-py35_0
```
Then, you would have to activate the environment that you want to use. For example:
```sh
$ source /idiap/group/torch5spro/conda/bin/activate bob-2.3.4-py27_0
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

Proceed and read other detailed information in our [user guide](http://www.idiap.ch/software/bob/) from our website. In particular, you may find interesting to learn [how to package and distribute your own Bob extensions into extension packages](https://pythonhosted.org/bob.extension/index.html).
## Cuda toolkit
cuda toolkit (compatible with tensorflow) is installed. To use it you just have to make sure that you activated your environment. Activating the environment does this: (but you don't need to run this)
```sh
$ export PATH=/idiap/group/torch5spro/conda_idiap/cuda-7.5/bin:$PATH
$ export LD_LIBRARY_PATH=/idiap/group/torch5spro/conda_idiap/cuda-7.5/lib64:$LD_LIBRARY_PATH
$ export CUDA_HOME=/idiap/group/torch5spro/conda_idiap/cuda-7.5
```

### Issues with local buildouts

If you have issues with your local buildout, bootstrapping from a conda environment, here are some things to be attentive at:

1. You **need** to bootstrap using the very latest `bootstrap.py` from the `zc.buildout` package. If you aren't sure, update it with:

   ```sh
   $ wget https://raw.githubusercontent.com/buildout/buildout/master/bootstrap/bootstrap.py -O bootstrap-buildout.py
   ```

   In this case, don't forget to commit and push the new bootstrap file to your package so you (or others) don't incur in this issue any longer.

2. Use `bob.buildout` version 2.0.10 or superior:

   ```sh
   $ ls -d eggs/bob.buildout*
   eggs/bob.buildout-2.0.10-py2.7.egg
   ```

   If you find an earlier version, please clean-up your package (e.g. with `git clean -ffdx`) and re-start from scratch.