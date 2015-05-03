# Steps for Decoding

1. Partition the image into 8x8 pixel blocks
2. For each of the 8x8 test blocks Z<sub>r</sub>’ two things will happen:
  1. Set the LSBs to zero (Hash)
     1. Combine with the entire image X to produce a bitstream of the pixels.
     2. Hash the combined bitstream of pixels together using MD5 to produce P<sub>r</sub>.
  2. Extract LSBs this will produce C<sub>r</sub>”: (Watermark)
     1. Decrypt C<sub>r</sub>” with the private-key to produce the decrypted hash.
  3. The hash (a) is XORed with the watermark (b) to produce W<sub>r</sub>”.
  4. Test the difference between the extracted watermark and the original watermark.
  5. Mark the block if the watermarks do not match.
4. Recombine all the blocks Z<sub>r</sub>’ to reproduce the original image.

>![Decoding][1]

## Citations

1. J. Pan *et al*., "Fragile watermarks" in Intelligent Watermarking Techniques, River Edge, N.J.: World Scientific, 2004, ch. 5, sec. 5.2.2, pp. 18-19.

  [1]: http://i.imgur.com/4ap9CkR.png