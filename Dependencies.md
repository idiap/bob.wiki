This wiki page describes software dependencies required by Bob's compilation
**and** runtime. Furthermore, for each supported operating system, you'll find
detailed instructions on how to install all the equivalent software packages.

Note we keep here a comprehensive list of *all* packages you may need to
compile most of the available Bob packages. You may not need all this software
for special deployments. You should choose whatever suits you best.  If you
have problems or would like to report a success story, please use our [mailing
list](https://groups.google.com/forum/?fromgroups#!forum/bob-devel) for
discussions.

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
  <td>[Blitz++](http://www.oonumerics.org/blitz)</td>
  <td>0.10</td>
  <td>[Artistic-2.0](http://www.opensource.org/licenses/Artistic-2.0) or LGPLv3+ or GPLv3+</td>
  <td>Required by all packages with C/C++ bindings</td>
</tr>

<tr>
  <td>[Lapack](http://www.netlib.org/lapack)</td>
  <td>any</td>
  <td>BSD-style</td>
  <td>Required by `bob.math`</td>
</tr>

<tr>
  <td>[Python](http://www.python.org)</td>
  <td>2.5</td>
  <td>[Python-2.0](http://www.opensource.org/licenses/Python-2.0)</td>
  <td>Required by all packages</td>
</tr>

<tr>
  <td>[Boost](http://www.boost.org)</td>
  <td>1.34</td>
  <td>[BSL-1.0](http://www.opensource.org/licenses/BSL-1.0)</td>
  <td>Required by all packages with C/C++ bindings</td>
</tr>

<tr>
  <td>[fftw](http://www.fftw.org/)</td>
  <td>3.0?</td>
  <td>[GPL-2.0](http://www.opensource.org/licenses/GPL-2.0) or later (also commercial)</td>
  <td>Required by `bob.sp`</td>
</tr>

<tr>
  <td>[HDF5](http://www.hdfgroup.org/HDF5)</td>
  <td>1.8.4</td>
  <td>[HDF5 License](ftp://ftp.hdfgroup.org/HDF5/current/src/unpacked/COPYING) (BSD-like, 5 clauses)</td>
  <td>Required by all I/O operations (direct or indirect dependencies to `bob.io.base`)</td>
</tr>

<tr>
  <td>[libpng](http://libpng.org/pub/png/libpng.html)</td>
  <td>1.2.42?</td>
  <td>[libpng license](http://www.libpng.org/pub/png/src/libpng-LICENSE.txt)</td>
  <td>Required by all packages that do image I/O and manipulation (depend directly or indirectly on `bob.io.image`)</td>
</tr>

<tr>
  <td>[libtiff](http://www.remotesensing.org/libtiff/)</td>
  <td>3.9.2</td>
  <td>BSD-style</td>
  <td>Required by all packages that do image I/O and manipulation (depend directly or indirectly on `bob.io.image`)</td>
</tr>

<tr>
  <td>[giflib](http://giflib.sourceforge.net/)</td>
  <td>4.1.6-9</td>
  <td>[MIT](http://www.opensource.org/licenses/MIT)</td>
  <td>Required by all packages that do image I/O and manipulation (depend directly or indirectly on `bob.io.image`)</td>
</tr>

<tr>
  <td>[libjpeg](http://libjpeg.sourceforge.net/)</td>
  <td>6.2?</td>
  <td>[GPL-2.0](http://www.opensource.org/licenses/GPL-2.0) or later (also commercial)</td>
  <td>Required by all packages that do image I/O and manipulation (depend directly or indirectly on `bob.io.image`)</td>
</tr>

<tr>
  <td>[libnetpbm](http://netpbm.sourceforge.net/doc/libnetpbm.html)</td>
  <td>10.0?</td>
  <td>[MIT](http://www.opensource.org/licenses/MIT)</td>
  <td>Required by all packages that do image I/O and manipulation (depend directly or indirectly on `bob.io.image`)</td>
</tr>

<tr>
  <td>[FFMpeg](http://ffmpeg.org) or [libAV](http://libav.org)</td>
  <td>0.5 (ffmpeg) or 0.8 (libav)</td>
  <td>[LGPL-2.1](http://www.opensource.org/licenses/LGPL-2.1) or later, or [GPL-2.0](http://www.opensource.org/licenses/GPL-2.0) or later</td>
  <td>Required by all packages that do video I/O and manipulation (depend directly or indirectly on `bob.io.video`)</td>
</tr>

<tr>
  <td>[MatIO](http://matio.sourceforge.net)</td>
  <td>1.3.3?</td>
  <td>[BSD-2-Clause](http://www.opensource.org/licenses/BSD-2-Clause)</td>
  <td>Required by all packages that do Matlab I/O and manipulation (depend directly or indirectly on `bob.io.matlab`)</td>
</tr>

<tr>
  <td>[VLFeat](http://www.vlfeat.org/)</td>
  <td>0.9.14</td>
  <td>[BSD-2-Clause](http://www.opensource.org/licenses/BSD-2-Clause)</td>
  <td>Required by `bob.ip.base` and all dependents</td>
</tr>

<tr>
  <td>[LIBSVM](http://www.csie.ntu.edu.tw/~cjlin/libsvm/)</td>
  <td>2.89+</td>
  <td>[BSD-3-Clause](http://www.opensource.org/licenses/BSD-3-Clause)</td>
  <td>Required by `bob.learn.libsvm` and all dependents</td>
</tr>

<tr>
  <td>[CMake](http://www.cmake.org)</td>
  <td>2.8</td>
  <td>[BSD-3-Clause](http://www.opensource.org/licenses/BSD-3-Clause)</td>
  <td>Required by all packages with C/C++ bindings</td>
</tr>

<tr>
  <td>[Dvipng](http://savannah.nongnu.org/projects/dvipng/)</td>
  <td>1.12?</td>
  <td>[GPL-3.0](http://www.opensource.org/licenses/GPL-3.0)</td>
  <td>Required by all packages (documentation generation)</td>
</tr>

<tr>
  <td>[LaTeX](http://www.latex-project.org/)</td>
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
  <td>[NumPy](http://numpy.scipy.org)</td>
  <td>1.3</td>
  <td>[BSD-3-Clause](http://www.opensource.org/licenses/BSD-3-Clause)</td>
  <td>Required by all packages. If not installed natively on your machine, may
  not correctly use *optimized* LaPACK or BLAS implementations. Consequently,
  `bob.math` will *not* either.</td>
</tr>

<tr>
  <td>[SciPy](http://www.scipy.org)</td>
  <td>0.7?</td>
  <td>[BSD-3-Clause](http://www.opensource.org/licenses/BSD-3-Clause)</td>
  <td>Required at least by `bob.ap`, `bob.learn.boosting`, `bob.ip.optflow.hornschunk` and `facereclib`</td>
</tr>

<tr>
  <td>[Matplotlib](http://matplotlib.sourceforge.net)</td>
  <td>0.99</td>
  <td>Based on [Python-2.0](http://www.opensource.org/licenses/Python-2.0)</td>
  <td>Required for plotting</td>
</tr>

<tr>
  <td>[SQLAlchemy](http://www.sqlalchemy.org/)</td>
  <td>0.5</td>
  <td>[MIT](http://www.opensource.org/licenses/MIT)</td>
  <td>Required by all database accessor packages (i.e., any that starts with
  `bob.db`)</td>
</tr>

<tr>
  <td>[nose](http://nose.readthedocs.org)</td>
  <td>1.0?</td>
  <td>[LGPL-2.1](http://www.opensource.org/licenses/LGPL-2.1)</td>
  <td>For unit testing, on all packages</td>
</tr>

<tr>
  <td>[Sphinx](http://sphinx.pocoo.org)</td>
  <td>0.6</td>
  <td>[BSD-2-Clause](http://www.opensource.org/licenses/BSD-2-Clause)</td>
  <td>Required by all packages (documentation generation)</td>
</tr>

<tr>
  <td>[Setuptools](http://trac.edgewall.org/wiki/setuptools)</td>
  <td>any</td>
  <td>[Python-2.0](http://www.opensource.org/licenses/Python-2.0)</td>
  <td>Required by all packages (documentation generation)</td>
</tr>

<tr>
  <td>[Pillow](http://python-pillow.github.io/)</td>
  <td>1.7.x?</td>
  <td>BSD-like</td>
  <td>Required by at least `bob.io.video` and `bob.ip.optflow.liu`</td>
</tr>

<tr>
  <td>[IPython](http://ipython.scipy.org)</td>
  <td>any</td>
  <td>[BSD-3-Clause](http://www.opensource.org/licenses/BSD-3-Clause)</td>
  <td>Recommended as interactive prompt</td>
</tr>

</table>

# Ubuntu

In a single command, install all of the above software stack:

```sh
$ sudo add-apt-repository ppa:biometrics/bob
$ sudo apt-get update
$ sudo apt-get install git-core cmake python-dev python-support python-numpy python-argparse python-scipy python-matplotlib python-sqlalchemy liblapack-dev libatlas-base-dev libblitz1-dev libavformat-dev libavcodec-dev libswscale-dev libboost-all-dev libmatio-dev libjpeg8-dev libnetpbm10-dev libpng12-dev libtiff4-dev libgif-dev libhdf5-serial-dev libfftw3-dev texlive-latex-recommended texlive-latex-extra texlive-fonts-recommended libsvm-dev libvl-dev python-sphinx dvipng python-nose python-setuptools python-imaging ipython python-ipdb
```

Use the native Python interpreter to install Bob packages.

> On recent versions of Ubuntu, it is also possible to install Python 3
> packages and an interpreter. Bob packages should compile fine with those
> as well. In this case, make sure to use `python3` as the interpreter when
> building Bob packages.

# Mac OSX

In a single command, install all of the above software stack using MacPorts:

```sh
$ sudo port install git-core cmake blitz ffmpeg python27 py27-numpy -atlas matio jpeg netpbm libpng tiff giflib py27-ipython py27-ipdb py27-matplotlib py27-sphinx texlive-latex-extra texlive-fonts-recommended hdf5-18 boost +python27 py27-scipy +no_atlas fftw-3 vlfeat libsvm +python27 +tools dvipng py27-sqlalchemy py27-nose py27-pillow py27-setuptools
```

> You may change the command-line above to install any version of Python you
> wish to work with. Just make sure you select the default Python interpreter
> using `port select python ...`.

## Caveats

Bob 2.x is mostly `Boost.Python` free, except for `bob.learn.misc`, which has
still not been fully ported into the new framewokr. In case you need to use
that package, make sure it is compiled with the same Python variant as the one
for the `Boost` port. If you find incompatibilities between your selected
python variant and Boost's, try finding out which variant Boost was installed
with and match `bob.learn.misc` to that one or vice-versa. You can find which
variant of Boost is installed like this:

```sh
$ port installed boost
The following ports are currently installed:
  boost @1.51.0_0+python27 (active)
```

In case you are experiencing trouble with a missing depency to the python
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
