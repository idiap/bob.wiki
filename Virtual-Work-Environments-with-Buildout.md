> Note: You need **at least Bob version '1.0.2'** or use the nightly builds starting from 16th April 2012 to follow this 
> recipe. Earlier versions of Bob cannot be seen as a Python egg and it would require some work-around to make the examples 
> listed in this wiki to work properly.

This page explains how to use [zc.buildout](http://www.buildout.org/) to build complete _python_-based working environments (a.k.a _packages_) which are isolated from your current python installation. By following this recipe you will be able to:

* Create a basic working environment using either a stock Bob installation or your own compiled (and possibly uninstalled) version of Bob;
* Install additional python packages to augment your virtual work environment capabilities - e.g., to include a new python package for a specific purpose covering functionality that does not necessarily exists in Bob.

The advantaged of using `zc.buildout` is that it does **not** require administrator privileges for setting up all of the above. Furthermore, you will be able to create **isolated** environments for each project you have, individually. This is a great way, for example, to release code for laboratory exercises or for a particular publication that depends on Bob. 

## Anatomy of a buildout Python package

The best way to create your package is to download a [skeleton from the Idiap github website](https://github.com/idiap/bob.project.example) and build on it, modifying what you need. Fire-up a shell window and than do this:

```sh
$ git clone --depth=1 https://github.com/idiap/bob.project.example.git
$ cd bob.project.example
$ rm -rf .git #this is optional - you won't need the .git directory
```

The anatomy of a minimal package should look like the following:

```
.
|-- LICENSE.txt      # a text file with licensing information
|-- MANIFEST.in      # describes which files should be installed, besides the python ones
|-- README.rst       # a descriptive explanation of the package contents, in restructured-text format
|-- bootstrap.py     # stock script downloaded from http://svn.zope.org/*checkout*/zc.buildout/trunk/bootstrap/bootstrap.py
|-- buildout.cfg     # buildout configuration to create a local working environment for this package
|-- foo              # the package 'foo'
|   |-- __init__.py  # every package should have __init__.py file on its root
|   |-- bar.py       # a module inside the package 'foo'
|-- setup.py         # installation + requirements for this particular package
```

Our example that you just downloaded contains these files and a few extra ones useful for this tutorial. Inspect the package so you are aware of its contents. All files are in text format and should be heavily commented. The most important file that requires your attention is `setup.py`. This file contains the basic information for the Python package you will be creating and defines scripts it creates and dependencies it requires for execution. To customize the package to your needs, you will need to edit this file and modify it accordingly. Before doing so, it is suggested you go through all of this tutorial so you are familiar with the whole environment. The example package, as it is distributed, contains a fully working example.

In the remaining of this text, we start by explaining the simplest use case: when you have Bob centrally installed so you can import it on your Python prompt without further setup. If that is not the case, you will need to follow the supplementary instructions down below so to make `buildout` aware of Bob's installation location. Both are easy, but let's start with the simplest one.

## You have Bob centrally installed

This is the typical case when you have installed one of our [pre-packaged versions of Bob](wiki/Packages) or you have setup your account or machine so that Bob is automatically found when you start your Python prompt. To check if you satisfy that condition, just fire up Python and try to `import bob`:

```sh
$ python
>>> import bob
```

If that works, setting-up your work environment is no different than on the `buildout` website. [Here is a screencast](http://video.google.com/videoplay?docid=3428163188647461098&hl=en) by the author of `buildout` that explains that process in details.

The package you cloned above contains all elements to get you started. It defines a single library inside called `example`, which declares a simple script, called `test.py` that prints out the version of Bob. When you clone the package, you will not find any executable as `buildout` needs to check all dependencies and install missing ones before you can execute anything. Here is how to go from nothing to everything:

```sh
$ python bootstrap.py
Downloading http://pypi.python.org/packages/2.6/s/setuptools/setuptools-0.6c11-py2.6.egg
Creating directory '/Users/andre/Projects/bob.project.example/bin'.
Creating directory '/Users/andre/Projects/bob.project.example/parts'.
Creating directory '/Users/andre/Projects/bob.project.example/eggs'.
Creating directory '/Users/andre/Projects/bob.project.example/develop-eggs'.
Getting distribution for 'setuptools'.
Got setuptools 0.6c12dev-r88846.
Generated script '/Users/andre/Projects/bob.project.example/bin/buildout'.
$ ./bin/buildout
Develop: '/Users/andre/Projects/bob.project.example/.'
warning: no files found matching '*.rst' under directory 'doc'
Installing python.
Generated script '/Users/andre/Projects/bob.project.example/bin/test.py'.
Generated interpreter '/Users/andre/Projects/bob.project.example/bin/python'.
```

You should now be able to execute `./bin/test.py`:

```sh
$ ./bin/test.py 
The installed version of Bob is '1.0.2'
```

Everything is now setup for you to continue the development of this package. Modify all required files to setup your own package name, description and dependencies. Start adding files to your library (or libraries) and, if you wish, make this package available in a place with public access to make your research public. We recommend using Github. Optionally, [drop-us a message](https://groups.google.com/forum/?fromgroups#!forum/bob-devel) talking about the availability of this package so we can add it to the growing list of available software bellow.

## Bob is installed somewhere else

This is the typical case when you compile Bob from scratch, yourself, and decided not to install it formally in some automatically scanned location (like `/usr`). For example, you may want to test a new version of Bob with your setup or check which API changes will affect your released code. In such cases, you will need to tell `buildout` what is the base build directory **or** installation prefix for Bob.

The example package you downloaded contains an alternative buildout configuration file called `localbob.cfg`. Edit this file by locating the section named `bob` inside it and editing the value of the variable `install-directory` to point to the root of your build or installation directory for Bob. Any of the two will work ok. That modification should do all the magic. Proceed normally with the boostrap and `buildout` phases using the `localbob.cfg` configuration:

```sh
$ python bootstrap.py
$ ./bin/buildout -c localbob.cfg
```

After buildout has run, you should be able to execute `bin/test.py` again.

## Example packages available

A growing list of examples to get you started coding your own:

* [Basic example project + local-bob variant](https://github.com/idiap/bob.project.example)
* [Motion-Based Anti-Spoofing for Face Recognition](https://github.com/bioidiap/antispoofing.motion)
* [Face Verification examples using the AT&T database of faces](https://github.com/bioidiap/bob.example.faceverify)