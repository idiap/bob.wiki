This is how you can use Idiap's PPA for downloading and installing more recent versions of Bob:

```sh
$ sudo add-apt-repository ppa:biometrics/bob
$ sudo apt-get update
$ sudo apt-get install bob
```

We recommend you keep [accessing our website](http://idiap.github.com/bob/) for the manuals, but if you would like to keep them close, just install the `bob-doc` package:

```sh
$ sudo apt-get install bob-doc
```

If you intend to develop your own extensions that are based on Bob, you should also install the development files:

```sh
$ sudo apt-get install bob-dev
```