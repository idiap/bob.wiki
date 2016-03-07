# Getting started

[Anaconda](https://www.continuum.io/anaconda) is a python distribution which comes with `conda` as its package manager besides `pip`. `conda` can package every program and not just python libraries. `conda` packages are usually compiled binary packages and you do not need to compile them.

To get started install [Miniconda](http://conda.pydata.org/miniconda.html) (recommended) or [Anaconda](https://www.continuum.io/anaconda) (Anaconda comes with Miniconda and some extra packages already installed).


***
**Note**: You only need to install Miniconda (or Anaconda) on your computer and all other dependencies will be installed using `conda`. Hence, there is no need to install the dependencies that are mentioned [here](https://github.com/idiap/bob/wiki/Dependencies).
***


* Make sure that `conda` is in your path and get familiar with `conda` by reading the [docs](http://conda.pydata.org/docs/index.html):
    * `which conda`
* Add our channel(s):
    * `conda config --add channels jakirkham` we use this channel to pull some dependencies.
    * `conda config --add channels bobpkgs`
* Create a new environment and switch to that environment:
    * `conda create -n test_env_0 python=2.7` you can specify the version of python that you want to use here.
    * `source activate test_env_0`
* Install the packages that you want to use:
    * `conda install nomkl openblas bob.bio.gmm bob.bio.face bob.db.mobio` we currently do not support `mkl` so please install `nomkl` and `openblas` first as it is shown in this example.

And now you are ready to run your programs. 

```
$ python
 import bob.bio.gmm
 ...
```

Now that you have all the dependencies and required `bob` packages installed, it is a good idea to follow the rest of our Installation guide from [Using zc.buildout](https://github.com/idiap/bob/wiki/Installation#using-zcbuildout-for-production). Remember to use the `python` that you installed with `conda create -n ...` earlier.

***
**Note**: Our `zc.buildout` scripts usually pulls some extra python libraries such as `sphinx coverage nose`. You can install those with `conda` first to avoid their compilation on your pc.
***

# Advantages of using `conda`
* `conda` is available for 32bit and 64bit of Linux, MacOSX, and Windows. This means all binary deployments are done using `conda`.
* `conda` offers many packages by itself such as `gcc` or `opencv`. This means that you do need to install any dependency before installing `conda`.
* `conda` has some sophisticated environment management mechanisms which takes care of a lot of issues that are known to virtual environments.
* `sudo` or administrative permissions are not required for using `conda`.
* `conda` provides `numpy`, `scipy`, and etc. packages built with Intel MKL.

# Supported platforms for `bob` packages
Currently our packages are being compiled for Python 2.7 and 3.5 on Linux 64bit.
MacOSX 64bit builds are also on the way.
However, you can compile our `conda` packages on your PC for your desired python version or operating system.

# Compiling packages
If some package does not exist for your desired package version or python version or operating system, you can compile `conda` packages on your computer. `conda` uses recipes to build packages. Our recipes are located at <https://github.com/bioidiap/bob.conda> and a general list of conda recipes is available at <https://github.com/conda/conda-recipes>.

To learn more about `conda` packages refer to <http://conda.pydata.org/docs/building/build.html>.

# Missing packages
If some packages are missing from `conda`, you can install them using your native package manager in your operating system or using `pip` if they are python libraries e.g. `pip install gridtk`.

