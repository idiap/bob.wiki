## Details

Detailed Changelog for Bob 1.2.1 (a.k.a. "Ain't No Sunshine..."):

Some statistics:

* URL: https://github.com/idiap/bob/compare/v1.2.0...v1.2.1
* Commits: 21
* Files changed: 50
* Contributors: 3

List of changes:

* Remove unwanted symbol 'k' from modules (closes #154)

* Fixed bug in the is_similar_to() method of the GMMstats

* JFA/ISV: Fix initialization to really use boost random number generators, rather than Blitz++ ones (cf. #118)

* Fix compatibility with upcoming ffmpeg-2.0

* MAP GMM trainer: Generate an exception when the prior GMM distribution is not set (cf. #158)

* PNG: add support for color indexed/palette images (cf. #159)

* Remove OpenCV dependence for doc building

* Centralizes pkg-config detection and (cf. #156)

* IP scaling: fix when used with a scaling factor (cf. #161)

* GaussianScaleSpace: Check input size when calling operator()

* ISV/JFA: Update documentation of x latent variable (cf. #162)

* GMMTrainer: Make documentation show defaults (cf. #163)

* Improvement to PLDAMachine + add more tests (cf. #167)