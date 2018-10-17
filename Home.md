Welcome to the lab-04 wiki! I have read about buffers and bitmaps... 

And managed to extract a few of the values from our .bmp image. 

But mostly I am lost.

A buffer is a stream of binary data that is read from a file. A buffer is an array of bytes, each byte representing a character or value. You can directly manipulate a buffer by playing with the array values.

To dink around with the buffer of a bitmap, you just have to figure out what the various bytes represent, by following the bitmap spec, and figuring out the offset where various stored values represent aspects of the bitmap -- either metadata or actual data.

I have managed to figure out some of these values, but i have a long way to go yet. 
