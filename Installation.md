**NOTE**: The recommended way of installing bob is explained in this page: [Binary Installation](Binary-Installation).


This wiki page generically describes how to install Bob packages on your
machine. It assumes you have gone through our [list of
dependencies](Dependencies) and that you have installed those packages
respecting the minimum versions either using your operating system package
manager or manually.

> We now have an experimental binary installation using `conda` which
> installs all the dependencies and `bob` packages for you. You can see
> the instructions [here](https://github.com/idiap/bob/wiki/Installation-with-conda-%5BExperimental%5D).

> In case you have decided to install packages manually on your machine, you
> must annotate the installation root for all external C/C++ dependencies and
> provide that as input when needed.

For any of the supported installation methods the key-idea is always the same:
for every project, you create a new environment that contains the packages you
need for the task. A project may be a product you are working on or a research
paper, for you which you will publish reproducible results. Each environment
will be isolated so there is low risk of interference between your projects.

> Keep this in mind: 1 task, 1 environment. Do not mix.

Another word of caution: If you do have Bob version 1.x centrally installed on
your machine, we recommend you **uninstall it first**, before trying out Bob
version 2.x. The usage of namespaces to accomodate the large number of satellite
packages is not compatible with version 1.x and will give you deployment problems.

## Using `zc.buildout` (for production)

By far, the easiest and best supported installation method for Bob packages
uses [zc.buildout](http://www.buildout.org/en/latest/). Using buildout requires
you define a configuration file, normally named `buildout.cfg`, which
describes which packages are supposed to be installed on the current
environment. [Our custom buildout
extension](https://pypi.python.org/pypi/bob.buildout) will hook-in externally
compiled software from that configuration file.

To start, create an empty work directory on your disk, and `cd` into it:

```sh
$ mkdir work
$ cd work
```

Download a stock bootstrap script for `zc.buildout`:

```sh
$ wget https://bootstrap.pypa.io/bootstrap-buildout.py
```

Create `buildout.cfg` file, in the same folder as `bootstrap-buildout.py`. The contents
will depend on which Bob packages you would like to work with, but it generally
looks like this:

```ini
[buildout]
parts = scripts
extensions = bob.buildout
prefer-final = false
; use prefer-final = false **only** to get betas and pre-releases
eggs = bob.io.image
       bob.learn.linear

; options for bob.buildout
debug = false
; debug = false to compile bob packages in release mode
verbose = true
newest = false
; newest = false to avoid re-installing new versions of packages

[scripts]
recipe = bob.buildout:scripts
dependent-scripts = true
```

Notice the `eggs` entry inside the `buildout` section. It defines all python
packages you will directly use on this environment. In this case, I only need
the functionality of loading image files, machines and trainers for linear
systems so, my eggs section contains only two packages: `bob.io.image` and
`bob.learn.linear`. Dependencies for those packages will be automatically
managed, **as long as you keep** `bob.buildout` **in your list of** `extensions`.

Now, bootstrap your new environment and instruct `zc.buildout` to download and install packages (and dependencies) locally:

```sh
$ python bootstrap-buildout.py
$ ./bin/buildout
```

That is it! Once the buildout finishes, all packages have been downloaded and
installed locally. Buildout will create a `python` script that sets up your
environment correctly so it finds the locally installed packages. Calling it,
starts a new Python interpreter with all the prescribed functionality
available. Run a test:

```sh
$ ./bin/python
...
>>> import bob.io.image
>>> print(bob.io.image.get_config())
...
>>> import bob.learn.linear
>>> print(bob.learn.linear.get_config())
...
```

### Hooking-in privately compiled externals

If you have placed external libraries outside default search paths, make sure
you set the buildout `prefixes` variable to point to the root of the
installation paths for those. Here is an example:

```ini
[buildout]
parts = scripts
extensions = bob.buildout
eggs = bob.io.image
       bob.learn.linear
prefixes = /path/to/my-install
           /path/to/my-other-install

[scripts]
recipe = bob.buildout:scripts
```

### Package development

It is often the case you need to develop new functionality that makes use of
Bob packages. In such a case, we strongly recommend you refer to our
[development guide](https://pythonhosted.org/bob.extension/guide.html) for
further instructions.

## Using `pip` (for experts)

It is also possible to install Bob packages using `pip`, globally or on your
private `virtualenv`, if that is the way you like your Python work
environments. Differently than with `zc.buildout`, you will need to manually
install all packages you need (directly or indirectly), as `pip`/`setuptools`
has presently no way to coherently install Python packages that depend on each
other *for building*, such as is the case of many Bob packages. For example, if
I would like to install `bob.io.image` in my newly created virtual environment,
here is the sequence of commands to execute (from the `work` directory):

```sh
$ pip install numpy
$ pip install bob.extension
$ pip install bob.blitz
$ pip install bob.core
$ pip install bob.io.base
$ pip install bob.io.image
```

Notice each `pip` command must be executed separately, respecting the inter-package dependency:

[![Bob dependencies graph](https://raw.githubusercontent.com/idiap/bob/master/dependencies.png)](https://raw.githubusercontent.com/idiap/bob/master/dependencies.png)

The following will **not** work as expected:

```sh
$ #Do not do this:
$ pip install numpy bob.io.image
```

### Hooking-in privately compiled externals

If you have placed external libraries outside default search paths, make sure
you set the environment variable `BOB_PREFIX_PATH` to point to the root of the
installation paths for those, **before** you run `pip install...`:

```sh
$ export BOB_PREFIX_PATH="/path/to/my-install:/path/to/my-other-install"
$ pip install numpy
$ pip install bob.io.image
...
```

### Package development

You can develop your package as per-usual, no special restrictions apply. You
may refer to our [development
guide](https://pythonhosted.org/bob.extension/guide.html) for further hints and
tips. In this case, ignore `zc.buildout` setup instructions.

## Available packages

For a comprehensive list of Bob-enabled packages, please visit [this wiki page](Packages).
