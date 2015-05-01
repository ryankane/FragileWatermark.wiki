# Introduction

A fragile watermark is simply a mark likely to become undetectable after an original is modified in any way.
One fragile watermarking scheme will be described below. Because fragile marks are not our focus, we do not intend to have a full coverage on this topic. The scheme to be discussed was proposed by Wong (Wong 1998). The basic idea is to create a picture-dependent mark that is embedded in the least significant bits (LSB) of an image in the spatial domain. The author borrowed the public-key encryption technique to produce a mark so that it is hard to fabricate by an attacker.

# Algorithm

The following scheme is a LSB replacement using RSA Encryption to encode the MD5 hash of an 32 x 32 pixel block which XORed with a watermark.

## Encoding

The encoding or embedding block diagram of this scheme is depicted in Figure 5. Let the original image X be 8 bits per pixel with image size M x N. X is first partitioned into blocks, for example, blocks with sizes 8 x 8. And then each block, Xr, is brought into the system from the lower left comer in Figure 5. The LSB’s of Xr are discarded. The seven most significant bits in Xr after discarding the LSB’s and the entire image X with size M x N are combined and mapped into a long bitstream, Pr, by a hash function. The Internet MD5 hash function is adopted in (Wong 1998). The length of Pr should be larger than the pixel number of an image block Xr, L. In case the length of Pr is longer than needed, only the first L bits are used, and the L-bit binary pattern is served as the watermark Br. Next, performing the exclusive-or (XOR) operation with both the watermark to be embedded, Br, and the hashed pattern, Pr. The result, Wr, is encrypted using the private key K‘ in a public key cryptography system, for instance, the RSA system (Rivest et al. 1978), and finally the output, Cr (an L-bit string), replaces the LSB’s of the original image block.

## Decoding

The decoding or extracting procedure is pretty much the inverse operation of the encoding procedure step by step. The decoder diagram is shown in Figure 6. Note that the public-key decryption block uses the public key K. And it is reported in (Wong 1998) that this fragile mark has been tested for cropping, image size scaling, and pixel alternation.