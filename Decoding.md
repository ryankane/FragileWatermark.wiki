# Steps for Decoding

1. Partition the image into 8x8 pixel blocks
2. For each of the 8x8 test blocks Zr’ two things will happen:
  1. Set the LSBs to zero (Hash)
     1. Combine with the entire image X to produce a bitstream of the pixels.
     2. Hash the combined bitstream of pixels together using MD5 to produce Pr.
  2. Extract LSBs this will produce Cr”: (Watermark)
     1. Decrypt Cr” with the private-key to produce the decrypted hash.
  3. The hash (a) is XORed with the watermark (b) to produce Wr”.
  4. Test the difference between the extracted watermark and the original watermark.
  5. Mark the block if the watermarks do not match.
4. Recombine all the blocks Zr’ to reproduce the original image.


![Decoding](http://i.imgur.com/4ap9CkR.png)