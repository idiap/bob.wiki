# Working with Bob in Idiap

> Note: Consult the status of nightly builds visiting the [BuildBot status](https://www.idiap.ch/software/bob/buildbot/waterfall/) page.

First of all: Welcome to the team!

If you are at Idiap as an user or as developer of Bob, you don't need to download packages and setup things locally as for outside users. We conveniently organize things in the internal filesystems so it is easy to access from any intranet computer. To get started using Bob do the following:

1. Choose the release you want to work with by selecting available builds in `/idiap/group/torch5spro/nightlies/` or `/idiap/group/torch5spro/releases`.

2. Setup your shell to pick up libraries and extensions from that area:

```sh
$ <path-to-the-area>/<release>/install/linux-x86_64-release/bin/shell.py
# or
$ <path-to-the-area>/<release>/install/linux-x86_64-debug/bin/shell.py #debug binaries
```

3. Now you can start using and compiling against the Bob release of your choice.

To always compile against the latest nightly release, use the symbolic link called `last` in the the above mentioned directories:

```sh
$ /idiap/group/torch5spro/nightlies/last/install/linux-x86_64-release/shell.py
```

> Note: If you are compiling and working against nightly builds, please remember these builds "shift" on a weekly basis.
> This may impact grid jobs or external C/C++ modules compiled against Bob. Make sure you reconfigure often if you use the
> nightly builds as the basis of your development.

Proceed and read other detailed information in our [user guide](http://www.idiap.ch/software/bob/) from our website.

## Latest stable and developement releases

A few internal releases are available at Idiap.

* [v0.1-pre-numpy](https://www.idiap.ch/software/bob/chrome/site/docs/releases/v0.1-pre-numpy/sphinx/html/doc/): Modifications done up to move to pure NumPy ndarray support
* [v0.2-pre-bob](https://www.idiap.ch/software/bob/chrome/site/docs/releases/v0.2-pre-bob/sphinx/html/doc/): Modifications done up to the change in name to Bob