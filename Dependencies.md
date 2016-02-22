This wiki page describes software dependencies required by Bob's compilation
**and** runtime. Furthermore, for each supported operating system, you'll find
detailed instructions on how to install all the equivalent software packages.

> Note we keep here a comprehensive list of *all* packages you may need to
> compile most of the available Bob packages. You may not need all this software
> for special deployments. You should choose whatever suits you best.  If you
> have problems or would like to report a success story, please use our [mailing
> list](https://groups.google.com/forum/?fromgroups#!forum/bob-devel) for
> discussions.

## Required software

This is a list of basic software that must be installed on any machine using
Bob packages:

Library | Min. Version | License | Notes
--------| ------------ | ------- | -----
Std. C/C++ Libraries | any | Depends on the compiler | Required by all packages with C/C++ bindings
[Blitz++](http://www.oonumerics.org/blitz) | 0.10 | [Artistic-2.0](http://www.opensource.org/licenses/Artistic-2.0) or LGPLv3+ or GPLv3+ | Required by all packages with C/C++ bindings
[Lapack](http://www.netlib.org/lapack) | any | BSD-style | Required by `bob.math`
[Python](http://www.python.org) | 2.5 | [Python-2.0](http://www.opensource.org/licenses/Python-2.0) | Required by all packages
[Boost](http://www.boost.org) | 1.34 | [BSL-1.0](http://www.opensource.org/licenses/BSL-1.0) | Required by all packages with C/C++ bindings
[fftw](http://www.fftw.org/) | 3.0? | [GPL-2.0](http://www.opensource.org/licenses/GPL-2.0) or later (also commercial) | Required by `bob.sp`
[HDF5](http://www.hdfgroup.org/HDF5) | 1.8.4 | [HDF5 License](ftp://ftp.hdfgroup.org/HDF5/current/src/unpacked/COPYING) (BSD-like, 5 clauses) | Required by all I/O operations (direct or indirect dependencies to `bob.io.base`)
[libpng](http://libpng.org/pub/png/libpng.html) | 1.2.42? | [libpng license](http://www.libpng.org/pub/png/src/libpng-LICENSE.txt) | Required by all packages that do image I/O and manipulation (depend directly or indirectly on `bob.io.image`)
[libtiff](http://www.remotesensing.org/libtiff/) | 3.9.2 | BSD-style | Required by all packages that do image I/O and manipulation (depend directly or indirectly on `bob.io.image`)
[giflib](http://giflib.sourceforge.net/) | 4.1.6-9 | [MIT](http://www.opensource.org/licenses/MIT) | Required by all packages that do image I/O and manipulation (depend directly or indirectly on `bob.io.image`)
[libjpeg](http://libjpeg.sourceforge.net/) | 6.2? | [GPL-2.0](http://www.opensource.org/licenses/GPL-2.0) or later (also commercial) | Required by all packages that do image I/O and manipulation (depend directly or indirectly on `bob.io.image`)
[libnetpbm](http://netpbm.sourceforge.net/doc/libnetpbm.html) | 10.0? | [MIT](http://www.opensource.org/licenses/MIT) | Required by all packages that do image I/O and manipulation (depend directly or indirectly on `bob.io.image`)
[FFMpeg](http://ffmpeg.org) or [libAV](http://libav.org) | 0.5 (ffmpeg) or 0.8 (libav) | [LGPL-2.1](http://www.opensource.org/licenses/LGPL-2.1) or later, or [GPL-2.0](http://www.opensource.org/licenses/GPL-2.0) or later | Required by all packages that do video I/O and manipulation (depend directly or indirectly on `bob.io.video`)
[MatIO](http://matio.sourceforge.net) | 1.3.3? | [BSD-2-Clause](http://www.opensource.org/licenses/BSD-2-Clause) | Required by all packages that do Matlab I/O and manipulation (depend directly or indirectly on `bob.io.matlab`)
[VLFeat](http://www.vlfeat.org/) | 0.9.14 | [BSD-2-Clause](http://www.opensource.org/licenses/BSD-2-Clause) | Required by `bob.ip.base` and all dependents
[LIBSVM](http://www.csie.ntu.edu.tw/~cjlin/libsvm/) | 2.89+ | [BSD-3-Clause](http://www.opensource.org/licenses/BSD-3-Clause) | Required by `bob.learn.libsvm` and all dependents
[CMake](http://www.cmake.org) | 2.8 | [BSD-3-Clause](http://www.opensource.org/licenses/BSD-3-Clause) | Required by all packages with C/C++ bindings. **Use at least CMake 2.8.12 on Mac OS X**.
[Dvipng](http://savannah.nongnu.org/projects/dvipng/) | 1.12? | [GPL-3.0](http://www.opensource.org/licenses/GPL-3.0) | Required by all packages (documentation generation)
[LaTeX](http://www.latex-project.org/) | any | ? | Required by all packages (documentation generation). You will also need to install the Extra-Latex fonts package.
[pkg-config](http://www.freedesktop.org/wiki/Software/pkg-config/) | any | [GPL-2.0](http://www.opensource.org/licenses/GPL-2.0) | Required to find dependencies while building bob packages.
[OpenCV](http://opencv.org/) | 2.0 ? | [BSD-3-Clause](http://www.opensource.org/licenses/BSD-3-Clause) | Required by `bob.ip.flandmark`

Here is a list of Python packages software that is also used by Bob. It is not
required that such software be installed at the moment you compile Bob. It will
be fetched automatically from PyPI otherwise.

> Some Python dependencies such as NumPy and SciPy should be preferably
> installed using your OS package manager: these packages may make use of
> optimized LAPACK and BLAS frameworks installed on your computer, which may
> substantially speed-up calculation. If you decide to install these packages
> by hand, on your own buildout or virtualenv, make sure you compile these with
> optimized LAPACK and BLAS support, as described on (the NumPy compilation
> wiki)[http://www.scipy.org/scipylib/building/linux.html].

Library | Min. Version | License | Notes
--------| ------------ | ------- | -----
[NumPy](http://numpy.scipy.org) | 1.3 | [BSD-3-Clause](http://www.opensource.org/licenses/BSD-3-Clause) | Required by all packages. If not installed natively on your machine, may not correctly use *optimized* LaPACK or BLAS implementations. Consequently, `bob.math` will *not* either.
[SciPy](http://www.scipy.org) | 0.7? | [BSD-3-Clause](http://www.opensource.org/licenses/BSD-3-Clause) | Required at least by `bob.ap`, `bob.learn.boosting`, `bob.ip.optflow.hornschunk` and `facereclib`
[Matplotlib](http://matplotlib.sourceforge.net) | 0.99 | Based on [Python-2.0](http://www.opensource.org/licenses/Python-2.0) | Required for plotting
[SQLAlchemy](http://www.sqlalchemy.org/) | 0.5 | [MIT](http://www.opensource.org/licenses/MIT) | Required by all database accessor packages (i.e., any that starts with `bob.db`)
[nose](http://nose.readthedocs.org) | 1.0? | [LGPL-2.1](http://www.opensource.org/licenses/LGPL-2.1) | For unit testing, on all packages
[Sphinx](http://sphinx.pocoo.org) | 0.6 | [BSD-2-Clause](http://www.opensource.org/licenses/BSD-2-Clause) | Required by all packages (documentation generation)
[Setuptools](http://trac.edgewall.org/wiki/setuptools) | 8.0 | [Python-2.0](http://www.opensource.org/licenses/Python-2.0) | Required by all packages (Buildout and package compilation)
[Pillow](http://python-pillow.github.io/) | 1.7.x? | BSD-like | Required by at least `bob.io.video` and `bob.ip.optflow.liu`
[IPython](http://ipython.scipy.org) | any | [BSD-3-Clause](http://www.opensource.org/licenses/BSD-3-Clause) | Recommended as interactive prompt

### Supported Python versions

Bob packages should compile and execute on a variety of Python versions. Here
are the versions regularly tested, for your reference:

Implementation | Version | Notes
-------------- | ------- | -----
CPython        | <=2.5   | <font color='red'>Unsupported</font>
CPython        |   2.6   | <font color='red'>Unsupported</font>
CPython        |   2.7   | <font color='green'>Tested regularly on Travis-CI</font>
CPython        |   3.0   | <font color='red'>Unsupported</font>
CPython        |   3.1   | <font color='red'>Unsupported</font>
CPython        |   3.2   | <font color='red'>Unsupported</font>
CPython        |   3.3   | <font color='green'>Tested regularly on Travis-CI</font>
CPython        |   3.4   | <font color='green'>Tested regularly on Travis-CI</font>
CPython        |   3.5   | <font color='green'>Tested regularly on Travis-CI</font>

## Ubuntu

In a single command, install all of the above minimal software stack:

```sh
$ sudo add-apt-repository ppa:biometrics/bob
$ sudo apt-get update
$ sudo apt-get install wget git-core pkg-config cmake python-dev python-support liblapack-dev libatlas-base-dev libblitz1-dev libavformat-dev libavcodec-dev libswscale-dev libboost-all-dev libmatio-dev libjpeg8-dev libnetpbm10-dev libpng12-dev libtiff4-dev libgif-dev libhdf5-serial-dev libfftw3-dev texlive-latex-recommended texlive-latex-extra texlive-fonts-recommended libsvm-dev libvl-dev dvipng python-numpy python-scipy dvipng libopencv-dev gcc g++ make
```

Furthermore, you may install some extra Python dependencies to avoid
downloading and re-compiling those on your machine:

```sh
$ sudo apt-get install python-argparse python-matplotlib python-tornado python-sqlalchemy python-sphinx python-nose python-setuptools python-imaging ipython python-ipdb
```

Use the native Python interpreter to install Bob packages.

> On recent versions of Ubuntu, it is also possible to install Python 3
> packages and an interpreter. Bob packages should compile fine with those
> as well. In this case, make sure to use `python3` as the interpreter when
> building Bob packages. Note, however, python3.2 is considered buggy and
> unsupported. If that is the version shipped with your distribution, we
> advise you to stay with python2.7. If you want to give it a try, install
> the following packages:

```sh
$ sudo apt-get install python3-matplotlib python3-tornado python3-sqlalchemy python3-sphinx python3-nose python3-setuptools python3-imaging ipython3 python3-ipdb python3-dev python3-numpy python3-scipy
```

## Debian

In a single command, install all of the above minimal software stack:

```sh
$ sudo apt-get update
$ sudo apt-get install wget git-core pkg-config cmake python-dev python-support liblapack-dev libatlas-base-dev libblitz0-dev libavformat-dev libavcodec-dev libswscale-dev libboost-all-dev libmatio-dev libjpeg8-dev libnetpbm10-dev libpng12-dev libtiff4-dev libgif-dev libhdf5-serial-dev libfftw3-dev texlive-latex-recommended texlive-latex-extra texlive-fonts-recommended libsvm-dev libvl-dev dvipng python-numpy python-scipy dvipng libopencv-dev gcc g++ make
```

Furthermore, you may install some extra Python dependencies to avoid
downloading and re-compiling those on your machine:

```sh
$ sudo apt-get install python-argparse python-matplotlib python-tornado python-sqlalchemy python-sphinx python-nose python-setuptools python-pil ipython python-ipdb
```

Use the native Python interpreter to install Bob packages.

> On recent versions of Debian, it is also possible to install Python 3
> packages and an interpreter. Bob packages should compile fine with those
> as well. In this case, make sure to use `python3` as the interpreter when
> building Bob packages. Note, however, python3.2 is considered buggy and
> unsupported. If that is the version shipped with your distribution, we
> advise you to stay with python2.7. If you want to give it a try, install
> the following packages:

```sh
$ sudo apt-get install python3-matplotlib python3-tornado python3-sqlalchemy python3-sphinx python3-nose python3-setuptools python3-imaging ipython3 python3-ipdb python3-dev python3-numpy python3-scipy
```

## Mac OSX (with MacPorts)

In a single command, install all of the above minimal software stack using
MacPorts:

```sh
$ sudo port install wget git pkgconfig cmake blitz ffmpeg python27 matio jpeg netpbm libpng tiff giflib texlive-latex-extra texlive-fonts-recommended hdf5 boost +python27 fftw-3 vlfeat libsvm +python27 +tools dvipng py27-numpy -atlas py27-scipy -atlas opencv
```

Furthermore, you may install some extra Python dependencies to avoid
downloading and re-compiling those on your machine:

```sh
$ sudo port install py27-ipython py27-ipdb py27-matplotlib py27-sphinx py27-sqlalchemy py27-nose py27-pillow py27-setuptools
```

### Choosing another version of Python

You may change the command lines above to install any version of Python you
wish to work with. After installation, it is recommended you select the default
Python interpreter using `port select python ...` to avoid potential problems
when having multiple interpreter versions installed.

> One word of caution: **Be consistent** with the python interpreter you use to
> compile and execute Bob packages. Mixing interpreters may result in crashes
> (if you are lucky) or unexpected behaviour.

### Caveats

In case you are experiencing trouble with a missing dependency to the python
package called Tornado, please reinstall matplotlib with the webagg variant.
There is a [packaging bug with matplotlib on
macports](https://trac.macports.org/ticket/40134) we are currently tracking.
For the time being, execute the following sequence of commands:

```sh
$ sudo port install py27-matplotlib +webagg
```

Please, also make sure Bob is compiled with the same compiler that compiled
your Python distribution. If you, for example, changed the default system
compiler to a MacPorts compiler, reset it **before `port install bob`**.
Unfortunately, the application binary interface (ABI) between different
possible OSX/MacPorts compilers is not always compatible. The most notable case
happens with `std::string` (`libstdc++`, the GNU C++ library implementation and
`libc++`, the version distributed by clang are implemented differently). If you
start observing import crashes, double-check all seems alright (more
information [at this MacPorts
wiki](https://trac.macports.org/wiki/UsingTheRightCompiler)). Here is our
setup, for your reference:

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