For a few selected distributions, we offer pre-compiled binary installations of Bob (v2).
The sequence of commands below will get you started and will install all required dependencies.

> If would like to contribute binary packages for the distribution of your choice,
> contact us at [our mailing list](https://groups.google.com/forum/#!forum/bob-devel), so we can
> add the relevant instructions here.

## Ubuntu

We keep builds in our [PPA](https://launchpad.net/~biometrics/+archive/ubuntu/bob). To install
Bob and all of its dependencies:

```sh
$ sudo apt-get install python-software-properties #to install "add-apt-repository"
$ sudo add-apt-repository ppa:biometrics/bob #only the first time
$ sudo apt-get update #repeat this every time you need to update
$ sudo apt-get install bob
```

## Mac OSX (via MacPorts)

Make sure you install MacPorts cleanly on your Mac following [their instructions](https://www.macports.org/install.php).
Then, execute the following sequence of commands to install Bob:

```sh
$ sudo port selfupdate
$ sudo port install bob
```

If you already have Bob v2 installed, update it with the following commands:

```sh
$ sudo port selfupdate
$ sudo port upgrade outdated
```