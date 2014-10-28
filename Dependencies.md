This wiki page describes how to install dependencies required by Bob's compilation **and** runtime. For each supported environment, you'll find instructions on how to install required software. Note we keep here a comprehensive list of *all* packages you may need to compile most of the available Bob packages. You may not need all this software for special deployments. You should choose whatever suits you best.

If you have problems or would like to report a success story, please use our [mailing list](https://groups.google.com/forum/?fromgroups#!forum/bob-devel) for discussions.

# Required software

<table>
<tr>
  <th>Library</th>
  <th>Version</th>
  <th>License</th>
</tr>

<tr>
  <td>Std. C/C++ Libraries | any          | Depends on the compiler               |
+----------------------+--------------+---------------------------------------+
| `Blitz++`_           | 0.9          | `Artistic-2.0`_ or LGPLv3+ or GPLv3+  |
+----------------------+--------------+---------------------------------------+
| `Lapack`_            | any          | BSD-style                             |
+----------------------+--------------+---------------------------------------+
| `Python`_            | 2.5          | `Python-2.0`_                         |
+----------------------+--------------+---------------------------------------+
| `Boost`_             | 1.34         | `BSL-1.0`_                            |
+----------------------+--------------+---------------------------------------+
| `NumPy`_             | 1.3          | `BSD-3-Clause`_                       |
+----------------------+--------------+---------------------------------------+
| `SciPy`_             | 0.7?         | `BSD-3-Clause`_                       |
+----------------------+--------------+---------------------------------------+
| `Matplotlib`_        | 0.99         | Based on `Python-2.0`_                |
+----------------------+--------------+---------------------------------------+
| `fftw`_              | 3.0?         | `GPL-2.0`_ or later (also commercial) |
+----------------------+--------------+---------------------------------------+
| `SQLAlchemy`_        | 0.5          | `MIT`_                                |
+----------------------+--------------+---------------------------------------+
| `libjpeg`_           | 6.2?         | `GPL-2.0`_ or later (also commercial) |
+----------------------+--------------+---------------------------------------+
| `libnetpbm`_         | 10.0?        | `MIT`_                                |
+----------------------+--------------+---------------------------------------+
| `libpng`_            | 1.2.42?      | `libpng license`_                     |
+----------------------+--------------+---------------------------------------+
| `libtiff`_           | 3.9.2        | BSD-style                             |
+----------------------+--------------+---------------------------------------+
| `giflib`_            | 4.1.6-9      | `MIT`_                                |
+----------------------+--------------+---------------------------------------+
| `HDF5`_              | 1.8.4        | `HDF5 License`_ (BSD-like, 5 clauses) |
+----------------------+--------------+---------------------------------------+
| `argparse`_          | 1.2          | `Python-2.0`_                         |
+----------------------+--------------+---------------------------------------+
| `nose`_              | 1.0?         | `LGPL-2.1`_                           |
+----------------------+--------------+---------------------------------------+

Strongly recommended add-ons
----------------------------

+----------------------+--------------+----------------------------------------------+
| Package Name         | Min. Version | License                                      |
+======================+==============+==============================================+
| `FFMpeg`_            | 0.5          | `LGPL-2.1`_ or later, or `GPL-2.0`_ or later |
+----------------------+--------------+----------------------------------------------+
| `MatIO`_             | 1.3.3?       | `BSD-2-Clause`_                              |
+----------------------+--------------+----------------------------------------------+
| `Qt4`_               | 4.7?         | `LGPL-2.1`_ (also commercial)                |
+----------------------+--------------+----------------------------------------------+
| `VLFeat`_            | 0.9.14       | `BSD-2-Clause`_                              |
+----------------------+--------------+----------------------------------------------+
| `LIBSVM`_            | 2.89+        | `BSD-3-Clause`_                              |
+----------------------+--------------+----------------------------------------------+

Build dependencies
------------------

+----------------------+--------------+------------------+
| Package Name         | Min. Version | License          |
+======================+==============+==================+
| `Git`_               | 1.6?         | `GPL-2.0`_       |
+----------------------+--------------+------------------+
| `CMake`_             | 2.8          | `BSD-3-Clause`_  |
+----------------------+--------------+------------------+
| `Google Perftools`_  | 0.8?         | `BSD-3-Clause`_  |
+----------------------+--------------+------------------+
| `Sphinx`_            | 0.6          | `BSD-2-Clause`_  |
+----------------------+--------------+------------------+
| `Doxygen`_           | 1.6?         | `GPL-2.0`_       |
+----------------------+--------------+------------------+
| `Dvipng`_            | 1.12?        | `GPL-3.0`_       |
+----------------------+--------------+------------------+
| `Setuptools`_        | any          | `Python-2.0`_    |
+----------------------+--------------+------------------+
| `PIL`_               | 1.0?         | BSD-like         |
+----------------------+--------------+------------------+

Recommended software
--------------------

+----------------------+--------------+------------------+
| Package Name         | Min. Version | License          |
+======================+==============+==================+
| `IPython`_           | any          | `BSD-3-Clause`_  |
+----------------------+--------------+------------------+
| `LaTeX`_             | any          | ?                |
+----------------------+--------------+------------------+

# Ubuntu

We provide [Ubuntu packages](https://launchpad.net/~biometrics/+archive/bob) through its launchpad platform. To install the
packages you will **need administration rights** to your machine. Then:

```sh
$ sudo add-apt-repository ppa:biometrics/bob
$ sudo apt-get update
$ sudo apt-get install bob
```

We recommend you keep accessing [our website](http://idiap.github.com/bob/) for the manuals, but if you
would like to keep them close, just install the `bob-doc` package:

```sh
$ sudo apt-get install bob-doc
```

If you intend to develop your own extensions that are based on Bob, you should also install the development files:

```sh
$ sudo apt-get install bob-dev
```

## Upgrading Bob's Ubuntu installation

Just do the following, once you know a new release is out:

```sh
$ sudo apt-get update
$ sudo apt-get upgrade
```

# Mac OSX

Bob is now an [official MacPorts port](http://www.macports.org/ports.php?by=name&substr=bob). After going through the [installation of MacPorts](), just do:

```sh
$ sudo port install bob +python27
```

## Upgrading Bob's OSX installation

Just do the following, once you know a new release is out:

```sh
$ sudo port selfupdate
$ sudo port upgrade bob
```

## Caveats

Bob is dependent on `Boost.Python` and it needs to be compiled with the same Python variant as the one for the `Boost` port. If you find incompatibilities between your selected python variant and Boost's, try finding out which variant Boost was installed with and match Bob's to that one or vice-versa. You can find which variant of Boost is installed like this:

```sh
$ port installed boost
The following ports are currently installed:
  boost @1.51.0_0+python27 (active)
```

In case you are experiencing trouble with a missing depency to the python package called Tornado, please reinstall matplotlib with the webagg variant. There is a [packaging bug with matplotlib on macports](https://trac.macports.org/ticket/40134) we are currently tracking. For the time being, execute the following sequence of commands: 

```sh
$ sudo port install py27-matplotlib +webagg
```

Please, also make sure Bob is compiled with the same compiler that compiled your Python distribution. If you, for example, changed the default system compiler to a MacPorts compiler, reset it **before `port install bob`**. Unfortunately, the application binary interface (ABI) between different possible OSX/MacPorts compilers is not always compatible. The most notable case happens with `std::string` (`libstdc++`, the GNU C++ library implementation and `libc++`, the version distributed by clang are implemented differently). If you start observing import crashes, double-check all seems alright (more information [at this MacPorts wiki](https://trac.macports.org/wiki/UsingTheRightCompiler)). Here is our setup, for your reference:

```sh
$ which clang
/usr/bin/clang #we use the default system compiler
$ clang -v
Apple LLVM version 5.1 (clang-503.0.40) (based on LLVM 3.4svn)
Target: x86_64-apple-darwin13.1.0
Thread model: posix
$ which python
/opt/local/bin/python #python comes from macports
$ python
Python 2.7.8 (default, Jul 13 2014, 17:11:32)
[GCC 4.2.1 Compatible Apple LLVM 5.1 (clang-503.0.40)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>> 
```

# Arch Linux

The easiest way to build for Arch Linux is to use the PKGBUILD files in the [bob.arch](https://github.com/pgarner/bob.arch) package, by Phil Garner. Once that package has
been downloaded to a local directory, just do:

```sh
makepkg
```

inside the `bob-git` directory. That will tell you which packages are missing. Any missing packages can be installed using:

```sh
yaourt -S <package names>
```

Repeat this procedure until Bob builds correctly.  When built, install the package using

```sh
pacman -U bob-git-*.pkg.tar.xz
```

The same caveat as the other distributions regarding root permissions applies.

# Xubuntu virtual machines

If you don't have any of the operating systems mentioned above, you could consider using our Xubuntu virtual machines with bob-preinstalled. They are available [here](http://www.idiap.ch/software/bob/images) and can be successfully used with [VirtualBox](https://www.virtualbox.org/).