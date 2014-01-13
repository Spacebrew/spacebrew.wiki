### How specific do we need to be?
* __least specific__
* image
* jpg_image, image_url
* binary_jpg, jpg_url
* __most specific__

###number
32-bit (Arduino long, int for many other languages)
* Quin votes 32-bit

###float
32-bit floating point number, in hexidecimal notation to avoid rounding errors.

###Binary
This is probably not a useful base-type, but is a category of types that I would like to support, and requires either base-64 encoding behind the curtains, or opening a separate websocket to handle binary data vs. textual data, or just always using a binary socket and handling the onus of converting text/json content ourselves.