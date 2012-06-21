# Working with Bob in Idiap

> Note: Consult the status of nightly builds visiting the [BuildBot status](https://www.idiap.ch/software/bob/buildbot/waterfall) page.

First of all: Welcome to the team!

If you are at Idiap as an user or as developer of Bob, you don't need to download packages and setup things locally as for outside users. We conveniently organize things in the internal filesystems so it is easy to access from any intranet computer. To get started using Bob:

1. Choose the release you want to work with by selecting available builds in `/idiap/group/torch5spro/nightlies/` or `/idiap/group/torch5spro/releases`.

2. Call a program from that area:

```sh
$ <path-to-the-area>/<release>/install/linux-x86_64-release/bin/bob_config.py
# or
$ <path-to-the-area>/<release>/install/linux-x86_64-debug/bin/bob_config.py #debug binaries
```

To always use the latest nightly release, use the symbolic link called `last` in the the above mentioned directories:

```sh
$ /idiap/group/torch5spro/nightlies/last/install/linux-x86_64-release/bin/bob_config.py
```

> Note: If you are compiling and working against nightly builds, please remember these builds "shift" on a weekly basis.
> This may impact grid jobs or external C/C++ modules compiled against Bob. Make sure you reconfigure often if you use the
> nightly builds as the basis of your development.

To run a `python` script from a certain release or nightly:

```sh
$ /idiap/group/torch5spro/releases/bob-1.0.1/install/linux-x86_64-release/bin/python
Python 2.6.5 (r265:79063, Apr 16 2010, 13:57:41) 
[GCC 4.4.3] on linux2
Type "help", "copyright", "credits" or "license" for more information.
>>> import bob
>>> print bob.build.version
1.0.1
```

Starting with builds on 22/July/2012, you can use `ipython` if you prefer. [IPython](http://ipython.org) offers automatic TAB completion and an interactive plotting environment (thanks to [Matplotlib](http://matplotlib.sourceforge.net/)) when started with the `-pylab` option: 

```sh
$ /idiap/group/torch5spro/nightlies/last/install/linux-x86_64-release/bin/ipython
...
```

You can create self configured python scripts with this simple framework:

```python
#!/usr/bin/env /idiap/group/torch5spro/releases/bob-1.0.1/install/linux-x86_64-release/bin/python

import bob
print bob.build.version
```

Don't forget to make your new script executable (`chmod a+x myscript.py`) and you should be set to go.

Proceed and read other detailed information in our [user guide](http://www.idiap.ch/software/bob/) from our website. In particular, you may find interesting to learn [how to package and distribute your own Bob extensions into "satellite packages"](Virtual-Work-Environments-with-Buildout).