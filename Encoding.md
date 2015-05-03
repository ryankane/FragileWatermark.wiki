# Steps for Encoding

1. Partition the image into 8x8 pixel blocks
2. For each of the 8x8 blocks X<sub>r</sub>:
 1. Discard the LSBs.
 2. Combine with the entire image X to produce a bitstream of the pixels.
 3. Hash the combined bitstream of pixels together using MD5 to produce P<sub>r</sub>.
 4. The watermark B<sub>r</sub> is XORed with the hashed pattern P<sub>r</sub> to produce  W<sub>r</sub>.
 5. The result W<sub>r</sub> is encrypted using private-key K‘ to produce ciphertext C<sub>r</sub>.
 6. Replace the LSBs of X<sub>r</sub> with the ciphertext C<sub>r</sub>. 
3. Recombine all the blocks X<sub>r</sub> to produce the watermarked image.

>![Encoding][1]

## Citations

1. J. Pan *et al*., "Fragile watermarks" in Intelligent Watermarking Techniques, River Edge, N.J.: World Scientific, 2004, ch. 5, sec. 5.2.2, pp. 18-19.

  [1]: http://i.imgur.com/lphIeVW.png