# Getting started

[Anaconda](https://www.continuum.io/anaconda) is a python distribution which comes with `conda` as its package manager besides `pip`. `conda` can package every program and not just python libraries. `conda` packages are usually compiled binary packages and you do not need to compile them.

To get started install [Miniconda](http://conda.pydata.org/miniconda.html) (recommended) or [Anaconda](https://www.continuum.io/anaconda) (Anaconda comes with Miniconda and some extra packages already installed).


***
**Note**: You only need to install Miniconda (or Anaconda) on your computer and all other dependencies will be installed using `conda`. Hence, there is no need to install the dependencies that are mentioned [here](https://github.com/idiap/bob/wiki/Dependencies).
***


* Make sure that `conda` is in your path and get familiar with `conda` by reading the [docs](http://conda.pydata.org/docs/index.html):
    * `which conda`
    * `conda update -n root conda`
* Add the `conda-forge` channel (a community led channel):
    * `conda config --add channels conda-forge`
        * Before we used to have a channel named `bobpkgs` but that is deprecated now and you need to remove it from your `~/.condarc` if you were using it.
* Create a new environment and switch to that environment:
    * `conda create -n test_env_0 python=2.7` you can specify the version of python that you want to use here.
    * `source activate test_env_0`
         * You **always** need to activate your environments using `source activate environment_name` before you start using them.
* Install the packages that you want to use:
    * `conda install bob.ip.base bob.io.base bob.io.image`

And now you are ready to run your programs. 

```
$ python
 import bob.io.base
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
Currently our packages are being compiled for Python 2.7, 3.4, and 3.5 on Linux and MacOSX 64bit.

# Installation on Mac
If any C/C++ code needs to be built using conda environment (e.g., with buildout), please make sure Clang compiler is used and the following flags are set:
```
export CXX=clang++
export CC=clang
export MACOSX_DEPLOYMENT_TARGET="10.9"
export CFLAGS="${CFLAGS} -pthread"
export LDFLAGS="${LDFLAGS} -lpthread"
export CPPFLAGS="${CPPFLAGS} -DBOOST_NO_CXX11_RVALUE_REFERENCES"
```

# Missing packages
The best way is to add these packages in the `conda-forge` channel. Please refer to [conda-forge](https://conda-forge.github.io) for more information.
To learn more about `conda` packages refer to <http://conda.pydata.org/docs/building/build.html>.

