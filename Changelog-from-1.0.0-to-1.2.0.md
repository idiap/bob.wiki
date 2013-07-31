## Details

Detailed Changelog for Bob 1.2.0 (a.k.a. "Revamp"):

Some statistics:

* URL: https://github.com/idiap/bob/compare/v1.0.0...v1.2.0
* Commits: 1,300 (!)
* Files changed: 1,649
* Contributors: 8

* Improvements for the io module (`bob.io`):

  * Add CSV files support
  * Replace ImageMagick dependency by libjpeg, libtiff, libpng, giflib, netpbm and a bob bmp codec
  * HDF5 support for attributes, booleans and strings
  * `bob.io.Arrayset` and `bob.io.Array` have been removed to avoid memory overhead to trainers. Now they are replaced by the direct use of 2D or 3D NumPy arrays
  * ffmpeg/libav: Improve support and compatibility with various versions (bug #108, #112) including a fix to H.264 decoding
  * Fix matio detection
  * Fix python video slicing 

* More features for the math module (`bob.math`):

  * Add pool adjacent violator algorithm implementation (`bob.math.pavx)
  * (C++ only) LAPACK bindings for pseudo-inverse calculation
  * (C++ only) LAPACK bindings for generalized eigen-decomposition
  * (C++ only) scatter calculation framework was expanded and improved (#150)
  * (C++ only) LAPACK bindings for Cholesky decomposition
  * (C++ only) `bob::math::diag` for extracting matrix diagonals
  * Add histogram comparison functions
  * Fix LAPACK integration (bug #46)

* Add new audio processing module (`bob.ap`):

  * MFCC and LFCC (`bob.ap.ceps`) with first and second derivative feature computation 
  * Spectrogram (`bob.ap.Spectrogram`)
  * Energy (`bob.ap.Energy`)

* New features for the image processing module (`bob.ip`):

  * LBP code re-designed, consolidating and integrating all variants (bug #124)
  * Color conversion was re-factored and simplified
  * Add Histogram Equalization
  * Add Local Binary Patterns from Three-Orthogonal Planes (LBP-TOP)
  * Add Histogram of Oriented Gradients features (HOG)
  * Add Grey-Level Co-occurence Matrix computation and features (GLCM)
  * Add Self-Quotient Image normalization (SQI)
  * DCTFeatures: First DCT coefficient is now removed when pre-normalization is enabled (as this first coefficient should always be zero)
  * Add Gaussian Scale Space and SIFT descriptor implementation
  * Improve bindings with VLfeat

* Databases are now external (`bob.db`):

  * Except from the iris dataset, databases are no longer shipped with Bob: they have been moved out into their own satellite packages

* New features for machines (`bob.machine`):

  * I-Vector machines (`bob.machine.IVectorMachine`)
  * BIC (Bayesian Intrapersonal/Extrapersonal Classifier) machine (`bob.machine.BICMachine`)
  * Most machines now have a `is_similar_to` operator that allows you to compare machines for closeness
  * Add comparison operators (operator== and operator!=) to several machines

* New features for trainers (`bob.trainer`):

  * Within-Class Covariance Normalization (WCCN) trainer (`bob.trainer.WCCNTrainer`)
  * Whitening trainer (`bob.trainer.WhiteningTrainer`)
  * I-Vector trainer (`bob.trainer.IVectorTrainer`)
  * BIC (Bayesian Intrapersonal/Extrapersonal Classifier) trainer (`bob.machine.BICTrainer`)
  * `LLRTrainer` (linear logistic regression):

    * was renamed to `CGLogRegTrainer` to match training method (conjugate gradient) and avoid confusion with log-likelihood ratio
    * introduced possibility to set the regularization term
    * we have also inverted the order in which you should pass the negatives and positives: they are now in sync with the rest of the library (negatives, positives)

  * Improvements to the PCA training framework:

    * training can now be done with the covariance method as well (SVD is still the default) (bug #130)
    * Documentation improvements

  * Multiple fixes to the Fisher/LDA training infrastructure:

    * Trainer will now (by default) output a machine which can project the input into C-1 features, where C is the number of classes available
    * Internals slightly re-worked so computation matches the equations from Bishop's book
    * Can now be calculated using the pseudo-inverse as well (#131)

  * Multi-layer Perceptron (MLP) code was re-factored and sees new added flexibility (bug #128):

    * Activation functions are now exchangeable (also on `bob.machine.LinearMachine`)
    * Cost functions are now exchangeable
    * Centralized derivative calculation
    * Revamp of our vanilla backprop and R-Prop implementations
    * More thourough testing of the MLP infrastructure (gradient checking)
    * Support for weight rolling/unrolling for external trainers
    * Better documentation
  
  * EM Trainer improvements
    
    * Add getters and setters to support parallelized EM training (by splitting the E-step)
    * Bug fixes (bug #132, #133)
    * Simplify python bindings

  * Joint-Factor Analysis code was cleaned-up and re-factored for clarity (bug #116)
  * Circumvent libsvm-3.15 & 3.16 bug (temporary fix for issue #109)

* New features for the measure module (`bob.measure`)

  * Evaluation of thresholds for specific False Acceptance Rate (FAR) and False Rejection Rate (FRR) values
  * Implementation of Equal Error Rate computation on the ROC Convex Hull (bug #99)

* New module (`bob.visioner`)

  * This module is completely new: it is a framework for object detection, keypoint localization and pose estimation

* Documentation improvements:
  
  * The documentation has been revamped to include table of contents for all classes available through out the library, following NumPy's documentation style
  * Most of doxygen warnings were removed
  * Documentation improvements for many Machine and Trainer classes:

    * GMMStats
    * JFA
    * ISV
    * I-Vector
    * Whitening
    * WCCN
    * MLP (machine and trainers)
    * `LinearMachine`
    * PLDA

  * LBP tutorial revamped
  * New diagram showing Bob's module interconnection on the introduction - use that for your presentations from now on.
  * Fixes to the "How to profile" documentation at the user guide

* Deprecations:

  * `bob.io.Array` and `bob.io.Arrayset` have been removed
  * `TwoDPCATrainer` trainer was removed from `bob.trainer` (bug #120)
  * `GMMLLRMachine` machine was removed from `bob.machine`
  * The old elements in `bob.trainer.overload` were removed - they were seldomly used because of their huge complexity and difficult to understand and maintain. If you need to overload things now, just overload everything you need from Python.
  * Removed support for old (torch5spro) `.bin` files
  * `bob.math.euclidean_distance` was removed. You can use `scipy.spatial.distance.euclidean` instead.
  * `bob.math.normalized_scalar_distance` was removed. You can use `1 - scipy.spatial.distance.cosine` instead.

* C++, Building Bob and extensions

  * `bob/core/python` include files are now on `bob/python` (you should check `#ifdef BOB_API_VERSION` and decide to include one or the other).
  * Support compilation with clang++-2.9
  * [C++] A new set of defines allow you to probe for Bob's API version (`#include <bob/config.h>`):
    * `BOB_API_VERSION` is a unique integer that defines the current API version
  * Bob can now be compiled against Intel's MKL by using `-DWITH_MKL` during CMake. If you have any experience benchmarking Bob against Intel's MKL, please let us know.
  * The Data Acquisition module (`bob.daq`) has been moved out of Bob into its own satellite package (xbob.daq). As a result, Bob no longer depends on OpenCV
  * Archlinux fixes for giflib: `QuantizeBuffer()` is now tested for existance
  * You can now build your own Bob extensions using CMake (bug #100, pull request #147). Up to this point, pkg-config was the only possibility

* Under the hood:
  * Exception code has been re-designed and localized: this means more accurate error messages when problems occur (bug #149)
  * Uniformization of getters and setters in Python bindings should allow for extra flexibility passing arguments to machines and trainers (bug #150)
  * Random number seeding has been uniformized accross the library to always allow you to pass your own preset generator using `boost::random`
  * New simplified unit testing framework based on Python's Nose
  * Python logging has a new lock that prevents it from crashing while being used from multiple C++ threads (see bug #80)
  * Support for NumPy-1.7.x (bug #126)
  * Bob can now use PIL or Pillow (preferably), if available
  * Fix bug on Qt MOC generation
  * Support operating systems with multiple lib/ directory (bug #100)
  * Compatibility with boost::filesystem version 3
  * Fix NumPy bridge reference counting (bug #78)
  * Fix bug in rgb to hsl conversion (bug #110)
  * Fix cmake detection of several external libraries (blitz++)