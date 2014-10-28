This wiki page describes how to install dependencies required by Bob's
compilation **and** runtime. For each supported environment, you'll find
instructions on how to install required software. Note we keep here a
comprehensive list of *all* packages you may need to compile most of the
available Bob packages. You may not need all this software for special
deployments. You should choose whatever suits you best.

If you have problems or would like to report a success story, please use our
[mailing list](https://groups.google.com/forum/?fromgroups#!forum/bob-devel)
for discussions.

# Required software

This is a list of basic software that must be installed on any machine using
Bob packages:

<table>

<tr>
  <th>Library</th>
  <th>Min. Version</th>
  <th>License</th>
  <th>Notes</th>
</tr>

<tr>
  <td>Std. C/C++ Libraries</td>
  <td>any</td>
  <td>Depends on the compiler</td>
  <td>Required by all packages with C/C++ bindings</td>
</tr>

<tr>
  <td><a href="http://www.oonumerics.org/blitz">Blitz++</a></td>
  <td>0.10</td>
  <td><a href="http://www.opensource.org/licenses/Artistic-2.0">Artistic-2.0</a> or LGPLv3+ or GPLv3+</td>
  <td>Required by all packages with C/C++ bindings</td>
</tr>

<tr>
  <td><a href="http://www.netlib.org/lapack">Lapack</a></td>
  <td>any</td>
  <td>BSD-style</td>
  <td>Required by <code>bob.math</code></td>
</tr>

<tr>
  <td><a href="http://www.python.org">Python</a></td>
  <td>2.5</td>
  <td><a href="http://www.opensource.org/licenses/Python-2.0">Python-2.0</a></td>
  <td>Required by all packages</td>
</tr>

<tr>
  <td><a href="http://www.boost.org">Boost</a></td>
  <td>1.34</td>
  <td><a href="http://www.opensource.org/licenses/BSL-1.0">BSL-1.0</a></td>
  <td>Required by all packages with C/C++ bindings</td>
</tr>

<tr>
  <td><a href="http://www.fftw.org/">fftw</a></td>
  <td>3.0?</td>
  <td><a href="http://www.opensource.org/licenses/GPL-2.0">GPL-2.0</a> or later (also commercial)</td>
  <td>Required by <code>bob.sp</code></td>
</tr>

<tr>
  <td><a href="http://www.hdfgroup.org/HDF5">HDF5</a></td>
  <td>1.8.4</td>
  <td><a href="ftp://ftp.hdfgroup.org/HDF5/current/src/unpacked/COPYING">HDF5 License</a> (BSD-like, 5 clauses)</td>
  <td>Required by all I/O operations (direct or indirect dependencies to <code>bob.io.base</code>)</td>
</tr>

<tr>
  <td><a href="http://libpng.org/pub/png/libpng.html">libpng</a></td>
  <td>1.2.42?</td>
  <td><a href="http://www.libpng.org/pub/png/src/libpng-LICENSE.txt">libpng license</a></td>
  <td>Required by all packages that do image I/O and manipulation (depend directly or indirectly on <code>bob.io.image</code>)</td>
</tr>

<tr>
  <td><a href="http://www.remotesensing.org/libtiff/">libtiff</a></td>
  <td>3.9.2</td>
  <td>BSD-style</td>
  <td>Required by all packages that do image I/O and manipulation (depend directly or indirectly on <code>bob.io.image</code>)</td>
</tr>

<tr>
  <td><a href="http://giflib.sourceforge.net/">giflib</a></td>
  <td>4.1.6-9</td>
  <td><a href="http://www.opensource.org/licenses/MIT">MIT</a></td>
  <td>Required by all packages that do image I/O and manipulation (depend directly or indirectly on <code>bob.io.image</code>)</td>
</tr>

<tr>
  <td><a href="http://libjpeg.sourceforge.net/">libjpeg</a></td>
  <td>6.2?</td>
  <td><a href="http://www.opensource.org/licenses/GPL-2.0">GPL-2.0</a> or later (also commercial)</td>
  <td>Required by all packages that do image I/O and manipulation (depend directly or indirectly on <code>bob.io.image</code>)</td>
</tr>

<tr>
  <td><a href="http://netpbm.sourceforge.net/doc/libnetpbm.html">libnetpbm</a></td>
  <td>10.0?</td>
  <td><a href="http://www.opensource.org/licenses/MIT">MIT</a></td>
  <td>Required by all packages that do image I/O and manipulation (depend directly or indirectly on <code>bob.io.image</code>)</td>
</tr>

<tr>
  <td><a href="http://ffmpeg.org">FFMpeg</a> or <a href="http://libav.org">libAV</a></td>
  <td>0.5 (ffmpeg) or 0.8 (libav)</td>
  <td><a href="http://www.opensource.org/licenses/LGPL-2.1">LGPL-2.1</a> or later, or <a href="http://www.opensource.org/licenses/GPL-2.0">GPL-2.0</a> or later</td>
  <td>Required by all packages that do video I/O and manipulation (depend directly or indirectly on <code>bob.io.video</code>)</td>
</tr>

<tr>
  <td><a href="http://matio.sourceforge.net">MatIO</a></td>
  <td>1.3.3?</td>
  <td><a href="http://www.opensource.org/licenses/BSD-2-Clause">BSD-2-Clause</a></td>
  <td>Required by all packages that do Matlab I/O and manipulation (depend directly or indirectly on <code>bob.io.matlab</code>)</td>
</tr>

<tr>
  <td><a href="http://www.vlfeat.org/">VLFeat</a></td>
  <td>0.9.14</td>
  <td><a href="http://www.opensource.org/licenses/BSD-2-Clause">BSD-2-Clause</a></td>
  <td>Required by <code>bob.ip.base</code> and all dependents</td>
</tr>

<tr>
  <td><a href="http://www.csie.ntu.edu.tw/~cjlin/libsvm/">LIBSVM</a></td>
  <td>2.89+</td>
  <td><a href="http://www.opensource.org/licenses/BSD-3-Clause">BSD-3-Clause</a></td>
  <td>Required by <code>bob.learn.libsvm</code> and all dependents</td>
</tr>

<tr>
  <td><a href="http://www.cmake.org">CMake</a></td>
  <td>2.8</td>
  <td><a href="http://www.opensource.org/licenses/BSD-3-Clause">BSD-3-Clause</a></td>
  <td>Required by all packages with C/C++ bindings</td>
</tr>

<tr>
  <td><a href="http://savannah.nongnu.org/projects/dvipng/">Dvipng</a></td>
  <td>1.12?</td>
  <td><a href="http://www.opensource.org/licenses/GPL-3.0">GPL-3.0</a></td>
  <td>Required by all packages (documentation generation)</td>
</tr>

<tr>
  <td><a href="http://www.latex-project.org/">LaTeX</a></td>
  <td>any</td>
  <td>?</td>
  <td>Required by all packages (documentation generation). You will also need
  to install the Extra-Latex fonts package.</td>
</tr>

</table>

Here is a list of Python packages software that is also used by Bob. It is not
required that such software be installed at the moment you compile Bob. It will
be fetched automatically from PyPI otherwise.

<table>

<tr>
  <th>Library</th>
  <th>Min. Version</th>
  <th>License</th>
  <th>Notes</th>
</tr>

<tr>
  <td><a href="http://numpy.scipy.org">NumPy</a></td>
  <td>1.3</td>
  <td><a href="http://www.opensource.org/licenses/BSD-3-Clause">BSD-3-Clause</a></td>
  <td>Required by all packages. If not installed natively on your machine, may
  not correctly use *optimized* LaPACK or BLAS implementations. Consequently,
  <code>bob.math</code> won't either.</td>
</tr>

<tr>
  <td><a href="http://www.scipy.org">SciPy</a></td>
  <td>0.7?</td>
  <td><a href="http://www.opensource.org/licenses/BSD-3-Clause">BSD-3-Clause</a></td>
  <td>Required at least by <code>bob.ap</code>, <code>bob.learn.boosting</code>, <code>bob.ip.optflow.hornschunk</code> and <code>facereclib</code></td>
</tr>

<tr>
  <td><a href="http://matplotlib.sourceforge.net">Matplotlib</a></td>
  <td>0.99</td>
  <td>Based on <a href="http://www.opensource.org/licenses/Python-2.0">Python-2.0</a></td>
  <td>Required for plotting</td>
</tr>

<tr>
  <td><a href="http://www.sqlalchemy.org/">SQLAlchemy</a></td>
  <td>0.5</td>
  <td><a href="http://www.opensource.org/licenses/MIT">MIT</a></td>
  <td>Required by all database accessor packages (i.e., any that starts with
  <code>bob.db</code>)</td>
</tr>

<tr>
  <td><a href="http://code.google.com/p/argparse/">argparse</a></td>
  <td>1.2</td>
  <td><a href="http://www.opensource.org/licenses/Python-2.0">Python-2.0</a></td>
</tr>

<tr>
  <td><a href="http://nose.readthedocs.org">nose</a></td>
  <td>1.0?</td>
  <td><a href="http://www.opensource.org/licenses/LGPL-2.1">LGPL-2.1</a></td>
</tr>

<tr>
  <td><a href="http://sphinx.pocoo.org">Sphinx</a></td>
  <td>0.6</td>
  <td><a href="http://www.opensource.org/licenses/BSD-2-Clause">BSD-2-Clause</a></td>
  <td>Required by all packages (documentation generation)</td>
</tr>

<tr>
  <td><a href="http://trac.edgewall.org/wiki/setuptools">Setuptools</a></td>
  <td>any</td>
  <td><a href="http://www.opensource.org/licenses/Python-2.0">Python-2.0</a></td>
  <td>Required by all packages (documentation generation)</td>
</tr>

<tr>
  <td><a href="http://python-pillow.github.io/">Pillow</a></td>
  <td>1.7.x?</td>
  <td>BSD-like</td>
  <td>Required by at least <code>bob.io.video</code> and
  <code>bob.ip.optflow.liu</code></td>
</tr>

<tr>
  <td><a href="http://ipython.scipy.org">IPython</a></td>
  <td>any</td>
  <td><a href="http://www.opensource.org/licenses/BSD-3-Clause">BSD-3-Clause</a></td>
  <td>Recommended as interactive prompt</td>
</tr>

</table>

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
