# Image Design

## Former Design

In the former version of Bob, images were represented using the so called Image class. This class basically consists in a 3D array of unsigned char, the size of the first dimension being 1 for grayscale images and 3 for color images.
There are some drawbacks with such an approach:

* Artificial 3D arrays are used to store "2D" grayscale images
* Run-time checks need to be performed, to determine if this is a "2D" grayscale or a real 3D RGB image
* Unsigned char (8 bits, i.e. `uint8_t`) may not be enough precise, when several image filters/processes are used in chain.

## Use Cases

### Filter
 
User has an image and wants to filter it to produce another Image. Example: re-scaling, rotation, TanTriggs, Grayscale/RGB conversion.

ImageInput => Filter => ImageOutput

Special case: Some of the filters may return ImageOutput's with different ElementType, e.g. re-scaling with bi-linear interpolation.

### Process, pixel-based

User has an image and wants to filter it to produce a 2-D array, with possibly different element types than in the original image. Example: IntegralImage, LBPs

ImageInput => PixelProcess => ArrayOutput

The boundary between case 1) and 2) is not obvious. For instance, rescaling a uint8_t image using bilinear interpolation leads to a floating point image, in case we don't want to loose precision.

### Process, block-based

User has an image and wants to transform it to a a different representation. Example: DCT by block with compression

ImageInput => BlockProcess => ArrayOutput

## Input

ElementType (number of bits to represent 1 pixel) and Color (c.f. Color spaces, RGB, YUV...) can vary.

When the user loads the DB, gets the image with a certain representation that is based on the input file format. Currently, these can be:

1. Color: Grayscale (for PGM and PBM), RGB for the rest of formats supported => number of planes the image has.
2. Depth: For JPEG and PPM/PGM/PBM, header indicates ElementType => changes the ElementType.

## Filter/Process considerations

### Case 1) Input ElementType and output ElementType are known

e.g.: `blitz::Array<float, 2> do_something(blitz::Array<uint8_t, 2>& image);`

### Case 2) Input ElementType does not fit into do_something(), output ElementType is know

E.g.:

```c++
blitz::<double, 2>& resultFromSomewhere ...
blitz::<uint8_t, 2> resultInUint8 = Torch::ip::convert<uint8_t>(resultFromSomewhere);
blitz::<float, 2> finalResult = do_something(resultInUint8);
```

### Case 3) Input ElementType fits, but output ElementType does not to next stage

E.g.: Same as Case 2), but the "convert" operates on the output of do_something() instead

### Case 4) Computation needs to be executed on specific type T instead of generically => do_something() is templated with respect to T

```c++
blitz::<uint64_t, 2> finalResult = do_something<uint64_t>(resultInUint8);
```

> N.B.: This is equivalent to write runtime switchable specializations of do_something() that will be called depending on the runtime type of the output ElementType.

### Case 5) Computation output depends on the input type

```c++
blitz::<uint16_t, 2> finalResult = do_something1(resultInUint8);
blitz::<uint32_t, 2> finalResult = do_something2(resultInUint16);
```

In this case, there are 2 variants:

1. `do_something1()` is essentially the same as `do_something2`, but the partial internal calculations are cached using the input type. This is going to be very difficult to implement with runtime switches. Can be easily implemented with partial template specialization.

2. `do_something1()` works differently because of the input type. In this case the code as to be split in two functions (or objects) and treated separately.

## Considerations

This "block"-based approach works nicely if the user wants something functional quickly.

Input => A => X => Y => Output

For scenarios where the user knows A/X/Y can be optimized by being run together, it should create a "macro" filter that includes A/X/Y operations using for example, a shared loop. We recommend using Blitz operators.

For efficiency reasons, the user may consider the following filtering construction instead of the one represented above:

```c++
filter(input, output);
```

This avoids the repeated allocation of output and leave it to the user to manage the arrays.