Using the `ImageFactory` class to create, reference and copy an image.

The image data are stored in a one-dimensional array.

For example: create new image with 1024 x 768 pixels. 
- `BinaryImage img1Bit = ImageFactory.createBinaryImage(1024, 768);`
- `GrayScaleImage img8bits = ImageFactory.createGrayScaleImage(ImageFactory.DEPTH_8BITS, 1024, 768);`
- `GrayScaleImage img16bits = ImageFactory.createGrayScaleImage(ImageFactory.DEPTH_16BITS, 1024, 768);`
- `GrayScaleImage img32bits = ImageFactory.createGrayScaleImage(ImageFactory.DEPTH_32BITS, 1024, 768);`
- `ColorImage imgRGB32bits = ImageFactory.createColorImage(1024, 768);`
- `RealImage imgFloat = ImageFactory.createRealImage(1024, 768);`


For example: create new reference for the object `pixels[]` of the an image with 1024 x 768 pixels.
- `BinaryImage img1Bit = ImageFactory.createReferenceBinaryImage(pixels, 1024, 768);`
- `GrayScaleImage img8bits = ImageFactory.createReferenceGrayScaleImage(pixels, 1024, 768);`
- `GrayScaleImage img16bits = ImageFactory.createReferenceGrayScaleImage(pixels, 1024, 768);`
- `GrayScaleImage img32bits = ImageFactory.createReferenceGrayScaleImage(pixels, 1024, 768);`
- `ColorImage imgRGB32bits = ImageFactory.createReferenceColorImage(pixels, 1024, 768);`
- `RealImage imgFloat = ImageFactory.createReferenceRealImage(pixels, 1024, 768);`

For example: create new copy from an object (BinaryImage, GrayScaleImage, ColorImage, RealImage) image `obj`.
- `BinaryImage imgNewBin = ImageFactory.createCopyBinaryImage(obj);`
- `GrayScaleImage imgNewGray = ImageFactory.createCopyGrayScaleImage(obj);`
- `ColorImage imgNewColor = ImageFactory.createCopyColorImage(obj);`
- `RealImage imgNewReal = ImageFactory.createCopyRealImage(obj);`




