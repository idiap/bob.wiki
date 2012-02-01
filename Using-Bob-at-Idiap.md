# Working with Bob in Idiap

> Note: Consult the status of nightly builds visiting the [BuildBot status](https://www.idiap.ch/software/bob/buildbot/waterfall/) page.

First of all: Welcome to the team!

If you are at Idiap as an user or as developer of Bob, you don't need to download packages and setup things locally as for outside users. We conveniently organize things in the internal filesystems so it is easy to access from any intranet computer. To get started using Bob do the following:

1. Choose the release you want to work with by selecting available builds in `/idiap/group/torch5spro/nightlies/` or `/idiap/group/torch5spro/releases`.

2. Setup your shell to pick up libraries and extensions from that area:

```sh
$ <path-to-the-area>/<release>/bin/shell.py
```

3. Now you can start using and compiling against the Bob release of your choice.

The setup above defaults to use the optimized builds of Bob, which will execute significantly faster. If you want to work against a debug build, just append a `-d` to the command line:

```sh
$ <path-to-the-area>/<release>/bin/setup.py -d
```

To always compile against the latest nightly release, use the symbolic link called `last` in the the above mentioned directories:

```sh
$ /idiap/group/torch5spro/nightlies/last/bin/shell.py
```

> Note: If you are compiling and working against nightly builds, please remember these builds "shift" on a weekly basis. If you don't refresh your environment for too long, you may find inconsistencies on the generated cmake builds. If you use the "last" link, you can reset cmake by erasing the file `build/<architecure>/CMakeCache.txt`. Otherwise, just leave the current shell, start a new one and re-launch your build.

Proceed and read other detailed information in our BobUserGuide. (Of course, you may skip the installation steps!) You will also find interesting variations of `shell.py` usage at BobInstallation.

## Latest stable and developement releases

A few internal releases are available internally at Idiap.

* [v0.1-pre-numpy](https://www.idiap.ch/software/bob/chrome/site/docs/releases/v0.1-pre-numpy/sphinx/html/doc/): Modifications done up to move to pure NumPy ndarray support
* [v0.2-pre-bob](https://www.idiap.ch/software/bob/chrome/site/docs/releases/v0.2-pre-bob/sphinx/html/doc/): Modifications done up to the change in name to Bob