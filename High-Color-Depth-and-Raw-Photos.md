## High Color Depth Images (16+ bit)
As of 0.9.0 darkroom can open 8, 16, or 32 bit uncompressed Tiff files. Upon opening an image with a 16+ bit color depth, the 16bit developer widget will become available.

`note:` 10 bit files are almost always 16 bit

## Raw Files
Currently most raw files will not open
### Workaround
Convert to an uncompressed 16bit tiff
* This will preserve increased color depth for editing
* Other software will have better support for camera corrections
* MacOS: preview can convert most raw images to a 16bit tiff
* Windows/Linux: UFRaw or UFRaw+Gimp can be used for raw conversion. ImageMagick might work too.