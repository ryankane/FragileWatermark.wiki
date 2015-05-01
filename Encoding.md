# Steps for Encoding

1. Partition the image into 8x8 pixel blocks
2. For each of the 8x8 blocks Xr:
 1. Discard the LSBs.
 2. Combine with the entire image X to produce a bitstream of the pixels.
 3. Hash the combined bitstream of pixels together using MD5 to produce Pr.
 4. The watermark Br is XORed with the hashed pattern Pr to produce  Wr.
 5. The result Wr is encrypted using private-key K‘ to produce ciphertext Cr.
 6. Replace the LSBs of Xr with the ciphertext Cr. 
3. Recombine all the blocks Xr to produce the watermarked image.


![Encoding](http://i.imgur.com/lphIeVW.png)