# Tutorials

The following tutorials constitute a suitable starting point to get to know how to use Bob's packages and to learn its fundamental concepts. 

They all rely on the lab-like environment which is [Python](http://www.python.org). Using Bob within a Python environment is convenient because:

* you can easily glue together all of the components of an experiment within a single Python script (which does not require to be compiled),

* scripts may easily rely on other Python tools like [SciPy](http://www.scipy.org) as well as Bob, and 

* Python bindings are used to transparently run the underlying efficient C++ compiled code for the key features of the library.

## Installation

These tutorials rely on several package of Bob. Please make sure that you have read the [Installation](Installation) section to be able to follow the examples.


## Multi-dimensional Arrays

The fundamental data structure of Bob is a multi-dimensional array. 
In signal-processing and machine learning, arrays are a suitable representation for many different types of digital signals such as images, audio data and extracted features. 
Python is the working environment selected for this library and so when using Python we have relied on the 
existing [NumPy](http://numpy.scipy.org) multi-dimensional arrays [numpy.ndarray](http://docs.scipy.org/doc/numpy/reference/generated/numpy.ndarray.html). 
This provides with greater flexibility within the Python environment.

At the C++ level, the [Blitz++](http://www.oonumerics.org/blitz) library is used to handle arrays. 
Although we initially bound Blitz++ Arrays in Python, we quickly realized that it might be more clever to use the existing NumPy ndarrays from Python, as they can directly be processed by numerous existing Python libraries such as [NumPy](http://numpy.scipy.org) and [SciPy](http://www.scipy.org).

This means that Bob's multi-dimensional arrays are represented in Python by NumPy ndarrays.
This also implies that there are internal conversion routines to convert NumPy ndarrays from/to Blitz++. 
As they are done implicitly, the user has no need to care about this aspect and should just use NumPy ndarrays everywhere.

For an introduction and tutorials about NumPy ndarrays, just visit the [NumPy Reference](http://docs.scipy.org/doc/numpy/reference) website.
For a short tutorial on the bindings from NumPy ndarrays to Blitz++, you can read the [User's Guide](http://pythonhosted.org/bob.blitz/py_api.html) of our (bob.blitz)[http://pypi.python.org/pypi/bob.blitz) package.

Note:
> Many functions in Bob will return multi-dimensional arrays type `bob.blitz.array`, which are **wrapped** by as a `numpy.ndarray`. 
> While you can use these arrays in all contexts inside Bob, NumPy and Scipy, some functionality of the `numpy.ndarray` are **not available**.
> In particular, resizing the arrays with `numpy.ndarray.resize` will raise an exception.
> In such cases, please make a **copy** of the array using `numpy.ndarray.copy()`.


## Digital signals as multi-dimensional arrays

For Bob, we have decided to represent digital signals directly as `numpy.ndarray` rather than having dedicated classes for each type of signals. 
This implies that some convention has been defined.


### Vectors and matrices

A vector is represented as a 1D NumPy array, whereas a matrix is represented by a 2D array whose first dimension corresponds to the rows, and second dimension to the columns.

~~~python
>>> import numpy
>>> A = numpy.array([[1, 2, 3], [4, 5, 6]], dtype='uint8') # A is a matrix 2x3
>>> print(A)
[[1 2 3]
 [4 5 6]]
>>> b = numpy.array([1, 2, 3], dtype='uint8') # b is a vector of length 3
>>> print(b)
[1 2 3]
~~~

### Images

**Grayscale** images are represented as 2D arrays, the first dimension being the height (number of rows) and the second dimension being the width (number of columns).
For instance,

~~~python
>>> img = numpy.ndarray((480,640), dtype='uint8')
~~~

`img` which is a 2D array can be seen as a grayscale image of dimension 640 (width) by 480 (height). 
In addition, `img` can be seen as a matrix with 480 rows and 640 columns. 
This is the reason why we have decided that for images, the first dimension is the height and the second one the width, such that it matches the matrix convention as well.

**Color** images are represented as 3D arrays, the first dimension being the number of color planes, the second dimension the height and the third the width. 
As an image is an array, this is the responsibility of the user to know in which color space the content is stored. 
[bob.ip.color](http://pypi.python.org/pypi/bob.ip.color) provides functions to perform colorspace conversion:

~~~python
>>> import bob.ip.color
>>> colored = numpy.ndarray((3,480,640), dtype='uint8')
>>> gray = bob.ip.color.rgb_to_gray(colored)
>>> print (gray.shape)
[480 640]
~~~

### Videos

A video can be seen as a sequence of images over time. 
By convention, the first dimension is for the frame indices (time index), whereas the remaining ones are related to the corresponding image frame.
More information about loading and handling video sources can be found in the [User's Guide](http://pythonhosted.org/bob.io.video/guide.html) of [bob.io.video](http://pypy.python.org/bob.io.video)

### Audio signals

Bob does not yet support audio files (No wav or mp3 codec). 
However, there are several alternatives: 

* The signal in the audio file could be converted into HDF5. 
  After this it can then be read and processed with Bob.

* A Python module could be used to load the audio file as a `numpy.ndarray`, such as `scipy.io.wavfile`. 

Once loaded, a stereo audio signal would be represented as a 2D array, the first dimension corresponding to the time index and the second one to the audio channel, values in the array would then correspond to wave magnitudes.
Please look at [User's Guide](http://pythonhosted.org/bob.ap/guide.html) of [bob.ap](http://pypi.python.org/pypi/bob.pa) for more information of handling audio within Bob.

