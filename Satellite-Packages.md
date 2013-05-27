A growing list of satellite packages built on Bob:

* [Basic satellite project **example**](https://github.com/idiap/bob.project.example)
* [Face Verification examples using the AT&T database of faces](http://pypi.python.org/pypi/bob.example.faceverify)
* [Motion-Based Anti-Spoofing for Face Recognition](http://pypi.python.org/pypi/antispoofing.motion)
* [LBP-Based Anti-Spoofing for Face Recognition](http://pypi.python.org/pypi/antispoofing.lbp)
* [Parts-Based Gaussian-Mixture Model Face Verification applied to the Replay-Attack Anti-Spoofing Database](http://pypi.python.org/pypi/antispoofing.verification.gmm)
* [Flandmark (facial keypoint localization framework) Bindings for Bob](http://pypi.python.org/pypi/xbob.flandmark): This is a good example of externally compiled C++/Python extensions that depend on Bob
* [LBP-TOP based countermeasure against facial spoofing attacks](http://pypi.python.org/pypi/antispoofing.lbptop)
* [Fusion of spoofing counter measures for the Replay-Attack database (competition entry for 2nd competition on counter measures to 2D facial spoofing attacks, ICB 2013)](https://pypi.python.org/pypi/antispoofing.competition_icb2013/1.0.0)
* [Decision and score-level fusion tools for joint operation of face verification and anti-spoofing system](https://pypi.python.org/pypi/antispoofing.fusion_faceverif/1.0)

To create your own, you should follow [the instructions here](http://www.idiap.ch/software/bob/docs/releases/last/sphinx/html/OrganizeYourCode.html).

## Database (satellite) packages

Here is a list of existing external database satellite packages for Bob (**version 1.1.0 or superior**). You normally don't need to directly use any of the satellite packages below, unless you are creating a new satellite package or modifying an existing one. 

* [AR Face Database Access API for Bob](https://github.com/bioidiap/xbob.db.arface)
* [AT&T/ORL Face Database Access API for Bob](https://github.com/bioidiap/xbob.db.atnt)
* [BANCA Database Access API for Bob](https://github.com/bioidiap/xbob.db.banca)
* [Biosecure Database Access API for Bob](https://github.com/bioidiap/xbob.db.biosecure)
* [CAS-PEAL Database Access API for BOB](https://github.com/bioidiap/xbob.db.caspeal)
* [The Face Recognition Grand Challenge ver2.0 Database Access API for Bob](https://github.com/bioidiap/xbob.db.frgc)
* [Face Verification File Lists Database Access API for Bob](https://github.com/bioidiap/xbob.db.faceverif_fl)
* [The Good, The Bad, and The Ugly Database Access API for Bob](https://github.com/bioidiap/xbob.db.gbu)
* [Labeled Faces in the Wild Database Access API for Bob](https://github.com/bioidiap/xbob.db.lfw)
* [MOBIO Database Access API for Bob](https://github.com/bioidiap/xbob.db.mobio)
* [Multi-PIE Database Access API for Bob](https://github.com/bioidiap/xbob.db.multipie)
* [NUAA Face Spoofing Attack Database Access API for Bob](http://pypi.python.org/pypi/xbob.db.nuaa)
* [SCface Database Access API for Bob](https://github.com/bioidiap/xbob.db.scface)
* [XM2VTS Database Access API for Bob](https://github.com/bioidiap/xbob.db.xm2vts)
* [Replay Attack Database Access API for Bob]
(http://pypi.python.org/pypi/xbob.db.replay)
* [CASIA Face Anti-Spoofing Database Access API for Bob](http://pypi.python.org/pypi/xbob.db.casia_fasd)
* [MNIST Database Access API for Bob](https://github.com/bioidiap/xbob.db.mnist)

## Adding new database satellite packages

The database satellite packages maintained directly by Idiap are tested nightly and may be optionally installed alongside pre-compiled versions of Bob. If you have written a new database interface and want to share it, you can add it into the nightly build system of Bob. To do this, please follow the instructions of:

* [Aggregation of Database Access APIs for Bob](https://github.com/bioidiap/xbob.db.aggregator)

We currently lack specific instructions on how to build database packages. We recommend you take one of the examples above as a starting point. The [Replay Attack Database](https://github.com/bioidiap/xbob.db.replay) has an SQLite backend. The [NUAA Database](https://github.com/bioidiap/xbob.db.nuaa) has a Text backend.