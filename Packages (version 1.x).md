The easiest way to start using Bob in your scripts, is to find a pre-packaged binary version that is ready to install for your platform. Packaging is constantly being revised and updated - even for a given release of Bob. We may add new installation methods or update/outdate packages and dependencies as we sediment deployment of a release. Keep an eye on this wiki page for updates.

On the other hand, if the supported binary installation methods are not appropriate or you would like to become a developer of Bob, you should compile it yourself as explained at [the documentation](http://www.idiap.ch/software/bob/docs/nightlies/last/bob/sphinx/html/Compilation.html). Platform agnostic installation instructions are available at the [INSTALL.md](../blob/master/INSTALL.md) document at the root of any Bob tarball or checkout.  If you have problems or would like to report a success story, please use our [mailing list](https://groups.google.com/forum/?fromgroups#!forum/bob-devel) for discussions.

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