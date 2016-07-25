We offer pre-compiled binary installations of Bob (v2) using conda.
The sequence of commands below will get you started and will install all required dependencies.

## Conda (Linux and MacOSX 64-bit)
For detailed instructions please visit [Installation with conda](https://github.com/idiap/bob/wiki/Installation-with-conda).
```sh
$ # for linux
$ wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh -O ~/miniconda.sh

$ # for mac
$ wget https://repo.continuum.io/miniconda/Miniconda3-latest-MacOSX-x86_64.sh -O ~/miniconda.sh

$ bash ~/miniconda.sh -b -p $HOME/miniconda
$ export PATH="$HOME/miniconda/bin:$PATH"
$ conda update -n root conda
$ conda config --set show_channel_urls True
$ conda create --override-channels -c defaults -c conda-forge -n bob_env_py27 python=2.7 bob
$ source activate bob_env_py27
``` 

# OLD DEPRECATED DOCUMENTATION BELOW
## Ubuntu [deprecated]

> If would like to contribute binary packages for the distribution of your choice,
> contact us at [our mailing list](https://groups.google.com/forum/#!forum/bob-devel), so we can
> add the relevant instructions here.


We keep builds in our [PPA](https://launchpad.net/~biometrics/+archive/ubuntu/bob). To install
Bob and all of its dependencies:

```sh
$ sudo apt-get install python-software-properties #to install "add-apt-repository"
$ sudo add-apt-repository ppa:biometrics/bob #only the first time
$ sudo apt-get update #repeat this every time you need to update
$ sudo apt-get install bob
```

We support the two latest LTS distributions and the latest non-LTS distribution.

## Mac OSX (via MacPorts) [deprecated]

Make sure you install MacPorts cleanly on your Mac following [their instructions](https://www.macports.org/install.php).
Then, execute the following sequence of commands to install Bob:

```sh
$ sudo port selfupdate
$ sudo port install py-bob
```

> Note: If you're running Mac OS X "El Capitain", notice you may find a problem
> installing the "blitz" port. This is **not** due to Bob, but to an incompatibility
> between XCode (v7.1) and gcc48. To circumvent this problem, before installing
> the "bob" port, please do the following:

```sh
$ sudo port install blitz +gcc49
```

If you already have Bob v2 installed, update it with the following commands:

```sh
$ sudo port selfupdate
$ sudo port upgrade outdated
```