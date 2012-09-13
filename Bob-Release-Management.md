For managing and building a bob release, please read on.

> Notes for later editing (concerning database and setuptool changes):
>
> * One must set bob's bin/version.py script to automatically produce increased release numbers for
>   setuptools. Have a look at that file for an explanation. The strategy should be applied after tagging
>   and branching so as to mark the begin of a new development cycle.

# A Note on Version Numbers

Version numbers in Bob are composed of 3-tier string: `M.m.p`. The value of `M` is a number starting at 1. This number is changed in case of a major release that brings new APIs and concepts to the table. The value of `m` is a number starting at 0 (zero). Every time a new API is available (but no conceptual modifications are done to the platform) that number is increased. Finally, the value of `p` represents the patch level, starting at 0 (zero). Every time we need to post a new version of Bob that does not bring incompatible API modifications, that number is increased. For example, version `1.0.0` is the first release of Bob. Version `1.0.1` would be the first patch release.

When building a release, you must first defined what kind of changes this release will contain and issues it will fix. You should then go through [our currently opened issues list](../issues) and define which of those problems will be fixed and the time schedule for the release. Create a new `milestone` with the release number that will contain the fixes.

# Steps for building a new release

After you have defined the contents of the release and the release date has come, you should follow the instructions bellow

## Branching and Tagging

If there is an API change, first create a branch at github to accommodate fixes for this release. The branch name should be `M.m` where `M` and `m` represent the major and minor release numbers as explained above. Once you are happy with the branched code, tag it with the final release number. The tag names should be `vM.m.p` (notice the prefix `v`) as where `M`, `m` and `p` represent the major, minor and patch-level version numbers. **There should be no exceptions to this rule**.

To create a new branch, make sure you are at the `master` branch:

```sh
$ git branch -l
```

If not, check it out.

```sh
$ git checkout master
```

Branch from that point. For example:

```sh
$ git branch 1.1
```

Push your new branch back to github:

```sh
$ git checkout 1.1
$ git push origin 1.1
```

Now tag your branch and push that as well:

```sh
$ git tag v1.1.0
$ git push --tags
```

## Tag the databases

You need to freeze a version of the databases that will go with the release. Those are, normally, the latest nightlies. If that *is* the case, then just:

```sh
$ /idiap/group/torch5spro/databases/freeze_databases.sh 1.0.0
```

Otherwise, if the databases are not coming from the nightlies, you must create them with your branched version of Bob and upload the created databases to the directory `/idiap/group/torch5spro/databases/releases/vM.m.p`. If you are at Idiap, Bob itself can help you copying the databases with, for example:

```sh
$ mkdir /idiap/group/torch5spro/databases/releases/v1.0.2
$ bob_dbmanage.py all copy /idiap/group/torch5spro/databases/releases/v1.0.2
```

## Packaging

Once you have tagged the repository, you must create the packages (from the tagged version) and place them at our web server. The correct [place to upload the packages is here](https://github.com/idiap/bob/downloads). Here is a simple script that will create the packages and place a backup on [our Idiap site](http://www.idiap.ch/software/bob/packages/):

```sh
$ /idiap/group/torch5spro/packages/make_package.sh 1.0.0
```

After the zipball is created, upload it to the above Github URL.

## Build the release for Idiap users

After creating the packages, you should do a local build for Idiap users of the package. This build will be used internally and will serve as well as the document root exposed on the web for the documentation of the respective release. Releases are placed in the directory `/idiap/group/torch5spro/releases`. Before you start, it is probably prudent to remove any other old release that is _too_ old. Make sure with your colleagues before doing so. Somebody may still be using that! So, hands to work:

```sh
$ /idiap/group/torch5spro/releases/build_release.sh 1.0.0
```

That command should get you done with the building. You may tweak it if you need to.

## Create our web page links

Once you have built and installed everything, you need to go back to the web and place links where required so people can find the new release. Just go to our [wiki page on releases](https://github.com/idiap/bob/wiki/Releases) and follow the structure to add a new release.

## Create the binary packages

Currently, there are two sub-systems we support:

1. Linux with an Ubuntu PPA
2. MacOSX with MacPorts

Make sure that our [Packages](Packages) wiki is still up-to-date with instructions. Upload the new packages to the respective systems. More instructions may be found on [our Debian packaging software](https://github.com/idiap/bob.debian) and on [our OSX packaging software](https://github.com/idiap/bob.mac).

## Announce the new release

That is it! You have made it! The time has come to announce the release. Just inform the appropriate channels (mailing lists, twitter, etc).