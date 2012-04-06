The easiest way to start using Bob in your scripts, is to find a pre-packaged binary version ready that is ready to install for your platform. Packaging is constantly being revised and updated - even for a given release of Bob. We may add new installation methods or update/outdate packages and dependencies as we sediment deployment of a release. Keep an eye on this wiki page for updates.

On the other hand, if the supported binary installation methods are not appropriate or you would like to become a developer of Bob, you should compile it yourself as explained at [the documentation](http://www.idiap.ch/software/bob/docs/nightlies/last/bob/sphinx/html/doc/Compilation.html). Platform agnostic installation instructions are available at the [INSTALL.md](../blob/master/INSTALL.md) document at the root of any Bob tarball or checkout.  If you have problems or would like to report a success story, please use our [mailing list](https://groups.google.com/forum/?fromgroups#!forum/bob-devel) for discussions.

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

# Mac OSX

> **WARNING: Instructions contained in this section are not operational yet - keep an eye for updates**

We provide a Portfile repository that contains the description of Bob. To use it, you first have to install [MacPorts](http://www.macports.org/install.php) as explained on their home page. Then, edit your `<prefix>/etc/macports/sources.conf` (`<prefix>` is normally `/opt/local`) file to contain our ports repository: `rsync://www.idiap.ch/software/bob/ports` by inserting an entry **before** the last entry in that file like this:

```sh
rsync://www.idiap.ch/software/bob/ports/
```

Once that is done, installing Bob should be straight forward:

```sh
$ sudo port selfupdate
$ py=python26 #choose the most adequate version of python you need
$ sudo port install boost +${py} opencv +${py} bob +${py} +qt4 +opencv +doc
```

## Caveats with OSX

### Always make sure you have the latest XCode

Sometimes, some ports will not compiler with earlier versions of XCode. Just download the latest version before submitting an new issue to the bug tracker. You may want to look at details at [this MacPorts page](http://guide.macports.org/chunked/installing.xcode.html). If you upgrade your version of XCode and things stop working, you may need to do a full MacPorts reset [as described at this page](https://trac.macports.org/wiki/Migration).