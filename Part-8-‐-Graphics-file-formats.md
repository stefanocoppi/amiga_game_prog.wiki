In the Amiga days, the most popular graphics format was IFF, used by the famous graphics software Deluxe Paint.

Today it is more convenient to use a Windows software to create graphics, such as [Pro Motion NG](https://www.cosmigo.com/). As a graphic format we will use PNG.

The most convenient format to use when programming in Assembly is the RAW format, which is a sequence of bytes that directly represents the graphic data, without any metadata or header.

The VASM assembler provides a directive to include a RAW file in the source code.

The directive has the following syntax:

`incbin <raw_filename>`

Please note that the graphic data must be loaded into the CHIP RAM, so you must create a specific section in the listing.
```
SECTION copper_segment,DATA_C

  incbin "image.raw"
```


But how can we export images in RAW format?

On Windows there is a command line tool, called [Amigeconv](https://github.com/tditlu/amigeconv), which can be downloaded for free.

Let's start to see how to use this tool.
Suppose we have a PNG image, with 16 colors.
To convert it to RAW format we have to type the following command, in a Windows command prompt window:

```
amigeconv -f bitplane -d 4 image.png image.raw
```

In addition to the image graphics data, we need to export the palette. Just type:
```
amigeconv -f palette -p pal4 -c 16 image.png image.pal
```

This tool also allows the generation of masks for BOBs (which we will see later), export in the format required by hardware sprites, in the interleaved format.