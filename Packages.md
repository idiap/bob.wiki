The easiest way to start using Bob in your scripts, is to find a pre-packaged binary version that is ready to install for your platform. Packaging is constantly being revised and updated - even for a given release of Bob. We may add new installation methods or update/outdate packages and dependencies as we sediment deployment of a release. Keep an eye on this wiki page for updates.

On the other hand, if the supported binary installation methods are not appropriate or you would like to become a developer of Bob, you should compile it yourself as explained at [the documentation](http://www.idiap.ch/software/bob/docs/nightlies/last/bob/sphinx/html/doc/Compilation.html). Platform agnostic installation instructions are available at the [INSTALL.md](../blob/master/INSTALL.md) document at the root of any Bob tarball or checkout.  If you have problems or would like to report a success story, please use our [mailing list](https://groups.google.com/forum/?fromgroups#!forum/bob-devel) for discussions.

# Ubuntu

We provide [Ubuntu packages](https://launchpad.net/~biometrics/+archive/bob) through its launchpad platform. To install the
packages you will **need administration rights** to your machine. Then:

```sh
$ sudo add-apt-repository ppa:biometrics/vlfeat 
$ sudo add-apt-repository ppa:biometrics/bob
$ sudo apt-get update
$ sudo apt-get install libvl-dev bob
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

## Issues with Ubuntu builds

1. We support all versions of Ubuntu starting at 10.04 (Lucid Lynx) and going up to 12.04 (Precise Pangolin). Versions 10.10 (Maverick Meerkat) and 11.04 (Natty Narwhal) though, ship with a buggy version of ImageMagick that does not like reading PPMs (see [issue #21](../issues/21). We are currently working on a work-around.
2. The current PPA of Bob depends on the development files of the package `VLFeat` (see [issue #49](../issues/49)). We are also working on a work-around for this issue that may ship with our next patch-level correction (1.0.2).

# Mac OSX

Follow instructions for [installing Bob at a Mac here](https://github.com/idiap/bob.mac/blob/master/ports/README.md).

## Issues with OSX

1. Sometimes, some ports will not compile with earlier versions of XCode. Just download the latest version before submitting a new issue to the bug tracker. You may want to look at details at [this MacPorts page](http://guide.macports.org/chunked/installing.xcode.html). If you upgrade your version of XCode and things stop working, you may need to do a full MacPorts reset [as described at this page](https://trac.macports.org/wiki/Migration).