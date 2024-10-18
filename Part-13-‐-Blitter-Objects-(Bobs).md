## Need to use Blitter Objects (Bobs)

2D video games make extensive use of animated characters, called in jargon [**"Sprite"**](https://en.wikipedia.org/wiki/Sprite_(computer_graphics)).
The Amiga hardware provides the ability to manage up to 8 sprites per scan line.
However, these sprites can only have 4 colors and be a maximum of 16 pixels wide. If you want to use 16 colors, you must use two "attached" sprites and therefore the number of sprites per line drops to 4.
Given all these limitations, it is not possible to use only hardware sprites to make a video game.
Then there is the possibility of drawing sprites using the Blitter. In jargon these sprites are called **"Bobs"** or Blitter OBjects.
Below we will see how to draw a Bob with the Blitter.

## Mask concept

A basic requirement of a sprite is that it must have a transparent background.
How do we indicate the solid and transparent parts of a sprite image?

We use the concept of **mask**. This is a 1-bitplane image, where the transparent parts are set to zero, while the solid parts are set to one. The image below shows a sprite and its mask.

It is possible to automatically generate the mask from the color image of the sprite. Using the `amigeconv` tool we need to type the following command:

```
amigeconv -f bitplane -m image.png image.mask
```

The `image.mask` file will contain the mask, in raw format.

## Configuring Blitter Channels and Logic Function

How do we use the mask with the Blitter?

We need to configure the Blitter DMA channels as follows:
* channel A: mask
* channel B: Bob image
* channel C: background
* channel D: background

At this point we need a logic function that implements the following logic:
* we read each pixel of the mask
* if the pixel is 1 then we copy the pixel of the Bob image (channel B) to D
* if the pixel is 0 then we copy the corresponding pixel of the background (channel C) to D

The value to insert in bits 0-7 of BLTCON0 is equal to `$CA`.
I will avoid the theoretical demonstration of how to get this value.

## Masking the last word



## Disegno del Bob

