Some statistics:

* URL: https://github.com/idiap/bob/compare/v1.0.0...v1.1.4
* Commits:  746 (!)
* Files changed:  1,422
* Contributors: 7

Major changes:

* `bob.ap`:
  * The Audio processing module is completely new
  * MFCC, LFCC, and Energy estimation
  * First and second derivative feature computation 
  
* `bob.db`:
  * Databases are no longer shipped with Bob: they have been moved out into their own satellite packages

* `bob.ip`:
  * Histogram Equalization
  * Local Binary Patterns from Three-Orthogonal Planes (LBP-TOP)
  * Histogram of Oriented Gradients features (HOG) 
  * Self-Quotient Image normalization (SQI)
  

* `bob.visioner`:
   * This module is completely new: it is a framework for object detection, keypoint localization and pose estimation

* `bob.machine`:
  * Bayesian Intra/Extra (personal) Classifier (BIC)

* `bob.trainer`:
  * Logistic Regression Integration

* `bob.io`:
  * Support for CSV files
  * HDF5 support for attributes, booleans and strings
  * bob.io.Arrayset and bob.io.Array have been removed to avoid memory overhead to trainers. Now they are replaced by the direct use of 2D or 3D numpy arrays
  * Support of Image codecs based on libjpeg, libnetpbm and libpng
  * Better ffmpeg compatibility including a fix to H.264 decoding
  
* `bob.measure`:
  * Evaluation of thresholds for specific False Acceptance Rate (FAR) and False Rejection Rate (FRR) values

