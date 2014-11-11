---

**This information is outdated and needs to be replaced with new instructions, after the first stable version of the packages is installed at Idiap.**

---

You don't need to do anything at Idiap to use the stable version of Bob, **not** even using `SETSHELL`. The following should work w/o further setup:

```sh
$ python
...
>>> import bob
>>> print bob.version
'1.1.1'
```

This means your scripts will also run w/o any special settings or environment variables.

## Using the nightly builds

> Note: Before using the last night nightly build, make sure it is usable by consulting its status at the [BuildBot status page](https://www.idiap.ch/software/bob/buildbot/waterfall).

If you like living on the edge - i.e. use nightly builds, you don't need to download packages and setup things locally to use the latest and greatest of Bob. We conveniently install nightly compilation results in the internal filesystems so it is easy to access from any intranet computer. To get started, first choose the build you want to work with by selecting available builds in `/idiap/group/torch5spro/nightlies/`. We keep nightlies for the last 7 days, recycling them on a weekly basis.

To always use the latest nightly release, use the symbolic link called `last` in the the above mentioned directory:

```sh
$ /idiap/group/torch5spro/nightlies/last/bob/linux-x86_64-release/bin/python
```

> Note: If you are compiling and working against nightly builds, please remember these builds "shift" on a 
> weekly basis (the `last` link shifts on a daily basis). This may impact grid jobs or external C/C++ 
> modules compiled against Bob. Make sure you reconfigure often if you use the nightly builds as the basis
> of your development.

To run a `python` script using a certain release or nigthly of Bob installed at our group directories, just do the following:

```sh
$ /idiap/group/torch5spro/nightlies/last/bob/linux-x86_64-release/bin/python
Python 2.6.5 (r265:79063, Apr 16 2010, 13:57:41) 
[GCC 4.4.3] on linux2
Type "help", "copyright", "credits" or "license" for more information.
>>> import bob
>>> print bob.version
1.1.1
```

You can also use `IPython` if you prefer (this is recommended for beginners). [IPython](http://ipython.org) offers automatic TAB completion and an interactive plotting environment (thanks to [Matplotlib](http://matplotlib.sourceforge.net/)): 

```sh
$ /idiap/group/torch5spro/nightlies/last/bob/linux-x86_64-release/bin/ipython
...
```

You can create self configured python scripts with this simple framework:

```python
#!/usr/bin/env /idiap/group/torch5spro/nightlies/last/bob/linux-x86_64-release/bin/python

import bob
print bob.version
```

Don't forget to make your new script executable (`chmod a+x myscript.py`) and you should be set to go.

Proceed and read other detailed information in our [user guide](http://www.idiap.ch/software/bob/) from our website. In particular, you may find interesting to learn [how to package and distribute your own Bob extensions into "satellite packages"](Virtual-Work-Environments-with-Buildout).