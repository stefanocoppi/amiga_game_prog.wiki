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

## Shifting and Masking the last word

In part 12 we saw that to copy an image with the Blitter in an x ​​position that is not a multiple of 16 we need to use the shift register. This explains why we used the A, B channels for the mask and the image, since only these two channels have the shifter.

When we perform a shift to the right, the bits that enter from the left are set to zero for the first word, while those that exit from the previous word are used for the others. The bits that exit to the left of the last word would instead end up in the first word of the next line. But this behavior is not wanted, because it alters the image.

To avoid altering the sprite image during the shift, we must add 16 zeroed pixels after each line of the image. This empty space will accommodate the bits that exit from the shift of the last word and therefore the image will remain intact. Some graphics export tools are able to add this strip of 16 zeroed pixels to the image. However, adding the empty strip increases the size of the sprite images.

Is there a way to avoid the increase in size?

Let's remember that the Blitter allows us to mask the first and last word of the A channel. In this case we must set the mask of the last word to $0000, so that the background is always taken for the entire 16 pixel word. Obviously we must increase the horizontal size of the Blitter window by 1 word compared to the width of the image.


## Bob Drawing

Now we can try to draw a Bob over the scrolling background seen in part 12. We will reuse the code of part 12.

As an image we use the R-Type player's spaceship, shown in the following figure.

First we export the raw file and the mask using the amigeconv tool:

Now we load the two images into the ram chip segment:

To draw the Bob we create a new routine, called `draw_bob`. We try to make it as generic as possible, because we will use it very often. The input parameters are the following:
* a
* b

```m68k
```

The complete code can be found here.

By running the code we will get the output in the following image and video linked below.



