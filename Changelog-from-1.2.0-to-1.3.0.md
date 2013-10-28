Detailed Changelog since Bob 1.2.0, towards 1.3.0:

# API changes
* bob.ip.None has been replaced by bob.ip.Nonorm for compatibility with Python 3

* IP scaling: scale_as() as been renamed scale() (cf. #161)

# New features, improvements and bug fixes

* Python 3 support
  * bob.ip.None has been replaced by bob.ip.Nonorm

* JFA/ISV: Fix initialization to really use boost random number generators, rather than Blitz++ ones (cf. #118)

* MAP GMM trainer: Generate an exception when the prior GMM distribution is not set (cf. #158)

* PNG: add support for color indexed/palette images (cf. #159)

* IP scaling: fix when used with a scaling factor (cf. #161)

* Bob now requires Blitz++, version 0.10 or superior to build

* Remove use and distribution of nose "insulate" plugin