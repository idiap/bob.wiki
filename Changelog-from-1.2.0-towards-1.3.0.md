Detailed Changelog since Bob 1.2.0, towards 1.3.0:

# API changes


# New features, improvements and bug fixes

* Python 3 support

* JFA/ISV: Fix initialization to really use boost random number generators, rather than Blitz++ ones (cf. #118)

* MAP GMM trainer: Generate an exception when the prior GMM distribution is not set (cf. #158)