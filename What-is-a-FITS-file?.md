# What is a FITS File?

The astronomical community long ago standardized on a single file format for virtually all of our data called FITS (Flexible Image Transport System). This page gives an introduction on what the FITS format is and a starter on how to use it.

### External Links

In addition to the description below, these are useful links for the FITS format:

 * [NASA FITS page](http://fits.gsfc.nasa.gov)
 * [NASA FITS Primer](http://fits.gsfc.nasa.gov/fits_primer.html)
 * [FITS Standard document](http://fits.gsfc.nasa.gov/fits_standard.html)
 * [FITS Wikipedia entry](https://en.wikipedia.org/wiki/FITS)
 * [cfitsio - C FITS library](http://heasarc.gsfc.nasa.gov/docs/software/fitsio/fitsio.html)
 * [Astropy FITS interface](http://docs.astropy.org/en/stable/io/fits/)
 * [fitsio - Erin Sheldon’s Python interface](https://pypi.python.org/pypi/fitsio/) (wrapper around cfitsio)

### The Motivation

Imagine if you took a photo of the night sky with a regular camera and gave it to an astronomer. Even if it were an amazing camera, the image alone would not be of very much use. Where was the photo taken? What are the exact coordinates on the sky the camera was pointing? What was the date and time it was taken? What wavelegnths were the camera sensitive to? Without these kinds of (meta)data the image isn't of much use. 

One could imagine having an image file and an associated text file containing this additional information, but it would be too easy for these to potentially get separated, one modified but not the other, or just the sheer number of files this could easily become.

The FITS format addresses all of these points by putting the metadata into the same file. Below is a high-level introduction to the format; more details of the specification can be found in the links above.

### The Format

Astronomical data is typically distributed in one of two formats: images or tables. Let's just group these together as “data” for the moment. The metadata discussed above is coupled to the data as a header: together these are called a **header-data unit**, or HDU.

| header |
| :----: |
| data   |

A FITS file may then contain multiple HDUs in a single file:

| header 1 |
| :------: |
| data 1   |
| header 2 |
| data 2   |
| header 3 |
| data 3   |

Note that HDUs numbers start at 1, and that the first HDU is called the *primary HDU*. It is optional for the primary HDU to contain data, but it is required for all other HDUs. Additional HDUs after the primary HDU are called *extensions*.

##### FITS Headers

The header is comprised of key/value pairs. The keyword can only be capital letters, numbers, `-` or `_`, and be at most eight characters (welcome to 1979). This is followed by an `=` character, then a space, then the value. A comment is optional and must begin with a "/". It’s easier to show an example:

```
SIMPLE  =                    T / Fits standard                                  
BITPIX  =                  -32 / Bits per pixel                                 
NAXIS   =                    2 / Number of axes                                 
NAXIS1  =                  242 / Axis length                                    
NAXIS2  =                  242 / Axis length                                    
DATE    = '2001-12-15T20:11:14' / Date FITS file was generated                  
CTYPE1  = 'RA---SIN'           / Orthographic Projection                        
CTYPE2  = 'DEC--SIN'           / Orthographic Projection                        
CRPIX1  =                121.5                                                  
CRPIX2  =                121.5                                                  
CRVAL1  =          10.68467999                                                  
CRVAL2  =          41.26903915                                                  
CDELT1  =     -0.0002777777845                                                  
CDELT2  =      0.0002777777845                                                  
END                                                                             
```

Each line is called a *keyword record*. (You may sometimes see the term *card* instead for one line; this is an obsolete term.) The keyword record is limited to 80 characters, and in fact *must* be [80 characters](http://programmers.stackexchange.com/questions/148677/why-is-80-characters-the-standard-limit-for-code-width). The Markdown is not showing the trailing spaces above, but they must be there. Some keywords are standard and reserved; anything outside of that can be determined by the writer of the file.

The value must be one of these types:

 * string, surrounded by single quotes
 * Boolean value, either `T` or `F` (no quotes)
 * integer number
 * floating point number

Finally, the `END` keyword (followed by 77 spaces to make the record 80 characters long) signals the end of the header.

##### FITS Data

The data can either be an image or a table. The image will be in the form of an array of numeric values (which can be integer, float, etc.). The most typical image is two dimensional, although the data in the file is just a single array of numbers. One must consult the header to know how to interpret the image. Let’s look at the header example above. The standard keyword `NAXIS` tells us the number of axes, so this file has two axes (or a two dimensional image). The `NAXIS1` and `NAXIS2` keywords tells us how many pixels are on each axis, so the image above is 242x242 pixels. An image can have up to 999 axes; how these are interpreted (and visualized) depend on the kind of data. For example, an image with `NAXIS   = 3` might be a series of two dimensional images, a.k.a. a data cube.

A table can be thought of as a spreadsheet of numbers (or any combination of the types allowed from above). Tables can be stored either as ASCII or binary values in the file.

The first keyword of any extension will be `XTENSION` with the possible values of `IMAGE`, `TABLE`, and `BINTABLE`.

##### FITS Images

As we’ve seen, images are stored as arrays of numbers, not in any particular format (i.e. not PNG, JPEG, etc.). While not to be taken literally, the values can be thought to relate to the number of photons received at each pixel. (Things like binning and background subtraction are part of the raw image processing, or *reduction*.) Any program that turns the array of values into a picture must choose the color palette to display the image. This is why most astronomical images are *false-color* - the data is a reflection of the intensity at a single wavelength. Of course, images that are taken in the visible wavelengths can be displayed with visible wavelengths, but this is of course a very narrow range of the electromagnetic spectrum. “Color” images are combinations of multiple wavelengths, where a specific color is chosen for each wavelength. This is how we can “see” radio or infrared or ultraviolet images. FITS files don’t contain color images, which is why you won't find an image like this in a FITS file:

http://hubblesite.org/gallery/album/nebula/pr2005037a/