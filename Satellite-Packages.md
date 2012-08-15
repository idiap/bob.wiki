A growing list of satellite packages built on Bob:

* [Basic example project + local-bob variant](https://github.com/idiap/bob.project.example)
* [Motion-Based Anti-Spoofing for Face Recognition](https://github.com/bioidiap/antispoofing.motion)
* [LBP-Based Anti-Spoofing for Face Recognition](https://github.com/bioidiap/antispoofing.lbp)
* [Face Verification examples using the AT&T database of faces](https://github.com/bioidiap/bob.example.faceverify)
* [Parts-Based Gaussian-Mixture Model Face Verification applied to the Replay-Attack Anti-Spoofing Database](https://github.com/bioidiap/antispoofing.verification.gmm)

To create your own, you should follow [the instructions here](Virtual-Work-Environments-with-Buildout).

### Database (satellite) packages

Here is a list of existing external database satellite packages for Bob. You normally don't need to directly use any of the satellite packages below, unless you are creating a new satellite package or modifying an existing one. Packages maintained directly by Idiap are tested nightly and may be optionally installed alongside pre-compiled versions of Bob.

* [Replay Attack Database Access API for Bob](https://github.com/bioidiap/bob.db.replay)
* [NUAA Face Spoofing Attack Database Access API for Bob](https://github.com/bioidiap/bob.db.nuaa)
* [CASIA Face Anti-Spoofing Database Access API for Bob](https://github.com/bioidiap/bob.db.casia_fasd)
* [Aggregation of Face Anti-Spoofing Database Access API for Bob](https://github.com/bioidiap/bob.db.face.antispoofing)

We currently lack specific instructions on to build database packages. We recommend you take one of the examples above as a starting point. The [Replay Attack Database](https://github.com/bioidiap/bob.db.replay) ha s an SQLite backend. The [NUAA Database](https://github.com/bioidiap/bob.db.nuaa) has a Text backend.